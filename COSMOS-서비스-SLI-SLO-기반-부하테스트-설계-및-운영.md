<h1>COSMOS 서비스 SLI/SLO 기반 부하테스트 설계 및 운영</h1>
<hr>

## 목차

1. [개요 및 인프라 아키텍처](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
2. [최신 API 개발 현황 및 부하 대상 선별](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
3. [SLI/SLO 목표 정의 및 성능 임계치](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
4. [카카오 OAuth 토큰 발급 및 테스트 사전 준비](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
5. [부하테스트 환경 격리 및 사전 안전 장치](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
6. [단계별 부하테스트 시나리오](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
7. [k6 부하테스트 스크립트 명세](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
8. [인프라 관측 매트릭스 및 실시간 모니터링 (PLG 스택)](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)
9. [결과 판정 기준 및 병목 튜닝 대응 런북](https://app.notion.com/p/3ea06f05423380d1a891f4ac5eba2ed5?pvs=21)

---

## 1. 개요 및 인프라 아키텍처

### 1.1. 시스템 구성도 및 네트워크 흐름

COSMOS 서비스는 메인 애플리케이션 인스턴스와 코드 채점 인스턴스를 물리적으로 분리하여 운영한다. 외부 트래픽은 Nginx 리버스 프록시를 통해 내부 서비스 컨테이너로 라우팅된다. 로그 및 메트릭은 Promtail 및 Node Exporter를 통해 수집되어 Loki, Prometheus 및 Grafana(PLG + Prometheus 스택) 대시보드로 시각화된다.

```mermaid
flowchart TD
    Client["부하 발생기 - k6 러너 (독립 인스턴스)"]

    subgraph MainEC2["메인 서버 - t3.small"]
        Nginx["Nginx 리버스 프록시 (포트 80)"]
        BE["Spring Boot 백엔드 (포트 8080/8081)"]
        AI["FastAPI AI 서버 (포트 8000/8001)"]
        DB[("MySQL 8.4 (포트 3306)")]
        VectorDB[("ChromaDB (포트 8000)")]
        Promtail["Promtail 로그 수집기"]
        NodeExp["Node Exporter (포트 9100)"]

        Nginx -->|"/api/* 라우팅"| BE
        Nginx -->|"/api/llm/* 라우팅"| AI
        BE -->|데이터 저장/조회| DB
        BE -->|"AI 기능 호출 (내부 네트워크)"| AI
        AI -->|벡터 질의| VectorDB

        Nginx -.->|"액세스/에러 로그"| Promtail
        BE -.->|"애플리케이션 로그"| Promtail
        AI -.->|"추론 로그"| Promtail
    end

    subgraph ObsEC2["모니터링 인스턴스 / 중앙 서버"]
        Prom["Prometheus 메트릭 저장소"]
        Loki["Loki 로그 저장소"]
        Grafana["Grafana 관측 대시보드"]
        Promtail -->|로그 푸시| Loki
        NodeExp -->|호스트 메트릭 스크랩| Prom
        BE -->|Actuator 메트릭 스크랩| Prom
        Loki --> Grafana
        Prom --> Grafana
    end

    subgraph JudgeEC2["채점 서버 - c7i-flex.large"]
        JudgeEngine["Judge0 채점 실행 엔진"]
        TempDB[("부하테스트용 임시 MySQL 컨테이너 (권장)")]
    end

    Client -->|"dev-be.cosmoscode.site"| Nginx
    Client -->|"dev-ai.cosmoscode.site"| Nginx
    BE -.->|"코드 채점 HTTP 호출"| JudgeEngine
    BE -.->|"격리 테스트 DB 연결"| TempDB
```

### 1.2. 인스턴스 사양 및 자원 제약 사항

| 구분 | 메인 인스턴스 (`main-server`) | 채점 인스턴스 (`judger-instance`) |
| --- | --- | --- |
| **AWS 인스턴스 타입** | `t3.small` | `c7i-flex.large` |
| **컴퓨팅 자원** | 2 vCPU, 2GB 물리 메모리, 2GB 스왑 메모리 | 2 vCPU, 4GB 물리 메모리 (컴퓨팅 최적화) |
| **실행 컨테이너** | Nginx, Spring Boot, FastAPI, MySQL, ChromaDB, Promtail | Judge0 / 채점 데몬 및 샌드박스 러너 |
| **외부 진입점** | `dev-be.cosmoscode.site`, `dev-ai.cosmoscode.site` | `dev-judge.cosmoscode.site` |
| **핵심 인프라 제약** | 물리 메모리 2GB 한계로 인한 스왑 디스크 I/O 병목 위험,<br/>버스트 CPU 크레딧 소진 시 성능 강제 제한 위험 | 코드 컴파일 및 다중 프로세스 실행에 따른 순간 CPU 점유 집중 |

---

## 2. 최신 API 개발 현황 및 부하 대상 선별

최신 메인 브랜치 소스코드를 기준으로 구현 완료 여부와 부하테스트 대상 포함 여부를 정의한다.

| 도메인 | 엔드포인트 | 메서드 | 개발 상태 | 부하테스트 포함 여부 및 사유 |
| --- | --- | --- | --- | --- |
| **인증** | `/auth/oauth/{provider}/callback` | `GET` | 구현 완료 | **핵심 포함 (사전 발급 파이프라인)**: 카카오 OAuth 연동을 통한 테스트용 Access Token 쿠키 대량 발급 |
| **인증** | `/auth/me` | `GET` | 구현 완료 | **선택 포함**: 발급된 JWT 쿠키 세션 유효성 검증용 |
| **문제 선택** | `/problems` (쿼리 파라미터 `level`, `category`) | `GET` | 구현 완료 | **핵심 포함 (CUJ-04)**: 문제 선택, 일일 3회 제한 락 검증 및 재고 소진 시 온디맨드 AI 생성 트리거 |
| **문제 상세** | `/problems/{problemId}` | `GET` | 구현 완료 | **핵심 포함 (CUJ-04)**: 문제 상세 및 예제/제약사항 조회 |
| **문제 재고** | `/problems/new` | `GET` | 구현 완료 | **포함 가능**: 미풀이 문제 수 조회 |
| **추천 문제** | `/daily-problems` | `GET` | 구현 완료 | **포함 (CUJ-03)**: 홈 화면 데일리 추천 문제 조회 |
| **랭킹** | `/rankings` | `GET` | 구현 완료 | **핵심 포함 (CUJ-03)**: 전체 유저 랭킹 조회 |
| **자연어 풀이** | `/problems/{id}/solution-submissions` | `POST` | 구현 완료 | **핵심 포함 (CUJ-02)**: AI 서버 연동 (Mock 모드로 비용 방지) |
| **코드 채점** | `/problems/{id}/code-submissions` | `POST` | 구현 완료 | **핵심 포함 (CUJ-01)**: Judge0 채점 연동 및 DB 결과 기록 |
| **힌트 제공** | `/problems/{id}/hints/comment` | `POST` | 구현 완료 | **핵심 포함 (CUJ-01)**: AI 주석 힌트 조회 |
| **데일리 배틀** | `/daily-battles/problem` | `POST` | 구현 완료 | **제외**: 관리자성 배틀 문제 등록 API |
| **데일리 배틀** | `/daily-battles/{id}/participations` | `POST` | 구현 완료 | **제외**: 단순 참가 등록 엔드포인트 |
| **데일리 배틀** | `/daily-battles/.../submissions` | `POST` | **미구현** | **제외**: 배틀 제출 및 실시간 채점 API 미구현 |
| **데일리 배틀** | `/daily-battles/.../rankings` | `GET` | **미구현** | **제외**: 배틀 전용 랭킹 API 미구현 (일반 랭킹으로 대체) |

---

## 3. SLI/SLO 목표 정의 및 성능 임계치

### 3.1. 시스템 가용성 목표

시스템 장애 시 서비스 전체 중단 여부에 따라 가용성 목표를 차등 적용한다.

- **Spring Boot (가용성 ≥ 99%)**: 사용자 요청의 중심 진입점으로, 장애 발생 시 서비스 전체 기능이 마비되므로 최고 수준의 가용성을 유지한다.
- **FastAPI (가용성 ≥ 95%)**: AI 힌트, 평가, 온디맨드 문제 생성 기능에 일시 지연이 발생하더라도 일반 문제 조회, 코드 제출 등 핵심 기능은 지속 제공하며, AI 기능만 일시 차단한다.
- **Judge Server (가용성 ≥ 95%)**: 채점 서버 지연 또는 장애 발생 시 코드 채점 기능만 일시 차단하고, 일반 문제 조회 및 작성은 정상 제공한다.

### 3.2. CUJ별 성능 기준

| CUJ 식별자 | 사용자 목표 | 주요 경로 | 핵심 SLI 판정 기준 | 지연 시간 기준 | 초기 SLO |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CUJ-01** | 소스 코드 채점 및 힌트 | BE ➜ Judge0 / BE ➜ FastAPI | 코드 채점 판정 완료율<br/>AI 주석 힌트 반환 성공률 | 5초 이내<br/>3초 이내 | 95% 이상<br/>95% 이상 |
| **CUJ-02** | 자연어 풀이 및 AI 평가 | BE ➜ FastAPI (Mock) | 자연어 평가 결과 반환율 | 3초 이내 | 95% 이상 |
| **CUJ-03** | 랭킹 및 추천 문제 조회 | BE ➜ MySQL | 랭킹 반환 성공률<br/>데일리 추천 문제 반환율 | 300ms 이내<br/>300ms 이내 | 99% 이상<br/>99% 이상 |
| **CUJ-04** | 문제 선택/가져오기 및 탐색 | Nginx ➜ BE ➜ (AI) ➜ MySQL | 문제 선택 및 가져오기 성공률<br/>문제 상세 조회 성공률 | 300ms (재고 확보 시)<br/>3초 (온디맨드 생성 시) | 99% 이상<br/>95% 이상 |


---

## 4. 카카오 OAuth 토큰 발급 및 테스트 사전 준비

### 4.1. 카카오 OAuth 토큰 발급 전략 수립

COSMOS 백엔드의 `/api/auth/oauth/kakao/callback` 엔드포인트는 인가 코드(Authorization Code)를 수신하여 카카오 인증 서버(`kauth.kakao.com`, `kapi.kakao.com`)와 직접 통신한 후, 내부 DB에 유저를 등록하고 `accessToken`, `refreshToken` 쿠키를 발급한다.

부하테스트 도중 수백 명의 가상 사용자가 카카오 외부 인증 서버로 직접 인가 코드를 요청할 경우, **카카오 방화벽에 의한 IP 차단 및 초당 요청 제한(Rate Limit)으로 인해 부하테스트 자체가 조기 중단되는 심각한 위험**이 존재한다.

이를 해결하기 위해 **테스트 사전 준비 단계(Setup Phase)에서 카카오 OAuth 연동을 통해 테스트용 JWT 토큰 풀(100개)을 일괄 자동 발급하여 k6 러너에 주입하는 2단계 파이프라인**을 규정한다.

### 4.2. 카카오 OAuth 토큰 자동 발급 절차

#### ① 카카오 Mock OAuth 인증 서버 기동 (부하테스트용 격리)

외부 카카오 서버 차단을 원천 방지하기 위해, 부하테스트 동안 백엔드가 참조하는 카카오 API Base URL을 로컬 Mock 서버로 라우팅하거나 WireMock을 기동한다.

- `https://kauth.kakao.com/oauth/token` ➜ 더미 `access_token` 반환
- `https://kapi.kakao.com/v2/user/me` ➜ 요청마다 고유한 `id: 90001 ~ 90100` 및 `nickname: "테스트유저_N"` JSON 반환

#### ② 토큰 발급 자동화 스크립트 (`scripts/generate_kakao_tokens.py`)

부하테스트 시작 전 100명의 테스트 사용자 세션을 백엔드 OAuth 콜백을 통해 실제로 생성하고 Access Token 쿠키를 추출하여 JSON 파일로 저장한다.

```python
import requests
import json

BASE_URL = "<http://dev-be.cosmoscode.site/api>"
TOKEN_OUTPUT_FILE = "./scripts/test_tokens.json"
NUM_USERS = 100

tokens = []

print(f"카카오 OAuth 콜백을 통해 {NUM_USERS}개의 테스트 토큰 생성을 시작합니다...")

for i in range(1, NUM_USERS + 1):
    mock_code = f"mock_kakao_code_{i:03d}"

    # 1. 백엔드 카카오 OAuth 콜백 호출
    response = requests.get(
        f"{BASE_URL}/auth/oauth/kakao/callback",
        params={"code": mock_code},
        allow_redirects=False
    )

    # 2. 응답 쿠키에서 accessToken 추출
    access_token = response.cookies.get("accessToken")

    if not access_token:
        # 리다이렉트 헤더(Set-Cookie)에서 직접 파싱
        set_cookie = response.headers.get("Set-Cookie", "")
        for item in set_cookie.split(";"):
            if "accessToken=" in item:
                access_token = item.split("accessToken=")[1].strip()
                break

    if access_token:
        tokens.append(access_token)
    else:
        print(f"경고: 유저 {i} 토큰 발급 실패 (Status: {response.status_code})")

with open(TOKEN_OUTPUT_FILE, "w") as f:
    json.dump(tokens, f, indent=2)

print(f"총 {len(tokens)}개의 카카오 인증 토큰이 성공적으로 {TOKEN_OUTPUT_FILE}에 저장되었습니다.")
```

---

## 5. 부하테스트 환경 격리 및 사전 안전 장치

### 5.1. 외부 LLM API 비용 방지 대안 (Mock 모드 주입)

외부 LLM API(OpenAI, Anthropic 등)를 직접 호출할 경우 토큰 과금 폭탄과 속도 제한(429 Too Many Requests)으로 인해 내부 인프라의 순수 병목 측정이 왜곡된다.

- **FastAPI Mock 프로파일 적용**:
부하테스트 진행 중 AI 컨테이너 환경변수에 `MOCK_LLM=true`를 주입한다.
- **현실적 지연 시간 시뮬레이션**:
단순 즉시 반환(0ms) 대신, FastAPI 내부에서 `asyncio.sleep(1.5)`를 주입하여 실제 LLM 추론 시간 동안 백엔드 커넥션과 쓰레드가 대기하는 환경을 실감나게 모사한다.
- **결과**: 외부 API 과금 0원, 외부 속도 제한 배제, 백엔드와 AI 간의 HTTP 통신, JSON 직렬화/역직렬화 및 Nginx 프록시 부하는 100% 동일하게 검증한다.

### ~~5.2. 운영/개발 DB 혼선 방지 (격리 전략 2가지)~~

~~기존 개발 데이터베이스(`cosmos_dev`)에 대량의 더미 유저 및 제출 데이터가 적재되어 발생하는 오염을 원천 방지하기 위해 2가지 격리 전략 중 하나를 선택 적용한다.~~

#### ~~전략 A: 채점 서버(`c7i-flex.large`) 유휴 자원을 활용한 물리적 DB 분리 (최우선 권장)~~

- **~~방법**: 자원 여유가 있는 채점 서버에 임시 MySQL 도커 컨테이너를 기동하고, 메인 서버의 백엔드가 VPC 사설 IP(`172.31.x.x:3306`)로 연결하도록 설정한다.~~
- **~~효과**: 메인 서버(t3.small)의 2GB 메모리를 MySQL과 경합하지 않고 온전히 앱에 할당할 수 있으며, 추가 AWS 비용이 발생하지 않고 실 상용 환경(WAS-DB 물리 분리)의 네트워크 통신을 완벽히 모사한다. 테스트 완료 후 `docker rm -f loadtest-mysql` 명령으로 즉시 정리한다.~~

#### ~~전략 B: 동일 인스턴스 내 스키마 격리 및 자동화 스크립트 실행~~

- **~~방법**: 동일 MySQL 내에 `cosmos_loadtest` 스키마를 생성하고, 백엔드의 `SPRING_DATASOURCE_URL`을 전환하여 `ddl-auto: create`로 테이블을 생성한 뒤 사전 시딩을 수행한다.~~
- **~~자동화 정리**: 쉘 스크립트의 `trap cleanup EXIT INT TERM` 핸들러를 통해 테스트 종료 즉시 `DROP DATABASE cosmos_loadtest;`를 실행하여 100% 원복을 보장한다.~~

### DB에 문제 220개가 있기 때문에 굳이 테스트용 데이터 만들지 않고 현재 DB로 부하테스트 진행

### 5.3. **부하 발생기 위치 격리**

- 테스트 대상 서버 내부에서 k6를 실행하지 않고, 동일 리전의 별도 t3.medium 인스턴스 또는 개발자 로컬 네트워크에서 실행한다.

---

## 6. 단계별 부하테스트 시나리오 (실측 데이터 기반 개정)

### 6.1. 1차 부하테스트 실측 결과 및 계획 변경 배경

가상 사용자 20명(20 VU) 규모의 1차 부하테스트 실행 결과, 그라파나 관측 지표는 다음과 같이 기록되었다:

- **CPU 사용률**: 평균 10.6%, 피크 22.9% (서버 여유율 약 77% 이상 확보)
- **디스크 I/O 대기율 (`iowait`)**: 평균 0.25%, 피크 1.60% (디스크 스왑 미진입 및 I/O 병목 없음)
- **실패 원인 분석**: 인프라 리소스 부족이 아닌, 백엔드 애플리케이션의 **일일 이용 횟수 제한(문제 선택 3회, 풀이 제출 5회) 비즈니스 락**에 동일 토큰이 반복 도달하여 400 Bad Request가 발생함.

이에 따라 부하테스트를 [Track 1: 1,000명 토큰 풀 기반 현실적 사용자 여정 검증]과 [Track 2: 무제한 조회성 API 집중 고부하 스트레스 검증]의 투트랙 체계로 전면 개정한다.

### 6.2. 1단계: 스모크 테스트 (기능 및 인증 검증)

- **목적**: 50~1,000개 사전 발급 토큰 정합성, API 엔드포인트 URL, 쿠키 인증 및 DTO 스네이크 케이스 정상 응답 확인.
- **부하 조건**: 가상 사용자 1명, 1회 반복 실행.
- **성공 기준**: 모든 CUJ 엔드포인트 HTTP 200 응답률 100%.

### 6.3. 2단계: 현실적 사용자 flow 테스트

- **목적**: 평시 트래픽 환경에서 1,000명의 고유 사용자가 접속하여 문제를 선택하고 제출하는 현실적 사용자 흐름을 모사하여 SLI/SLO 달성 여부 확인.
- **토큰 풀 전략**: `generate_tokens.py`를 통해 생성된 **1,000개의 고유 JWT 토큰을 가상 사용자가 순환 사용**하여 유저당 일일 이용 제한(3회/5회)에 걸리지 않도록 구성.
- **부하 조건**: 1분간 20 VU 선형 증가 ➜ 8분간 20 VU 유지 ➜ 1분간 0 VU 감소.
- **성공 기준**:
    - 일반 조회 및 선택 p95 300ms 이내
    - AI 자연어 평가(Mock) 및 채점 p95 3~5초 이내
    - 전체 가용성 99% 이상 (에러율 1% 미만)

### 6.4. 3단계: 시스템 한계 측정 스트레스 테스트

- **목적**: 1차 테스트에서 22.9%에 머문 CPU 사용률을 70~80% 이상으로 끌어올려, t3.small 인스턴스의 톰캣 쓰레드 고갈 및 스왑 디스크 진입 임계치(Breakpoint)를 도출.
- **부하 대상**: 일일 이용 횟수 제한이 없는 고빈도 순수 조회성 API 집중 인입:
    - `GET /api/daily-problems` (데일리 추천 문제)
    - `GET /api/rankings` (전체 유저 랭킹)
    - `GET /api/problems/{id}` (문제 상세 조회)
- **부하 조건**: 1분 내 20 VU ➜ 100 VU ➜ 150 VU 단계적 급증 인입 (총 5분간 지속).
- **관측 및 판정 포인트**:
    - CPU 사용률 70% 도달 시점 및 로드 에버리지 변화
    - 가용 물리 메모리 150MB 이하 소진 및 스왑 페이징(`si`, `so`) 시작 시점
    - 톰캣 활성 쓰레드가 200개에 도달하여 Nginx 504 Gateway Timeout이 발생하는 초당 요청수(RPS) 한계선 기록.

### 6.5. 4단계: 부분 장애 격리 및 회복 탄력성 검증

- **목적**: AI 서버(FastAPI) 장애 시 백엔드 일반 기능(가용성 99%)이 정상 유지되는지 검증.
- **실행 절차**:
    1. 조회성 API에 30 VU 부하를 지속 인입한다.
    2. 메인 서버에서 FastAPI 컨테이너를 강제 중지한다 (`docker stop cosmos-ai-blue`).
    3. 백엔드 쓰레드가 AI 호출 타임아웃에 묶여 일반 조회 API까지 연쇄 마비되는지 확인한다.
    4. FastAPI 컨테이너를 재시작하고 복구 시간을 실측한다.

---

### 7. k6 부하테스트 스크립트 명세

### 7.1. 토큰 풀 자동 생성 스크립트 (`generate_tokens.py`)

카카오 외부 인증 서버의 초당 속도 제한 및 방화벽 차단을 원천 방지하고, 일일 이용 횟수 제한(3회/5회)을 정상 회피하기 위해 백엔드 `JWT_SECRET`을 바탕으로 1,000명의 고유 가상 사용자 토큰을 사전 발급한다.

```python
import base64, json, hmac, hashlib, time

# 백엔드 동일 환경변수 (JWT_SECRET)
secret_b64 = '0SEnV8XmFZXx7lsCS6543y/t5YPyJOY6T3bvZg3VUG4='
key = base64.b64decode(secret_b64)

header = {'alg': 'HS256', 'typ': 'JWT'}

def b64url(data):
    return base64.urlsafe_b64encode(data).rstrip(b'=').decode('utf-8')

tokens = []
now = int(time.time())
exp = now + 86400 * 7  # 7일간 유효

for i in range(1, 1001):
    payload = {
        'sub': str(i),
        'username': f'loadtester_{i}',
        'iat': now,
        'exp': exp
    }
    seg1 = b64url(json.dumps(header, separators=(',', ':')).encode('utf-8'))
    seg2 = b64url(json.dumps(payload, separators=(',', ':')).encode('utf-8'))
    sig = hmac.new(key, f'{seg1}.{seg2}'.encode('utf-8'), hashlib.sha256).digest()
    tokens.append(f'{seg1}.{seg2}.{b64url(sig)}')

with open('tokens.json', 'w') as f:
    json.dump(tokens, f)

print(f'총 {len(tokens)}개의 고유 JWT 토큰이 tokens.json 파일로 생성 완료되었습니다.')
```

---

### 7.2. 현실적 사용자 flow 부하테스트 스크립트 (`average_load_test.js` )

1,000개의 고유 토큰 풀을 순환 사용하며, 실제 API의 필드 규격(`source_code`, `natural_solution`)과 각 API별 p95 트렌드 수집을 내장한 스크립트이다.

```jsx
import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { Trend } from 'k6/metrics';

// 1,000개 고유 JWT 토큰 로드
const tokens = JSON.parse(open('./tokens.json'));

// API별 지연 시간 및 p95 측정용 트렌드 메트릭
const trendProblemSelect = new Trend('api_p95_problem_select', true);
const trendProblemDetail = new Trend('api_p95_problem_detail', true);
const trendRanking = new Trend('api_p95_ranking', true);
const trendDaily = new Trend('api_p95_daily_problem', true);
const trendHint = new Trend('api_p95_ai_hint', true);
const trendCodeSubmit = new Trend('api_p95_code_submit', true);
const trendNlEval = new Trend('api_p95_natural_solution_eval', true);

export const options = {
  summaryTrendStats: ['avg', 'min', 'med', 'max', 'p(90)', 'p(95)'],
  scenarios: {
    average_load: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '1m', target: 20 },
        { duration: '8m', target: 20 },
        { duration: '1m', target: 0 },
      ],
      gracefulRampDown: '30s',
    },
  },
  thresholds: {
    'api_p95_problem_select': ['p(95)<500'],
    'api_p95_problem_detail': ['p(95)<300'],
    'api_p95_ranking': ['p(95)<300'],
    'api_p95_daily_problem': ['p(95)<300'],
    'api_p95_ai_hint': ['p(95)<3000'],
    'api_p95_code_submit': ['p(95)<5000'],
    'api_p95_natural_solution_eval': ['p(95)<3000'],
    'http_req_failed': ['rate<0.01'],
  },
};

const BASE_URL_BE = '<http://dev-be.cosmoscode.site/api>';

export default function () {
  // 매 반복마다 1,000개 토큰 풀에서 순환 할당 (일일 3회 제한 완전 회피)
  const token = tokens[(__ITER * 20 + __VU) % tokens.length];
  const params = {
    headers: {
      'Content-Type': 'application/json',
      'Cookie': 'accessToken=' + token,
    },
  };

  // 1. CUJ-04: 문제 선택 및 상세 조회
  group('CUJ-04: 문제 선택 및 상세', function () {
    const resSelect = http.get(BASE_URL_BE + '/problems?level=LV3', {
      ...params,
      tags: { name: 'GET /problems' },
    });
    trendProblemSelect.add(resSelect.timings.duration);
    check(resSelect, { '문제 선택 성공(200)': (r) => r.status === 200 });

    sleep(1);

    const resDetail = http.get(BASE_URL_BE + '/problems/1', {
      ...params,
      tags: { name: 'GET /problems/1' },
    });
    trendProblemDetail.add(resDetail.timings.duration);
    check(resDetail, { '문제 상세 성공(200)': (r) => r.status === 200 });
  });

  sleep(2);

  // 2. CUJ-03: 랭킹 및 추천 문제
  group('CUJ-03: 랭킹 및 추천 문제', function () {
    const resRanking = http.get(BASE_URL_BE + '/rankings', {
      ...params,
      tags: { name: 'GET /rankings' },
    });
    trendRanking.add(resRanking.timings.duration);
    check(resRanking, { '랭킹 조회 성공(200)': (r) => r.status === 200 });

    const resDaily = http.get(BASE_URL_BE + '/daily-problems', {
      ...params,
      tags: { name: 'GET /daily-problems' },
    });
    trendDaily.add(resDaily.timings.duration);
    check(resDaily, { '추천 문제 성공(200)': (r) => r.status === 200 });
  });

  sleep(2);

  // 3. CUJ-01: AI 주석 힌트 및 코드 채점
  group('CUJ-01: 힌트 및 코드 채점', function () {
    const hintPayload = JSON.stringify({ language: 'PYTHON' });
    const resHint = http.post(BASE_URL_BE + '/problems/1/hints/comment', hintPayload, {
      ...params,
      tags: { name: 'POST /problems/1/hints/comment' },
    });
    trendHint.add(resHint.timings.duration);
    check(resHint, { '주석 힌트 성공(200)': (r) => r.status === 200 });

    sleep(1);

    const codePayload = JSON.stringify({
      language: 'PYTHON',
      source_code: 'print("hello cosmos")',
    });
    const resCode = http.post(BASE_URL_BE + '/problems/1/code-submissions', codePayload, {
      ...params,
      tags: { name: 'POST /problems/1/code-submissions' },
    });
    trendCodeSubmit.add(resCode.timings.duration);
    check(resCode, { '코드 채점 성공(200)': (r) => r.status === 200 });
  });

  sleep(2);

  // 4. CUJ-02: 자연어 풀이 AI 평가 (Mock)
  group('CUJ-02: 자연어 AI 평가', function () {
    const evalPayload = JSON.stringify({
      selectedCategory: 'GREEDY',
      natural_solution: '가장 큰 화폐 단위부터 차례대로 거슬러 줄 수 있는 만큼 거슬러 줍니다.',
    });
    const resEval = http.post(BASE_URL_BE + '/problems/1/solution-submissions', evalPayload, {
      ...params,
      tags: { name: 'POST /problems/1/solution-submissions' },
    });
    trendNlEval.add(resEval.timings.duration);
    check(resEval, { '자연어 평가 성공(200)': (r) => r.status === 200 });
  });

  sleep(3);
}
```

---

### 7.3. 시스템 한계 측정 스트레스 테스트 스크립트 (`stress_read_test.js` )

일일 제한이 없는 순수 조회성 API에 100~150 VU를 집중 인입하여 t3.small의 CPU, 톰캣 쓰레드 및 스왑 임계치를 측정하는 스크립트이다.

```jsx
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend } from 'k6/metrics';

const trendDaily = new Trend('stress_daily_p95', true);
const trendRanking = new Trend('stress_ranking_p95', true);
const trendDetail = new Trend('stress_detail_p95', true);

export const options = {
  summaryTrendStats: ['avg', 'min', 'med', 'max', 'p(90)', 'p(95)'],
  scenarios: {
    stress_test: {
      executor: 'ramping-vus',
      startVUs: 10,
      stages: [
        { duration: '30s', target: 50 },
        { duration: '1m', target: 100 },
        { duration: '2m', target: 150 },
        { duration: '1m', target: 50 },
        { duration: '30s', target: 0 },
      ],
      gracefulRampDown: '30s',
    },
  },
  thresholds: {
    'stress_daily_p95': ['p(95)<300'],
    'stress_ranking_p95': ['p(95)<300'],
    'stress_detail_p95': ['p(95)<300'],
    'http_req_failed': ['rate<0.01'],
  },
};

const BASE_URL_BE = '<http://dev-be.cosmoscode.site/api>';

export default function () {
  const rand = Math.random();

  // 1. 데일리 추천 문제 조회 (가중치 40%)
  if (rand < 0.4) {
    const res = http.get(BASE_URL_BE + '/daily-problems');
    trendDaily.add(res.timings.duration);
    check(res, { '추천 문제 성공(200)': (r) => r.status === 200 });
  }
  // 2. 전체 유저 랭킹 조회 (가중치 30%)
  else if (rand < 0.7) {
    const res = http.get(BASE_URL_BE + '/rankings');
    trendRanking.add(res.timings.duration);
    check(res, { '랭킹 조회 성공(200)': (r) => r.status === 200 });
  }
  // 3. 문제 상세 조회 (가중치 30%)
  else {
    const res = http.get(BASE_URL_BE + '/problems/1');
    trendDetail.add(res.timings.duration);
    check(res, { '문제 상세 성공(200)': (r) => r.status === 200 });
  }

  sleep(0.1); // 초당 수백 RPS 유입을 위한 짧은 대기
	}
sleep(3);
}
```

---

## 8. 인프라 관측 매트릭스 및 실시간 모니터링 (PLG 스택)

### 8.1. 관측 요소와 장애 징후 인과 매트릭스

어떤 요소를 점검했을 때 어떤 시스템 상태 및 병목을 진단할 수 있는지 규정한 매트릭스이다.

| 계층 | 관측 요소 | 수집 도구 | 데이터소스 | 실제 사용 쿼리 (`PromQL` / `LogQL`) | 패널 시각화 및 수치 변화에 따른 시스템 진단 내용 |
| --- | --- | --- | --- | --- | --- |
| **호스트 OS** | 가용 물리 메모리 | Node Exporter | Prometheus | `node_memory_MemAvailable_bytes / 1024 / 1024` | **시계열 게이지 (MB)**<br/>100MB 이하 감소 시: 물리 메모리 한계 도달, 곧이어 스왑 디스크 페이징 시작을 예고함 |
| **호스트 OS** | 스왑 인/아웃 (`si`, `so`) | Node Exporter | Prometheus | `rate(node_vmstat_pswpin[1m])`<br/>`rate(node_vmstat_pswpout[1m])` | **시계열 그래프**<br/>0 이상 지속 발생 시: 프로세스가 RAM 대신 디스크 스왑을 사용 중이며 극심한 디스크 대기 지연 유발 |
| **호스트 OS** | 디스크 I/O 대기율 (`wa`) | Node Exporter | Prometheus | `rate(node_cpu_seconds_total{mode="iowait"}[1m]) * 100` | **시계열 그래프 (%)**<br/>10% 이상 치솟을 시: CPU가 연산을 못 하고 디스크 읽기/쓰기를 대기하여 전체 API 지연 시간 폭등 유발 |
| **호스트 OS** | 로드 에버리지 | Node Exporter | Prometheus | `node_load1` | **시계열 그래프**<br/>코어 수(2)의 2배(4.0) 초과 시: 프로세스 런큐에 작업이 적체되어 컨텍스트 스위칭 오버헤드 폭증 |
| **AWS 인프라** | CPU 크레딧 잔여량 | CloudWatch / YACE | CloudWatch | `AWS/EC2 -> CPUCreditBalance` | **시계열 그래프**<br/>20 이하 감소 시: t3.small 버스트 크레딧 고갈 임박 (성능 20% 강제 스로틀링 위험) |
| **Nginx** | 프록시 상류 지연 시간 | Promtail | Loki | `quantile_over_time(0.95, {job="nginx", filename="/var/log/nginx/access.log"} | json | unwrap upstream_response_time [1m])` | **시계열 그래프 (초)**<br/>급증 시: Nginx 자체 지연이 아닌 백엔드 Spring Boot 또는 FastAPI 내부 처리 지체 확정 |
| **Nginx** | 클라이언트 총 지연 시간 | Promtail | Loki | `quantile_over_time(0.95, {job="nginx", filename="/var/log/nginx/access.log"} | json | unwrap request_time [1m])` | **시계열 그래프 (초)**<br/>상류 시간과의 격차 확대 시: 네트워크 대역폭 포화 또는 클라이언트 데이터 전송 지연 |
| **Nginx** | 워커 연결 상태 | Promtail | Loki | `{job="nginx", filename="/var/log/nginx/error.log"} |= "worker_connections are not enough"` | **로그 패널 및 에러 바**<br/>발생 시: Nginx 동시 연결 한계 도달로 클라이언트 요청 유실 |
| **Spring Boot** | 커넥션 풀 대기열 | Spring Actuator | Prometheus | `hikaricp_connections_pending` | **시계열 그래프**<br/>1 이상 누적 시: DB 커넥션 10개가 모두 점유되어 쓰레드가 대기 상태에 빠짐 (DB 쿼리 병목) |
| **Spring Boot** | 톰캣 활성 쓰레드 | Spring Actuator | Prometheus | `tomcat_threads_busy_threads` | **시계열 그래프**<br/>최대치(200) 근접 시: 신규 HTTP 요청 수용 불가, Nginx에서 504 타임아웃 발생 시작 |
| **MySQL** | 활성 쿼리 및 잠금 | MySQL Exporter | Prometheus | `mysql_global_status_threads_running`<br/>`mysql_global_status_innodb_row_lock_current_waits` | **시계열 게이지**<br/>대기 커넥션 누적 시: 인덱스 부재 풀 스캔 또는 락 경합 |
| **컨테이너** | 커널 프로세스 종료 | Promtail / cAdvisor | Loki / Prom | `{job=~"docker|syslog"} |= "Out of memory" or "killed process"`<br/>(PromQL: `container_oom_events_total`) | **알람 어노테이션 및 로그 패널**<br/>기록 발생 시: 메모리 초과로 Java 또는 MySQL 프로세스가 OS에 의해 강제 살해됨 |

### 8.2. 관측 인프라 사전 준비 사항

- **Spring Boot 메트릭 노출**: `build.gradle`에 `implementation 'io.micrometer:micrometer-registry-prometheus'` 의존성을 추가하여 `/actuator/prometheus` 엔드포인트를 활성화한다.
- **Nginx 로그 JSON 포맷화**: Nginx `access.log`를 JSON 형식으로 출력하여 Loki에서 `| json` 파서로 지연 시간과 상태 코드를 즉시 추출할 수 있도록 구성한다.
- **Node Exporter 구동**: 호스트 머신에 `prom/node-exporter`를 호스트 네트워크 모드로 기동하여 CPU, 메모리, 스왑, 디스크 I/O 대기율 지표를 1초 주기로 프로메테우스에 수집한다.