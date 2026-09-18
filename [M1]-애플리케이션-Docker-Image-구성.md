# 서비스별 Dockerfile 작성 및 빌드 최적화 전략

본 문서는 **COSMOS 프로젝트**의 핵심 백엔드 컴포넌트인 **Spring Boot**와 **FastAPI**의 컨테이너 이미지 경량화 및 빌드 속도 극대화를 위한 Dockerfile 설계 가이드입니다.

---

## 목차
1. [도커 이미지 빌드 3대 핵심 설계 원칙](#1-도커-이미지-빌드-3대-핵심-설계-원칙)
2. [FastAPI Dockerfile 최적화](#2-fastapi-dockerfile-최적화)
3. [Spring Boot Dockerfile 최적화 (Layered JAR)](#3-spring-boot-dockerfile-최적화-layered-jar)
4. [컨텍스트 최적화를 위한 .dockerignore 설정](#4-컨텍스트-최적화를-위한-dockerignore-설정)
5. [최적화 전후 비교 요약](#5-최적화-전후-비교-요약)

---

## 1. 도커 이미지 빌드 3대 핵심 설계 원칙

컨테이너 환경에서 효율적인 CI/CD 파이프라인을 유지하기 위해 다음 3대 원칙을 준수하여 Dockerfile을 작성합니다.

```mermaid
flowchart LR
    A["1. 레이어 캐싱<br/>(Layer Caching)"] --> D["빌드 & 배포 속도 극대화"]
    B["2. 멀티 스테이징<br/>(Multi-stage Build)"] --> E["이미지 용량 초경량화 & 보안 강화"]
    C["3. .dockerignore<br/>(컨텍스트 격리)"] --> F["불필요한 파일 빌드 유입 원천 차단"]
```

1. **레이어 캐싱 (Layer Caching)**:
   * 도커는 변경되지 않은 명령어(레이어)를 캐시에서 재사용합니다.
   * **변경 빈도가 낮은 것(OS 패키지, 외부 라이브러리)**을 상단에, **자주 바뀌는 것(애플리케이션 소스 코드)**을 하단에 배치합니다.
2. **멀티 스테이징 (Multi-stage Build)**:
   * 빌드 환경(컴파일러, SDK 등 무거운 도구)과 런타임 환경(최소 실행 환경)을 분리합니다.
   * 최종 배포 이미지에서 빌드 도구를 완전히 제거하여 **수백 MB의 용량을 절감**하고 보안 취약점 공격 표면(Attack Surface)을 최소화합니다.
3. **`.dockerignore` 파일 구성**:
   * 로컬 빌드 산출물, 소스 형상 관리 파일(`.git`), 임시 캐시, 환경변수(`.env`) 등이 도커 빌드 컨텍스트에 포함되지 않도록 차단합니다.

---

## 2. FastAPI Dockerfile 최적화

FastAPI는 Python 기반 경량 애플리케이션으로, 불필요한 캐시 생성을 방지하고 종속성 설치 레이어를 분리하여 캐싱 효율을 극대화합니다.

### 2.1 주요 설계 포인트
* **경량 베이스 이미지**: 범용 Ubuntu 기반 대신 `python:3.11-slim`을 사용하여 이미지 기본 용량 축소.
* **파이썬 환경변수 최적화**:
  * `PYTHONUNBUFFERED=1`: 터미널 출력 버퍼링을 꺼서 로그가 Docker/Nginx에 즉시 출력되도록 설정.
  * `PYTHONDONTWRITEBYTECODE=1`: 컨테이너 내부에서 불필요한 `.pyc` 바이트코드 생성을 차단.
  * `PIP_NO_CACHE_DIR=1`: `pip install` 시 임시 캐시 디렉터리를 생성하지 않아 이미지 용량 절감.
* **종속성 선행 설치**: 소스 코드 복사 전에 `requirements.txt`를 먼저 복사하고 설치하여, 코드 수정 시에도 `pip install` 단계를 캐시로 스킵.

### 2.2 `Dockerfile` (FastAPI)

```dockerfile
FROM python:3.11-slim

# 파이썬 출력 버퍼링 비활성화 및 캐시 미생성 설정
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

# 1. 의존성 먼저 복사 및 설치 (도커 레이어 캐시 활용)
COPY requirements.txt .
RUN pip install --upgrade pip && \
    pip install -r requirements.txt

# 2. 애플리케이션 코드 복사 (코드 수정 시에만 이 단계부터 빌드)
COPY . .

# FastAPI 내부 서비스 포트
EXPOSE 8000

# Uvicorn 프로덕션 기동 (0.0.0.0 바인딩)
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 3. Spring Boot Dockerfile 최적화 (Layered JAR)

Spring Boot는 JVM 기반으로 빌드 도구(Gradle, JDK)의 용량이 매우 크기 때문에, **멀티 스테이지 빌드**와 **Layered JAR 분격 추출**을 필수로 적용해야 합니다.

### 3.1 베이스 이미지 선정 전략 (JDK vs JRE & Alpine)

| 구분 | 빌드 단계 (Builder) | 실행 단계 (Runtime) |
| :--- | :--- | :--- |
| **선택 이미지** | `eclipse-temurin:25-jdk-alpine` | `eclipse-temurin:25-jre-alpine` |
| **선정 이유** | 소스 컴파일 및 Gradle 빌드를 위한 JDK 필요 | 컴파일 완료 후 실행에는 가벼운 런타임(JRE)만으로 충분 |
| **경량화** | 알파인(Alpine) 기반으로 불필요한 OS 패키지 제거 | 최종 배포 이미지 크기를 600MB+ ➔ 150MB 수준으로 대폭 압축 |

> [!NOTE]
> 1차 배포 인스턴스 사양이 `t3.small`(2 vCPU, 2GB RAM)이므로 리소스 절약을 위해 메모리 점유가 적은 Alpine 버전을 채택했습니다.

---

### 3.2 Fat JAR vs Layered JAR 비교

스프링 부트는 기본적으로 외부 라이브러리와 애플리케이션 코드가 하나로 뭉쳐진 **Fat JAR (단일 JAR)**를 생성합니다.

```mermaid
flowchart TD
    subgraph Fat_JAR ["❌ Fat JAR (비효율적)"]
        direction TB
        F1["단일 fat-app.jar (100MB+)"] --> F2["코드 1줄 변경 시에도 100MB 전체를 새 도커 레이어로 생성 및 재전송"]
    end

    subgraph Layered_JAR ["✅ Layered JAR (최적화)"]
        direction TB
        L1["dependencies (외부 라이브러리: 80MB) - 거의 변경 없음 (캐시)"]
        L2["spring-boot-loader (스프링 부트 런처: 1MB) - 거의 변경 없음 (캐시)"]
        L3["snapshot-dependencies (스냅샷: 0MB)"]
        L4["application (순수 개발 코드: 5MB) - 코드 수정 시 이 레이어만 빌드!"]
    end
```

* **Fat JAR의 한계**: 코드 한 줄만 수정되어도 수십 MB에 달하는 라이브러리까지 포함된 JAR 전체가 매번 새 도커 레이어로 구워져 네트워크 대역폭과 빌드 시간이 낭비됩니다.
* **Layered JAR의 이점**: 변경이 거의 없는 외부 라이브러리(`dependencies`)는 도커 캐시에 영구 보존되고, **실제 수정한 내 코드(`application`) 수 MB만 빌드 및 푸시**되므로 빌드 속도가 획기적으로 향상됩니다.

---

### 3.3 Spring Boot 3.3+ 최신 규격 대응

> [!IMPORTANT]
> 스프링 부트 3.3+ 및 4.x부터 기존 `layertools` 모드가 완전히 폐기되고 **`tools`** 모드로 공식 대체되었습니다.
> * 구버전: `java -Djarmode=layertools -jar app.jar extract` (3.3+에서 지원 불가)
> * 최신 버전: `java -Djarmode=tools -jar app.jar extract --layers --launcher --destination extracted`
>   * 반드시 **`--layers`**와 **`--launcher`** 옵션을 함께 주어야 4대 레이어 폴더와 최신 실행 런처 클래스(`org.springframework.boot.loader.launch.JarLauncher`)가 온전히 추출됩니다.

---

### 3.4 `Dockerfile` (Spring Boot)

```dockerfile
# ===================================================
# 1단계: 빌드 및 레이어 추출 (Builder Stage)
# ===================================================
FROM eclipse-temurin:25-jdk-alpine AS builder
WORKDIR /app

# 1. Gradle 래퍼 및 의존성 설정 파일 선행 복사 (종속성 캐싱)
COPY gradlew .
COPY gradle gradle
COPY build.gradle settings.gradle ./
RUN chmod +x gradlew
RUN ./gradlew dependencies --no-daemon

# 2. 소스 코드 복사 및 JAR 빌드 (테스트는 CI에서 검증하므로 제외)
COPY src src
RUN ./gradlew clean bootJar -x test --no-daemon

# 3. 최신 tools 규격으로 4대 레이어 및 JarLauncher 추출
RUN java -Djarmode=tools -jar build/libs/*-SNAPSHOT.jar extract --layers --launcher --destination extracted

# ===================================================
# 2단계: 경량 런타임 이미지 생성 (Runtime Stage)
# ===================================================
FROM eclipse-temurin:25-jre-alpine
WORKDIR /app

# 변경 빈도가 낮은 레이어부터 순서대로 복사 (도커 캐싱 극대화)
COPY --from=builder /app/extracted/dependencies/ ./
COPY --from=builder /app/extracted/spring-boot-loader/ ./
COPY --from=builder /app/extracted/snapshot-dependencies/ ./
COPY --from=builder /app/extracted/application/ ./

EXPOSE 8080

# 스프링 부트 공식 JarLauncher 실행
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

---

## 4. 컨텍스트 최적화를 위한 `.dockerignore` 설정

빌드 컨텍스트 전송 시간 단축 및 민감 정보 유출 방지를 위해 각 프로젝트 루트에 `.dockerignore`를 반드시 배치합니다.

### 4.1 Spring Boot `.dockerignore`
```text
.git
.github
.gradle
build/
bin/
out/
.idea
*.iml
.vscode
*.log
.env*
```

### 4.2 FastAPI `.dockerignore`
```text
.git
.github
__pycache__
*.pyc
*.pyo
*.pyd
.pytest_cache
.ruff_cache
.mypy_cache
venv/
.env*
README.md
```

---

## 5. 최적화 전후 비교 요약

| 최적화 항목 | AS-IS (최적화 전) | TO-BE (최적화 후) | 개선 효과 |
| :--- | :--- | :--- | :--- |
| **빌드 방식** | 단일 스테이지 (JDK 전체 포함) | 멀티 스테이지 (JDK 빌드 ➔ JRE 배포) | 배포 이미지 용량 **70% 이상 감축** |
| **스프링 JAR 패키징** | Fat JAR (전체 단일 파일 복사) | Layered JAR (4대 영역 분리 복사) | 재빌드 시 라이브러리 캐싱으로 **빌드 시간 80% 단축** |
| **FastAPI 종속성** | 소스 코드 복사 후 pip install | `requirements.txt` 선행 설치 후 소스 복사 | 소스 수정 시 `pip install` **스킵 (즉시 빌드)** |
| **Spring Boot 버전 호환** | 폐기된 `layertools` 모드 사용 | 최신 `tools --layers --launcher` 적용 | Boot 3.3+ 런처 클래스 누락 에러 원천 해결 |