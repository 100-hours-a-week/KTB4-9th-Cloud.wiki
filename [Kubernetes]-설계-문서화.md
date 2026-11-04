# 0. 설계 기준·트래픽·SLO

## 설계 원칙

1. Kubernetes 기본 기능으로 해결할 수 있으면 우선 사용한다.
2. 서드파티는 서비스 이점과 운영 비용이 명확할 때만 도입한다.
3. 단점이 있는 기술은 관측·제한·복구 수단을 함께 설계한다.
4. 리소스 수치는 부하테스트와 SLO로 정하고, 실측 전 값은 초기값으로 구분한다.

## v3 기준 트래픽

| 구분 | 일반 기간 | 채용 시즌 기준 | 채용 시즌 최대 |
| --- | --- | --- | --- |
| 목표 MAU | 75,000명 | 75,000명 | 75,000명 |
| 예상 DAU | 18,250명 | 30,000명 | 30,000명 |
| 일일 일반 요청 | 약 133만 건 | 약 369만 건 | 약 457만 건 |
| 일반 기능 평균 | 35 RPS | 85 RPS | 106 RPS |
| 일반 기능 순간 Peak | 58 RPS | 160 RPS | 198 RPS |
| Battle 순간 Peak | 153 RPS | 183–229 RPS | 약 275 RPS |
| 통합 순간 Peak | 188–264 RPS | 268–314 RPS | 약 360 RPS |

## 서비스별 처리 특성

| 서비스 | v3 트래픽·처리 특성 |
| --- | --- |
| Spring Auth | 로그인·재발급만 담당. Access JWT는 각 Spring 서비스가 로컬 검증 |
| Spring Core | 일반 기능 평균 35–85 RPS, 순간 Peak 160–198 RPS |
| Spring Battle | 예상 Peak 183–229 RPS, 최대 275 RPS |
| AI LLM 채점 | Core 요청의 3–5%, 처리시간 3–5초 |
| Judge Worker | Core 요청의 기준 5%, 최대 10%, Worker당 계획 처리량 2 jobs/s, 처리 p95 1.62초, 목표 완료 시간 10초 |
| AI 문제 생성·전달 | FastAPI/Python 기반. 매일 01:00 문제 생성, 03:00 생성 문제 전달 |

## Core 연동 트래픽

| Core 구간 | Core 요청량 | AI 자연어 채점 3–5% | 코드 채점 5–10% |
| --- | --- | --- | --- |
| 일반 기간 평균 | 35 RPS | 1–1.75 RPS | 1.75–3.5 jobs/s |
| 채용 시즌 평균 | 85 RPS | 2.55–4.25 RPS | 4.25–8.5 jobs/s |
| Peak 하단 | 160 RPS | 5–8 RPS | 8–16 jobs/s |
| Peak 상단 | 198 RPS | 6–10 RPS | 10–20 jobs/s |

Judge 용량은 Worker당 계획 처리량 2 jobs/s(실측 1.66 jobs/s), 처리 p95 1.62초, 목표 완료 시간 10초, Peak 지속 30초를 기준으로 산정한다. 상시 용량은 2노드 6 Worker이며, 산정 과정과 확장 범위는 11장 Judge Worker KEDA 단위에서 정의한다.

# 1. Namespace


| Namespace | 용도 |
| --- | --- |
| `dev` | 개발 환경 |
| `stage` | 운영 전 검증 환경 |
| `prod` | 운영 워크로드 |
| `monitoring` | 향후 중앙 관측 구성 분리용. 구성요소와 보존 정책은 미설계 |

환경별 ResourceQuota, LimitRange, RBAC과 배포 권한을 독립 적용한다. 현재 규모에서는 서비스마다 Namespace를 분리할 때 정책·Secret·GitOps 관리 비용이 더 크므로 환경 단위로 구분한다.

# 2. Deployment·StatefulSet·CronJob

## Controller 선택

| 대상 | Controller | 선택 이유 |
| --- | --- | --- |
| Spring Auth/Core/Battle | Deployment | 무상태 API이며 RollingUpdate와 HPA 적용 |
| AI LLM | Deployment | Core의 내부 호출을 처리하고 동시 요청 기반 확장 |
| Judge API/Worker | Deployment | 상태는 Queue·DB에 저장하고 실행 Pod는 무상태 |
| AI 문제 생성·전달 | CronJob/Job | FastAPI/Python 코드로 정해진 시각에만 실행 |
| MySQL/PostgreSQL/Redis | StatefulSet | 고정 Pod ID와 PVC 필요 |

## 공통 Label

| Label | 값 기준 | 목적 |
| --- | --- | --- |
| `app.kubernetes.io/part-of` | `cosmos` | 전체 시스템 식별 |
| `app.kubernetes.io/component` | `backend`, `ai`, `judge`, `database`, `queue`, `cache` | 아키텍처 역할 |
| `app.kubernetes.io/name` | 실제 서비스명 | 워크로드 식별 |
| `app.kubernetes.io/instance` | 현재는 name과 동일 | 배포 인스턴스 및 향후 blue/green 구분 |
| `app.kubernetes.io/version` | Git SHA 또는 제품 버전 | 배포 버전 추적 |

Service selector에는 배포 중 변하지 않는 `name`과 `instance`만 사용하고 `version`은 제외한다. RollingUpdate 중 서로 다른 버전이 함께 트래픽을 받아야 하기 때문이다.

## 워크로드별 Label 값

| 워크로드 | component | name·instance | version |
| --- | --- | --- | --- |
| Spring Auth | `backend` | `cosmos-auth` | Git SHA |
| Spring Core | `backend` | `cosmos-core` | Git SHA |
| Spring Battle | `backend` | `cosmos-battle` | Git SHA |
| AI LLM 채점 | `ai` | `cosmos-ai-llm` | Git SHA |
| AI 문제 생성 | `ai` | `cosmos-ai-make-problem` | Git SHA |
| AI 문제 전달 | `ai` | `cosmos-ai-problem-batch` | Git SHA |
| Judge API | `judge` | `cosmos-judge-api` | Git SHA |
| Judge Worker | `judge` | `cosmos-judge-worker` | Git SHA |
| AI PostgreSQL | `database` | `ai-postgres` | PostgreSQL 버전 |
| Judge PostgreSQL | `database` | `judge-postgres` | PostgreSQL 버전 |
| Backend MySQL | `database` | `be-mysql` | MySQL 버전 |
| Judge Redis Queue | `queue` | `judge-redis-queue` | Redis 버전 |
| Backend Redis | `cache` | `be-redis` | Redis 버전 |

모든 행의 `part-of`는 `cosmos`이며, 현재 `instance`는 `name`과 동일하게 사용한다.

## Deployment·종료·PDB

| 항목 | Spring / AI / Judge API | Judge Worker |
| --- | --- | --- |
| strategy | RollingUpdate | RollingUpdate |
| maxUnavailable | 0 | 1 |
| maxSurge | 1 | 25% |
| minReadySeconds | 15초 | 10초 |
| progressDeadlineSeconds | 600초 | 600초 |
| revisionHistoryLimit | 5 | 5 |
| terminationGracePeriodSeconds | 60초 | 60초 |

종료 순서는 SIGTERM → readiness 실패 → 신규 요청·Queue 소비 중단 → 진행 작업 완료 → 결과 저장·ack다. `preStop`은 endpoint 전파를 위해 최대 10초를 사용한다. Grace period 안에 끝나지 않은 Judge 작업은 ack하지 않고 visibility timeout 뒤 재처리한다.

| 워크로드 | PDB 초기 정책 | 이유 |
| --- | --- | --- |
| Auth/Core/Battle | `minAvailable: 1` | 자발적 중단 중 최소 1개 유지 |
| AI LLM / Judge API | `minAvailable: 1` | 내부 기능 전체 중단 방지 |
| Judge Worker | `maxUnavailable: 25%` | Queue 재처리를 허용하며 drain 속도 확보 |
| 단일 replica DB/Redis | 적용 보류 | 가용성을 만들지 못하고 drain만 막을 수 있음 |

## AI CronJob·Job

두 작업은 모두 AI FastAPI/Python 영역의 컨테이너 이미지를 사용한다. 웹 서버를 상시 실행하는 Deployment가 아니라, 예약 시각에 명령을 실행하고 종료하는 CronJob/Job으로 배포한다.

| 항목 | 문제 생성 01:00 | Core 전달 03:00 | 이유 |
| --- | --- | --- | --- |
| timeZone | Asia/Seoul | Asia/Seoul | 운영 시각 명확화 |
| concurrencyPolicy | Forbid | Forbid | 이전 실행 중 다음 회차 금지 |
| parallelism / completions | 1 / 1 | 1 / 1 | 단일 Pod·단일 성공 |
| startingDeadlineSeconds | 3600 | 3600 | 누락 후 1시간 내 지연 실행 |
| backoffLimit | 3 | 3 | 최초 실행 외 최대 3회 재시도 |
| successful / failed history | 0 / 0 | 0 / 0 | 완료 이력은 영속 상태와 중앙 로그로 보존할 예정 |
| ttlSecondsAfterFinished | 300 | 300 | 로그 전송 여유 후 Job·Pod 삭제 |
| activeDeadlineSeconds | 5400 조건부 | 1800 조건부 | 무한 실행 방지 |
| restartPolicy | Never | Never | Job Controller가 재시도 관리 |

03:00 Job은 01:00 Job 객체가 아니라 영속 저장소의 batch ID·완료 상태·생성 버전·결과 건수를 확인한다. 생성과 Core 저장 요청에는 멱등 키를 사용한다. `activeDeadlineSeconds`는 최소 7일 실행시간 P99의 1.5배로 재검증한다.

# 3. 서비스별 리소스

## Spring Auth·Core·Battle

- Access JWT는 각 Spring 서비스가 로컬 검증한다.
- Auth는 로그인·재발급과 Redis의 Refresh Token 활성 상태·폐기를 담당한다.
- Ready Pod당 90 RPS를 초기 운영 목표로 사용한다.
- Battle의 예측 가능한 공개 시각에는 최소 replica 4를 적용하고 종료 후 HPA가 축소한다.

## AI LLM·Judge

- AI LLM과 Judge API는 Spring Core에서만 호출하는 내부 워크로드다.
- AI LLM은 외부 모델 응답을 기다리는 I/O 비중이 크므로 Active Requests를 주 확장 지표로 사용한다.
- Judge API는 요청 검증과 Redis Queue 적재를 담당한다.
- Judge Worker는 Service 없이 Redis Queue에서 작업을 소비하며, 처리 실패 작업은 재처리 가능해야 한다.

## Stateful

- MySQL, PostgreSQL, Redis는 StatefulSet으로 배치한다.
- 현재 replica 1은 데이터 복제나 자동 failover를 제공하지 않는다.
- 고가용성과 RPO/RTO는 복구 테스트 후 별도로 확정한다.
# 4. Probes

startupProbe 성공 전에는 readiness와 liveness 판정을 시작하지 않는다.

- readiness는 신규 트래픽 또는 Queue 작업을 받을 수 있는지 판단한다.
- liveness는 프로세스 교착처럼 재시작으로만 복구 가능한 상태만 판단한다.
- DB·Redis·외부 LLM 장애는 liveness에 포함하지 않는다.
- startup과 liveness의 `successThreshold`는 Kubernetes 제약에 따라 1로 설정한다.
- readiness의 `successThreshold`도 빠른 복귀를 위해 초기값 1을 사용한다.

| 워크로드 | Probe | 방식·경로 | periodSeconds | timeoutSeconds | failureThreshold | 판정 시간 |
| --- | --- | --- | --- | --- | --- | --- |
| Spring | startup | HTTP `/actuator/health/startup` | 5초 | 2초 | 12회 | 최대 60초 |
| Spring | readiness | HTTP `/actuator/health/readiness` | 5초 | 2초 | 3회 | 약 15초 |
| Spring | liveness | HTTP `/actuator/health/liveness` | 10초 | 2초 | 3회 | 약 30초 |
| AI LLM (FastAPI) | startup | HTTP `/health/startup` | 2초 | 2초 | 15회 | 최대 30초 |
| AI LLM (FastAPI) | readiness | HTTP `/health/readiness` | 5초 | 2초 | 3회 | 약 15초 |
| AI LLM (FastAPI) | liveness | HTTP `/health/liveness` | 10초 | 2초 | 3회 | 약 30초 |
| Judge API (Rails) | startup | HTTP `/health/startup` | 5초 | 2초 | 12회 | 최대 60초 |
| Judge API (Rails) | readiness | HTTP `/health/readiness` | 5초 | 2초 | 3회 | 약 15초 |
| Judge API (Rails) | liveness | HTTP `/health/liveness` | 10초 | 2초 | 3회 | 약 30초 |
| Judge Worker | startup | exec: Rails·런타임·Queue 초기화 | 5초 | 2초 | 12회 | 최대 60초 |
| Judge Worker | readiness | exec: Queue 연결·작업 수신 가능 | 5초 | 2초 | 3회 | 약 15초 |
| Judge Worker | liveness | exec: 프로세스 heartbeat | 10초 | 2초 | 3회 | 약 30초 |
| DB / Redis | startup | native ping | 10초 | 3초 | 10회 | 최대 100초 |
| DB / Redis | readiness | native ping + 쓰기 가능 상태 | 10초 | 3초 | 3회 | 약 30초 |
| DB / Redis | liveness | native process ping | 10초 | 3초 | 6회 | 약 60초 |

## 설정 근거

- FastAPI는 v2에서 보통 5초 이내에 기동했다. 느린 환경에서 3배인 15초를 예상하고 다시 안전 여유를 두어 30초까지 허용한다.
- Spring은 v2에서 보통 10초 이내에 기동했다. 느린 환경에서 최대 30초를 예상하고 안전 여유를 두어 60초까지 허용한다.
- Judge API와 Worker는 Rails와 실행 런타임 초기화가 필요하므로 Spring과 동일하게 최대 60초를 허용한다.
- readiness는 5초마다 검사하고 3회 연속 실패한 약 15초 뒤 트래픽 또는 Queue 작업 대상에서 제외한다.
- liveness는 컨테이너를 재시작하기 때문에 영향이 크므로 실패를 3번까지 확인하도록 하고 10초마다 검사한다.
- `timeoutSeconds: 2`는 개별 Probe가 2초 안에 응답하지 않으면 해당 검사를 1회 실패로 처리한다는 뜻이다.
    - probe는 내부 상태만 확인하는 가벼운 요청이 때문에 2초 안에 응답하지 않으면 실패로 간주한다.
- DB·Redis는 Stateful에 probe 요청도 커넥션과 CPU를 사용하기 때문에 10초 정도로 좀 여유롭게 요청 타임을 가져가도록 설정
# 5. QoS·CPU·Memory

## 스케일링 단위 정의

Pod 1개는 `requests`와 부하테스트로 검증한 처리량을 하나의 스케일링 단위로 본다.

> Spring Pod 1개 = CPU request 1코어 + Memory request 1Gi + 운영 목표 약 90 RPS
>

HPA에서 Ready Pod당 평균 요청량이 90 RPS를 넘거나 CPU 사용률이 request 대비 70%를 넘으면 replica 증설을 시작

Pod 1개가 늘어나면 스케줄러가 노드에 CPU 1코어와 Memory 1Gi를 추가로 예약하고, 서비스 처리 목표는 약 90 RPS 증가한다. `limits`는 예약량이나 처리량 산정 단위가 아니라 신규 Pod가 준비되는 동안 순간 부하를 흡수하기 위한 상한으로 설정

## Spring 부하테스트 근거

| 테스트 단위 | 결과 | 설계 반영 |
| --- | --- | --- |
| 0.5 vCPU / 1Gi | 40 RPS 이상에서 CPU 100%와 지연 급증 | Spring 스케일링 단위에서 제외 |
| 1 vCPU / 2Gi, 약 75 RPS | CPU 40–45%, 낮은 P95 유지 | 1코어를 최소 실행 단위로 채택 |
| 1 vCPU / 2Gi, Peak 약 140 RPS | CPU 66–68%, P95 약 200ms, HikariCP 40개 포화 | 지속 운영점이 아닌 비상 상한으로 사용 |
| 운영 목표 90 RPS | 포화점 전에 확장하고 신규 Pod 기동시간의 처리 여유 확보 | HPA Ready Pod당 RPS 목표 |

90 RPS는 단일 Pod의 최대 처리량이 아니라 지연과 커넥션 풀이 급격히 악화되기 전에 확장하는 기준

## 워크로드별 Resource·QoS

| 워크로드 | CPU Request / Limit | Memory Request / Limit | QoS | 스케일링 단위·설정 근거 |
| --- | --- | --- | --- | --- |
| Spring Auth | 1 / 2 CPU | 1 / 2Gi | Burstable | 초기 90 RPS/Pod 단위. 로그인·갱신 스파이크는 CPU burst로 흡수 |
| Spring Core | 1 / 2 CPU | 1 / 2Gi | Burstable | 부하테스트로 검증한 기준 단위. 90 RPS 또는 CPU 70%에서 HPA 확장 |
| Spring Battle | 1 / 2 CPU | 1 / 2Gi | Burstable | 초기 90 RPS/Pod 단위. Battle Peak는 replica 증가로 처리 |
| AI LLM | 250m / 500m | 512Mi / 1Gi | Burstable | 3–5초 외부 LLM 대기 중심이므로 RPS가 아닌 Active Requests 기준 확장 |
| Judge API | 250m / 1 CPU | 512Mi / 1Gi | Burstable | Queue 적재 중심. 처리량 실측 전까지 RPS·CPU HPA를 보조 기준으로 사용 |
| Judge Worker | 2 / 2 CPU | 2 / 2Gi | Guaranteed | 2 vCPU·`COUNT=2` 실측 조건과 동일. Redis Queue 길이·oldest age를 기준으로 KEDA가 Worker 단위 확장 |
| AI 문제 생성 FastAPI Job | 250m / 1 CPU | 512Mi / 1Gi | Burstable | FastAPI/Python 기반. 외부 LLM 대기 중심이며 HPA 대상이 아닌 단일 Job |
| AI 문제 전달 FastAPI Job | 100m / 500m | 256Mi / 512Mi | Burstable | FastAPI/Python 기반. 생성 결과를 읽어 Spring Core로 전달하는 단순 I/O Job |

## QoS 선택 이유

- Spring과 일반 API는 request로 노드 용량과 최소 성능을 보장하면서, scale-out 완료 전에는 limit까지 순간 CPU·Memory를 사용할 수 있도록 Burstable을 적용한다.
- Spring Memory request 1Gi는 기동 시 600Mi 이상이 필요한 JVM과 Heap·Non-Heap 여유를 포함한다. 2Gi limit은 비정상적인 메모리 확장을 제한하며 JVM Heap 상한도 컨테이너 limit에 맞게 설정한다.
- Judge Worker는 CPU 집약 작업의 실행시간 예측과 Worker 간 간섭 방지가 중요하므로 CPU·Memory request와 limit을 동일하게 설정한다.
- Guaranteed 판정은 Pod의 모든 Container와 Sidecar가 CPU·Memory request와 limit을 동일하게 가져야 한다. 하나라도 다르면 Pod 전체가 Burstable이 된다.
- AI·Judge API·CronJob 수치는 아직 독립 한계 테스트 전 초기값이며, Spring의 90 RPS 단위를 그대로 적용하지 않는다.
- 운영 workload는 LimitRange 기본값에 의존하지 않고 CPU·Memory·ephemeral-storage requests/limits를 명시한다.

## 검증 기준

- Spring은 90 RPS/Ready Pod에서 CPU, P95/P99, 오류율, HikariCP 대기와 GC를 함께 측정한다.
- 90 RPS를 넘긴 뒤 HPA가 원하는 replica를 계산하고 새 Pod가 Ready가 될 때까지 기존 Pod가 오류 없이 처리하는지 검증한다.
- Pod 1개 증가 시 노드에 1 CPU·1Gi request가 실제 예약되는지와 Cluster Autoscaler가 Pending Pod를 기준으로 확장하는지 확인한다.
- Auth·Core·Battle의 요청 비용이 다르면 서비스별 RPS 목표와 requests를 분리한다.
# 6. ConfigMap·Secret

## ConfigMap

- 실행 환경, 내부 서비스 주소, feature flag, timeout, 일반 튜닝값.
- 환경별 값은 dev·stage·prod Overlay에서 분리한다.
- 설정 변경이 프로세스 재시작을 요구하면 checksum annotation 또는 GitOps 배포로 rollout한다.
- 설정 키 목록과 변경 시 재시작 필요 여부는 서비스별로 추가 확정한다.

## Secret

- DB 인증정보, Redis 인증정보, 외부 LLM API Key, 서명 키 등 민감값을 저장한다.
- Kubernetes Secret의 base64는 암호화가 아니므로 EKS Secret encryption과 외부 비밀 저장소 도입을 검토한다.
- Secret 접근은 Namespace와 ServiceAccount별 최소 권한으로 제한한다.
- 생성·회전·폐기·유출 대응, 변경 시 재배포 방식을 Runbook으로 관리한다.
- Secret 값은 문서와 Git 저장소에 기록하지 않는다.
# 7. PV·PVC·StorageClass

## StatefulSet·PVC

| Namespace | StatefulSet | 데이터 | Replica | PVC 이름 | Pod당 용량 |
| --- | --- | --- | --- | --- | --- |
| `prod` | `be-mysql` | 회원·문제·배틀 핵심 데이터 | 1 | `data-be-mysql-0` | 30Gi |
| `prod` | `ai-postgres` | AI 문제·생성 데이터 | 1 | `data-ai-postgres-0` | 30Gi |
| `prod` | `judge-postgres` | 채점 결과·실행 데이터 | 1 | `data-judge-postgres-0` | 30Gi |
| `prod` | `be-redis` | Refresh Token·캐시 | 1 | `data-be-redis-0` | 5Gi |
| `prod` | `judge-redis-queue` | 코드 채점 대기 Queue | 1 | `data-judge-redis-queue-0` | 5Gi |

## StorageClass·PV·PVC 정책

| 항목 | 초기값 | 이유 |
| --- | --- | --- |
| Provisioner | EBS CSI | EKS의 EBS 동적 프로비저닝 |
| StorageClass | `gp3-retain` | 성능 조정과 삭제 보호 |
| reclaimPolicy | Retain | PVC 오삭제 시 EBS 보존 |
| volumeBindingMode | WaitForFirstConsumer | Pod의 실제 노드·AZ와 볼륨 배치 일치 |
| allowVolumeExpansion | true | 용량 확장 허용 |
| accessMode | ReadWriteOnce | EBS 단일 노드 연결 특성 |
| StatefulSet PVC retention | 삭제·축소 모두 Retain | 삭제·축소 실수 방어 |

PVC는 노드마다 미리 만드는 방식이 아니라 StatefulSet의 `volumeClaimTemplates`가 Pod별 PVC를 요청하고, EBS CSI가 PV/EBS를 동적으로 생성하는 방식이다.

- DB 초기 용량은 30Gi, Redis는 5Gi다.
- 사용률 70%에서 확장 검토, 80%에서 확장 실행 경고를 발생시킨다.
- PVC 자동 축소는 사용하지 않는다.
- 용량과 함께 IOPS, throughput, latency, WAL/binlog 증가량을 확인한다.
- Retain은 고아 볼륨 비용을 만들므로 삭제 승인·태그·백업 확인 절차를 둔다.

## 백업·복구

EBS Snapshot과 DB 논리 백업을 분리하고 모두 실제 복구로 검증한다. 백업 성공 여부가 아니라 복구 완료시간과 데이터 정합성으로 RPO/RTO를 측정한다. 단일 AZ와 replica 1은 고가용성이 아니며, 요구 RPO/RTO를 충족하지 못하면 RDS 또는 ElastiCache 전환을 검토한다.

# 8. ServiceAccount·RBAC·IAM
- ServiceAccount는 Pod의 Kubernetes 내부 신원이다.
- 사람과 CI/CD는 EKS 인증 주체를 Kubernetes RBAC Group에 연결해 최소 권한을 부여한다.
- IAM은 EKS API에 인증하는 주체를 식별하고, RBAC은 Kubernetes 리소스 동작을 허가하므로 서로 대체하지 않는다.
- Namespace 배포 권한은 Role·RoleBinding으로 제한한다.
- ClusterRole은 cluster scope가 필요한 경우에만 사용한다.
- Secret 조회·수정, exec, port-forward, impersonate 권한은 별도 승인 대상으로 둔다.
- Pod가 AWS API를 호출하면 EKS Pod Identity 또는 IRSA 계열의 전용 IAM Role을 ServiceAccount에 연결한다.
- 애플리케이션이 Node IAM Role을 공유하지 않도록 한다.
- Kubernetes API 호출이 필요 없는 Pod는 `automountServiceAccountToken: false`를 기본으로 한다.
# 9. Pod Security


| 설정 | 정책값 | 목적 |
| --- | --- | --- |
| `runAsNonRoot` | true | root UID 실행 방지 |
| `allowPrivilegeEscalation` | false | 실행 중 권한 상승 방지 |
| `privileged` | false | 호스트 수준 권한 차단 |
| `capabilities.drop` | ALL | 불필요한 Linux capability 제거 |
| `seccompProfile.type` | RuntimeDefault | 런타임 기본 syscall 필터 적용 |
| `readOnlyRootFilesystem` | true | 이미지 루트 파일시스템 변조 방지 |
| `hostNetwork/hostPID/hostIPC` | false | 노드 namespace 공유 차단 |

prod Namespace는 Pod Security Admission Restricted 수준을 목표로 한다. 공식 DB 이미지나 쓰기 경로 때문에 예외가 필요하면 `emptyDir`·PVC 분리 가능성을 먼저 검토하고 예외 사유를 기록한다. Judge 사용자 코드 실행은 일반 애플리케이션보다 강한 격리를 적용한다.

## Judge Worker 예외

Judge Worker는 위 정책의 예외로 `privileged: true`를 적용한다. `isolate`가 사용자 코드 샌드박스를 만들 때 높은 권한을 사용하고, 현재 ECS 구성도 `privileged = true`로 운영 중이기 때문이다. 다른 워크로드는 `privileged: false`를 유지한다.

Worker는 다음 통제를 함께 적용한다.

- Taint와 `nodeSelector`로 Judge 전용 노드에만 배치한다.
- 인터넷과 메타데이터 주소로 나가는 통신을 차단한다.
- 노드 IAM Role과 Worker Secret은 최소 권한으로 제한한다.

Restricted를 `enforce`로 적용한 Namespace에서는 Worker가 거부되므로, 적용 전에 Worker의 Namespace 분리 여부를 확정한다. gVisor 등 런타임 격리는 후속 과제로 검토한다.

# 10. Scheduling

## Node Group

| Node Group | 주요 워크로드 | 인스턴스 | 방식 | Min / Desired / Max | 선택 이유 |
| --- | --- | --- | --- | --- | --- |
| `system-ng` | CoreDNS, CA, Karpenter, KEDA, Controller | `t3.large` | On-Demand | 2 / 2 / 3 | 핵심 Add-on 격리 |
| `application-ng` | Spring, AI LLM, Judge API, AI Job | `t3.xlarge` | On-Demand | 2 / 2 / 6 | burst 대응과 평시 비용 절감 |
| `judge-base-ng` | 상시 Worker 6개 | `c7i.2xlarge` | On-Demand | 2 / 2 / 2 | 증설 전 목표 시간을 지키는 기본 채점 용량 보장 |
| `stateful-ng` | MySQL, PostgreSQL, Redis | `m7i.xlarge` | On-Demand | 2 / 2 / 3 | CPU·메모리·EBS I/O 안정성 |

`judge-dynamic`은 Managed Node Group이 아니라 Karpenter NodePool이다. 구성은 11장 Node Autoscaling에서 정의한다.

## system-ng 분리 이유

> 애플리케이션과 시스템 Pod가 동일한 노드를 사용한다면 트래픽이 늘어나 애플리케이션 CPU, Memory가 포화되었을 때 Cluster Autoscaler와 같은 Controller도 동작하지 않는 상황이 생길 수 있기 때문에 분리했다.
>
>
> 즉, 애플리케이션의 장애가 클러스터 장애로 이어질 수 있기 때문이다.
>

`system-ng`는 EKS Control Plane을 실행하는 노드가 아니다. EKS Control Plane은 AWS가 별도로 관리하며, 이 Node Group에는 클러스터 운영을 위해 워커 노드에서 실행되어야 하는 CoreDNS, Cluster Autoscaler, Metrics Server, EBS CSI Controller 등등의 Controller를 배치한다. kube-proxy, VPC CNI Node Agent, EBS CSI Node처럼 노드마다 필요한 DaemonSet은 전용 Node Group에 한정하지 않고 각 노드에서 실행한다.

## Node Label·Taint

| Node Group | Label | Taint |
| --- | --- | --- |
| `system-ng` | `workload-class=system` | `dedicated=system:NoSchedule` |
| `application-ng` | `workload-class=application` | 없음 |
| `judge-base-ng`, `judge-dynamic` | `workload-class=judge` | `dedicated=judge:NoSchedule` |
| `stateful-ng` | `workload-class=stateful` | `dedicated=stateful:NoSchedule` |

Label은 Pod가 선택할 노드 역할을 나타내고, Taint는 허용되지 않은 Pod의 진입을 막는다. EKS 기본 Label인 `eks.amazonaws.com/nodegroup`과 `eks.amazonaws.com/capacityType`은 그룹·구매 방식 식별에 사용한다.

## Pod 배치·Affinity

| 워크로드 | 필수 조건 | 선호 조건·분산 |
| --- | --- | --- |
| Spring / AI / Judge API / Job | `workload-class=application` | 서비스별 hostname 분산 |
| Judge Worker | `workload-class=judge`  • judge toleration | 상시 6개는 `judge-base-ng`, 초과분은 `judge-dynamic`. hostname 분산 |
| DB / Redis | `workload-class=stateful`  • stateful toleration | Stateful Pod 간 hostname 분산 |
| 시스템 Add-on | `workload-class=system`  • system toleration | Controller replica hostname 분산 |

전용 Node Group 경계는 `nodeSelector`와 Taint/Toleration으로 강제한다. Pod 분산은 preferred affinity로 두어 용량 부족 시 Pending 고착을 막는다. Spot 우선 선택은 Karpenter NodePool이 담당한다. 단일 AZ이므로 `kubernetes.io/hostname`, `maxSkew: 1`, `ScheduleAnyway`를 기본으로 사용한다.

## PriorityClass·Drain

- 우선순위는 `cosmos-platform-critical` → `cosmos-api` → `cosmos-batch` 순서다.
- 초기 `preemptionPolicy: Never`로 강제 퇴거 없이 스케줄링 순서만 구분한다.
- PDB로 RollingUpdate와 scale-down 중 동시 퇴거 수를 제한한다.
- Judge는 종료 시 작업을 완료하거나 Queue로 반환하고, Stateful은 DB 정상 종료와 PVC 재연결을 검증한다.
# 11. Autoscaling

## HPA 목표

| 워크로드 | 주요 지표 | 보조 지표 | 목표 | min / 예정 Peak min / max |
| --- | --- | --- | --- | --- |
| Auth | Ready Pod당 RPS | CPU | 90 RPS, CPU 70% | 2 / - / 3 |
| Core | Ready Pod당 RPS | CPU | 90 RPS, CPU 70% | 2 / - / 4 |
| Battle | Ready Pod당 RPS | CPU | 90 RPS, CPU 70% | 2 / 4 / 6 |
| AI LLM | ActiveAIRequests | CPU | Pod당 40 active | 2 / - / 4 |
| Judge API | RPS | CPU | 부하테스트 후 확정 | 2 / - / 4 |

| 대상 | scaleUp | scaleDown |
| --- | --- | --- |
| API·AI | 안정화 0초, 60초당 100% 또는 2 Pods 중 큰 증가값 | 안정화 300초, 60초당 최대 25% 또는 1 Pod 중 작은 감소값 |

여러 지표를 사용하면 가장 큰 desired replica를 선택한다. custom/external metrics가 실패해도 CPU와 최소 replica가 안전망이 되도록 하고 즉시 경고한다. HPA가 관리하는 `replicas`를 GitOps가 반복 덮어쓰지 않게 필드 소유권을 분리한다.

## Judge Worker KEDA

Judge Worker는 HTTP 요청이 아니라 Redis Queue에서 작업을 소비하므로 RPS·CPU 기반 HPA가 아닌 KEDA로 확장한다. KEDA가 생성한 HPA 1개만 사용하며, 같은 Deployment에 별도 HPA를 두지 않는다.

Queue는 `judge-redis-queue`의 단일 대기열이며 모든 Worker가 공유한다.

### 산정 기준

| 항목 | 값 | 근거 |
| --- | --- | --- |
| 처리 p95 | 1.62초 | 샌드박스·컴파일 1회 재사용 개선 후 실측 |
| Worker당 계획 처리량 | 2 jobs/s | 2 vCPU, `COUNT=2` |
| Worker당 실측 처리량 | 1.66 jobs/s | 3차 부하테스트 |
| 상시 처리량 | 12 jobs/s, 실측 기준 약 10 jobs/s | `judge-base-ng` 2대, Worker 6개 |
| 노드 증설 시간 | 1~2분 | 가정값, 구축 후 측정 |
| 백엔드 타임아웃 | 30초 | 거절선 산출 기준 |

노드 증설에는 1~2분이 걸리므로 그 전까지 목표 시간을 지키는 것은 상시 노드뿐이다.

| 목표 완료 시간 | **10초 (선택)** | 15초 | 20초 |
| --- | --- | --- | --- |
| 허용 대기 (목표 − 1.62초) | **8.38초** | 13.38초 | 18.38초 |
| Worker당 Queue (2 × 허용 대기 × 0.8) | **13건** | 21건 | 29건 |
| 상시 Worker 6개가 목표 안에 받는 Queue | **78건** | 126건 | 174건 |

실측 처리량으로 검증하면 13건은 약 7.83초에 처리되어 허용 대기 8.38초 안에 들어온다.

### Queue 구간별 동작

거절선은 실측 처리량과 백엔드 타임아웃으로 산출한다. Worker당 거절선은 `1.66 × (30 − 1.62) ≈ 47건`이다.

| Queue 길이 (Ready Worker 6개 기준) | 구간 | 동작 |
| --- | --- | --- |
| 0~78건 | 10초 안 처리 | 상시 노드가 처리 |
| 79~282건 | 증설 구간 | 10초는 넘지만 30초 전 완료를 목표로 하고, KEDA와 Karpenter가 증설 |
| 282건 초과 | 503 거절 | 신규 제출을 `Retry-After`와 함께 거절 |

- 확장: `Worker 수 = min(20, max(6, ⌈Queue ÷ 13⌉))`
- 거절: `Queue > Ready Worker × 47`
- 거절 판정 위치는 구현 단계에서 확정한다.

### ScaledObject

| 항목 | 값 |
| --- | --- |
| scaleTargetRef | `cosmos-judge-worker` Deployment |
| min / max | 6 / 20 |
| pollingInterval | 10초 |
| Redis 트리거 | `listLength: 13` |
| Prometheus 트리거 | oldest message age 6초, `metricType: Value` |
| fallback | `failureThreshold: 3`, `replicas: 6` |
| scaleUp | 안정화 0초, 15초당 500% 또는 30 Pods 중 큰 증가값 |
| scaleDown | 안정화 600초, 60초당 최대 20% 감소 |
| 인증 | `TriggerAuthentication` + Secret `judge-redis-keda` |

oldest age 임계값은 허용 대기 8.38초에 0.8을 곱한 값에서 산출한다. `metricType`이 기본값 `AverageValue`이면 `age ÷ 6`을 Worker 수로 계산해 사실상 증설되지 않으므로 `Value`를 사용한다. 이 트리거는 gVisor 오버헤드나 언어 비율 변화로 처리 속도가 떨어지는 경우를 잡는 역할이다.

`listName`은 실행 환경의 Redis에서 확인한 키로 확정한다. 이름이 틀리면 KEDA가 오류 없이 Queue를 0으로 읽어 증설하지 않을 수 있다. Prometheus 트리거는 관측성 설계에서 해당 메트릭을 수집한 뒤 활성화한다.

### Peak 검증

코드 채점 Peak가 30초 지속되고 그동안 증설 노드가 도착하지 않는다고 가정한다. 제출 1건은 Worker 작업 1건으로 계산한다.

| 유입량 | 계획 처리량 12 jobs/s | 실측 처리량 10 jobs/s |
| --- | --- | --- |
| 10 jobs/s | 충족 | 충족 |
| 16 jobs/s | 대기 10초, 목표 미달 | 대기 18초, 목표 미달 |
| 20 jobs/s | 대기 20초, 목표 미달 | 28초쯤부터 거절 |

10초 목표는 30초 Peak 기준 유입량 약 12.6 jobs/s까지 보장한다. 그 이상의 Peak에서는 30초 안에 완료하는 것을 목표로 한다. 이 구간에서 10초 위반이 반복되면 `judge-base-ng`를 3대, Worker 9개로 늘린다.

### 남은 리스크

- 처리량은 Docker 실측값으로, gVisor 오버헤드와 실제 언어 비율이 반영되지 않았다. 구축 후 재측정하여 `listLength`와 거절선을 보정한다.
- Redis Queue가 replica 1이므로 Redis 장애 시 채점 접수와 처리가 모두 중단된다.

## Node Autoscaling·Spot fallback

| 대상 | 관리 주체 | 방식 |
| --- | --- | --- |
| `system-ng`, `application-ng`, `stateful-ng` | Cluster Autoscaler | Pending Pod의 requests와 배치 조건에 맞는 Managed Node Group 확장 |
| `judge-base-ng` | 고정 2대 | 상시 Worker 6개 |
| `judge-dynamic` | Karpenter | Burst Worker용 NodePool |

| `judge-dynamic` 항목 | 값 |
| --- | --- |
| 인스턴스 | C 계열 `2xlarge` 이상, 복수 타입 허용 |
| 구매 방식 | Spot 우선, 부족 시 On-Demand |
| CPU 상한 | `limits.cpu: 64` |
| 필요 용량 | 추가 Worker 14개, `2xlarge` 기준 5대 |
| Taint | `dedicated=judge:NoSchedule` |
| Spot 회수 | 중단 알림 수신 → 노드 drain → 끝나지 않은 작업 재처리 |

1. KEDA가 Worker를 늘리고 `judge-base-ng`에 자리가 없으면 Worker가 Pending된다.
2. Karpenter가 Pending Worker의 requests와 배치 조건에 맞는 노드를 생성한다.
3. Queue가 비면 KEDA가 Worker를 축소하고, Karpenter가 빈 노드를 제거한다.

## Cluster Autoscaler와 Karpenter

| 항목 | Cluster Autoscaler | Karpenter |
| --- | --- | --- |
| 확장 단위 | 미리 만든 Node Group·ASG | NodePool 조건에 맞는 개별 EC2 |
| 인스턴스 선택 | 그룹에 지정한 타입 | Pod 요구에 맞춰 동적 선택 |
| 축소 | 그룹 안에서 불필요한 노드 제거 | 제거 또는 더 적합한 노드로 Consolidation |
| 수명주기 | Managed Node Group 업데이트 활용 | Drift·만료·Disruption 관리 |
| 운영 부담 | 상대적으로 낮음 | 설정·검증 범위가 넓음 |

역할과 인스턴스 계열이 명확한 상시 Node Group은 Managed Node Group + Cluster Autoscaler를 사용한다. Judge Burst는 Spot 확보 실패에 대비해 인스턴스 타입을 넓게 허용해야 하므로 Karpenter를 사용한다. 같은 용량 풀을 CA와 Karpenter가 동시에 관리하지 않도록 `judge-base-ng`와 `judge-dynamic`의 소유권을 분리한다.

VPA는 초기에는 Off 또는 recommendation-only로 사용한다. HPA 대상 Deployment에 자동 수직 확장을 동시에 적용하지 않으며 Spot fallback으로 사용하지 않는다.

# 12. LimitRange·ResourceQuota·변경 관리

## LimitRange 초기값

| 항목 | 기본값 |
| --- | --- |
| defaultRequest.cpu | 100m |
| defaultRequest.memory | 128Mi |
| default.cpu | 1 |
| default.memory | 1Gi |
| max.cpu per Container | 4 |
| max.memory per Container | 8Gi |

ResourceQuota requests 합계는 Node Group 최소 Allocatable의 70–80%를 초기 상한으로 잡아 시스템 Pod와 RollingUpdate 여유를 남긴다. prod에는 Pod 수, CPU·Memory requests/limits, PVC 수·Storage를 제한한다. AI CronJob과 Stateful 실측 전에는 최종 숫자를 확정하지 않는다.

GitOps/Argo CD에서 환경별 Overlay와 변경 이력을 관리한다. 배포 전 server-side dry-run, 스키마·정책·deprecated API 검사를 수행한다. Kubernetes, Managed Node Group, CoreDNS, kube-proxy, EBS CSI, Metrics Server, Cluster Autoscaler, KEDA와 Karpenter의 버전 호환성을 업그레이드 전에 확인한다.

# 13. NetworkPolicy

NetworkPolicy

> 쿠버네티스 안에서 어떤 Pod와 어떤 Pod 또는 외부 주소와 통신할 수 있는지 제한하는 방화벽 규칙
>
>
> Pod의 Label, Namespace, IP 대역, Port, Protocol을 기준으로 통신을 허용한다.
>
> - 정책이 없으면 기본적으로 Pod 간 통신을 허용하는 것이 디폴트값이다.
> - 즉, 특정 Pod에 취약점이 생겨 공격자가 컨테이너 안으로 들어온다면 다른 Pod로 접근할 수 있게 된다는 것이다.

### 서비스 연결 정책

```
외부 사용자
    │
    ▼
환경별 Gateway
    ├── Spring Auth
    ├── Spring Core
    └── Spring Battle

Spring Auth
    ├── MySQL
    └── Backend Redis

Spring Core
    ├── MySQL
    ├── AI LLM FastAPI
    └── Judge API

Spring Battle
    └── MySQL

AI LLM FastAPI
    ├── AI PostgreSQL
    └── LLM Gateway

AI 문제 생성 Job
    ├── AI PostgreSQL
    └── LLM Gateway

AI 문제 전달 Job
    ├── AI PostgreSQL
    └── Spring Core

Judge API
    ├── Judge Redis Queue
    └── Judge PostgreSQL

Judge Worker
    ├── Judge Redis Queue
    └── Judge PostgreSQL

모든 워크로드
    └── CoreDNS
```

- spring pod는 외부 직접 접근이 아닌 gateway를 통해서 접근하도록 한다

| 구분 | 출발지 | 목적지 | Protocol / Port | 허용 조건·목적 |
| --- | --- | --- | --- | --- |
| 기본 정책 | 모든 Pod | 모든 대상 | 전체 | `default-deny`로 Ingress·Egress 기본 차단 |
| 환경 격리 | `dev`, `stage`, `prod` | 다른 환경 Namespace | 전체 | 환경 간 통신 차단 |
| 환경 격리 | 동일 환경 워크로드 | 동일 환경 워크로드 | 명시된 포트 | 아래 허용 목록에 있는 통신만 허용 |
| 외부 진입 | Load Balancer | 환경별 Gateway | TCP 443 | 외부 HTTPS 진입, Security Group 병행 |
| Gateway | 동일 환경 Gateway | Spring Auth | Spring Service Port | 외부 Auth API 라우팅 |
| Gateway | 동일 환경 Gateway | Spring Core | Spring Service Port | 외부 Core API 라우팅 |
| Gateway | 동일 환경 Gateway | Spring Battle | Spring Service Port | 외부 Battle API 라우팅 |
| Backend DB | Spring Auth | Backend MySQL | TCP 3306 | 회원·인증 데이터 |
| Backend DB | Spring Core | Backend MySQL | TCP 3306 | 문제·회원·핵심 데이터 |
| Backend DB | Spring Battle | Backend MySQL | TCP 3306 | 배틀 데이터 |
| Backend Redis | Spring Auth | Backend Redis | TCP 6379 | Refresh Token 저장·조회 |
| Backend Redis | 실제 Cache 사용 Spring | Backend Redis | TCP 6379 | Cache 사용이 확정된 서비스만 추가 허용 |
| AI 호출 | Spring Core | AI LLM FastAPI | AI Service Port | 자연어 채점 요청 |
| Judge 호출 | Spring Core | Judge API | Judge Service Port | 코드 채점 요청 |
| AI DB | AI LLM FastAPI | AI PostgreSQL | TCP 5432 | AI 문제·채점 관련 데이터 |
| AI DB | AI 문제 생성 Job | AI PostgreSQL | TCP 5432 | 생성 문제 저장 |
| AI DB | AI 문제 전달 Job | AI PostgreSQL | TCP 5432 | 전달할 문제 조회 |
| LLM 호출 | AI LLM FastAPI | LLM Gateway | TCP, 내부 Service Port | 자연어 채점용 LLM 호출 |
| LLM 호출 | AI 문제 생성 Job | LLM Gateway | TCP, 내부 Service Port | 문제 생성용 LLM 호출 |
| 문제 전달 | AI 문제 전달 Job | Spring Core | Spring Core Service Port | 생성 문제를 Core로 전달 |
| Judge Queue | Judge API | Judge Redis Queue | TCP 6379 | 채점 작업 Queue 적재 |
| Judge Queue | Judge Worker | Judge Redis Queue | TCP 6379 | 채점 작업 소비·상태 처리 |
| Judge DB | Judge API | Judge PostgreSQL | TCP 5432 | 채점 요청·상태 조회 및 저장 |
| Judge DB | Judge Worker | Judge PostgreSQL | TCP 5432 | 채점 결과 저장 |
| 외부 LLM | LLM Gateway | 허용된 LLM Provider | TCP 443 | OpenAI·Anthropic·Bedrock 등 호출 |
| DNS | 모든 통신이 필요한 Pod | CoreDNS | UDP 53 | Service·외부 도메인 조회 |
| DNS | 모든 통신이 필요한 Pod | CoreDNS | TCP 53 | 큰 DNS 응답 및 UDP Fallback |
| KEDA | KEDA Operator | Judge Redis Queue | TCP 6379 | Queue 길이 조회 |
| 모니터링 | Monitoring 수집기 | 애플리케이션 Metrics Port | TCP, Metrics Port | 관측성 설계 후 추가 |
| 기본 차단 | Auth·Battle | AI LLM FastAPI·Judge API | 전체 | Core만 AI·Judge를 호출하도록 차단 |
| 기본 차단 | Judge API | Judge Worker | 전체 | Redis Queue 구조이므로 직접 연결 차단 |
| 기본 차단 | Judge Worker | 인터넷 | 전체 | 실행 코드의 외부 통신 차단 |
| 기본 차단 | AI 문제 전달 Job | LLM Gateway·외부 LLM | 전체 | 문제 전달은 LLM을 사용하지 않음 |
| 기본 차단 | 일반 Pod | 외부 LLM Provider | TCP 443 | LLM Gateway 우회 호출 차단 |
| 기본 차단 | 외부·Gateway | AI·Judge·DB·Redis | 전체 | 내부 워크로드 직접 노출 차단 |
| 기본 차단 | 모든 워크로드 | 표에 없는 목적지 | 전체 | 최소 권한 원칙에 따라 차단 |
# 13-1. Service Mesh

## Service Mesh

> 클러스터 내부에서 서비스와 서비스 사이의 통신을 공통 프록시 계층이 관리하도록 만드는 인프라 구조
>

❓왜 필요할까?

- 프록시를 사용해서 마이크로 서비스 간 통신을 인프라 레벨에서 관리할 수 있도록 도와준다
- service mesh가 없다면 모든 애플리케이션 서비스는 각 공통적인 트래픽 관리, 인증, 트레이싱 등을 적용해야하는 상황이 생긴다

크게 3가지 역할을 한다

1. 트래픽 관리
    - 라우팅, 부하 분산, 장애 격리
2. 보안
    - mTLS 등 보안 설정을 한다

        > 각 서비스에 자동으로 인증서를 발급하여 서비스 간 통신을 할 때 서로의 인증서를 확인하도록 도와준다
        >
    - 인가 처리도 할 수 있다
        - 특정 네임 스페이스에 존재하는 서비스가 특정 네임스페이스에 존재하는 서비스에만 요청이 가능하도록 설정할 수 있다.
    - 요청 경로에 대한 prefix 설정도 적용할 수 있음
    - http method에 대해서도 상세하게 설정할 수 있다
3. 가시성
    - 로깅, 트래싱, 메트릭 설정을 자동으로 구성해준다
    - jaeger/zipkin 같은 백엔드 서비스와 연동할 수 있다.

### service mesh가 없는 구조

```mermaid
flowchart LR
    CORE["Spring Core<br/>애플리케이션 코드"]
    SERVICE["AI ClusterIP Service"]
    AI["AI FastAPI Pod"]

    CORE -->|"HTTP 요청"| SERVICE
    SERVICE --> AI
```

### service mesh가 있는 구조

```mermaid
flowchart LR
    subgraph COREPOD["Spring Core Pod"]
        CORE["Spring Core"]
        CE["Envoy Sidecar"]
        CORE --> CE
    end

    subgraph AIPOD["AI FastAPI Pod"]
        AE["Envoy Sidecar"]
        AI["AI FastAPI"]
        AE --> AI
    end

    CE -->|"mTLS · Retry · 정책"| AE
    ISTIOD["Istio Control Plane<br/>istiod"] -. "정책·인증서 배포" .-> CE
    ISTIOD -. "정책·인증서 배포" .-> AE
```

# 14. Gateway 비교

## 1. Cosmos 서비스의 요구사항

| 영역 | 요구사항 |
| --- | --- |
| 라우팅 | Host, Path, Header Routing |
| TLS | TLS Termination, HTTPS Redirect |
| 인증 | JWT 검증, JWT `sub` 식별 |
| Rate Limit | IP·사용자·Route별 제한 |
| 배포 | Canary Traffic |
| 장애 제어 | Timeout, Retry, Circuit Breaker |
| Backend 관리 | Health Check, Outlier Detection |
| 가용성 | Envoy Pod 장애와 Node Drain 대응 |
| Kubernetes | Gateway API 중심 선언형 설정 |
| 격리 | Dev/Stage/Prod 데이터 플레인 분리 |
| 운영 | Prometheus, Access Log, Trace |
| 확장 | 추후 mTLS, Service Mesh, LLM Gateway |
- CNI와 Gateway가 강하게 결합되어 종속되는 경우는 Cilium밖에 없음

| 구현체 | 데이터 플레인 | 주요 장점 | 주요 단점 | COSMOS 적합성 |
| --- | --- | --- | --- | --- |
| Envoy Gateway | Envoy | Gateway API 중심, JWT·Rate Limit·장애 정책이 명확 | 벤치마크에서 Route 변경 오류, 직접 운영 필요 | 높음, PoC 필수 |
| Istio Gateway | Envoy | 안정적인 설정 변경, 추후 Mesh 확장 | 운영 복잡도, Rate Limit 저수준 설정 | 높음 |
| AWS ALB | AWS ALB | 관리형, ACM·WAF·Shield, 운영 단순 | 사용자별 Rate Limit·Circuit Breaker 부족 | 높음, 단순화안 |
| Kgateway/Agentgateway | Agentgateway/Envoy | 벤치마크 성능 우수, Gateway API 중심 | Agentgateway가 비교적 새로운 기술 | 중간 |
| Kong | NGINX/OpenResty | JWT·Rate Limit·API 관리 플러그인 풍부 | 공유 구성·동기화 문제 이력, 전용 CRD 복잡도 | 중간 |
| NGINX Gateway Fabric | NGINX | 익숙한 프록시, 기본 라우팅·TLS에 적합 | 고급 정책 제한, 벤치마크 Route 변경 오류 | 중간 이하 |
| Traefik | 자체 Go Proxy | 설치·동적 설정이 단순 | 대규모 Route·격리 테스트 문제 이력 | 중간 이하 |
| Cilium Gateway | Envoy | CNI·NetworkPolicy·Gateway 통합 | AWS VPC CNI를 대체해야 할 명분 필요 | 낮음 |
# 14-1. Envoy Gateway

## 도입 목적

Envoy Gateway는 외부 요청을 Spring Auth·Core·Battle로 전달하는 환경별 North-South 진입점이다. Gateway API를 중심으로 라우팅, TLS, JWT 선검증, Rate Limit, Canary, Timeout·Retry·Circuit Breaker를 선언적으로 관리하기 위해 사용한다.

- Core → AI FastAPI와 Core → Judge API는 공개 Gateway를 거치지 않고 ClusterIP로 직접 통신한다.
- 서비스 간 mTLS와 East-West 트래픽 제어는 현재 범위에서 제외하고, 필요성이 실측되면 Istio Ambient를 별도 검토한다.
- Envoy Gateway는 공식 Helm Chart로 Controller와 CRD를 설치하고, COSMOS 정책은 자체 Helm Chart로 관리한다.

## 외부 트래픽 구조

```mermaid
flowchart LR
    USER["사용자"] --> CF["CloudFront + AWS WAF"]
    CF -->|"/, /assets/*"| S3["S3 Frontend"]
    CF -->|"/api/* · Cache Disabled"| NLB["Internal NLB<br/>VPC Origin"]
    NLB --> ES["Prod Envoy Service"]
    ES --> E1["Envoy Pod 1"]
    ES --> E2["Envoy Pod 2"]
    E1 --> AUTH["Spring Auth"]
    E1 --> CORE["Spring Core"]
    E1 --> BATTLE["Spring Battle"]
    E2 --> AUTH
    E2 --> CORE
    E2 --> BATTLE
    CORE --> AI["AI FastAPI<br/>ClusterIP"]
    CORE --> JUDGE["Judge API<br/>ClusterIP"]
```

| 구간 | 담당 역할 |
| --- | --- |
| CloudFront | 정적 콘텐츠와 API 경로 분리, 동일 Origin 제공, 엣지 TLS |
| AWS WAF | 관리형 규칙, IP·공격 패턴·비정상 요청 차단 |
| Internal NLB | CloudFront VPC Origin에서 Envoy Service로 L4 전달 |
| Envoy Gateway | API 라우팅, JWT 선검증, 사용자·Route Rate Limit, 장애 제어 |
| Spring | 비즈니스 인가와 JWT 재검증, 실제 요청 처리 |

`/api/*` Behavior는 캐시를 비활성화하고 Authorization, 필요한 Cookie·Query·Method·Body를 Origin으로 전달한다. CloudFront에서 Envoy까지의 HTTP/TLS 방식과 원본 IP 전달은 PoC 후 확정한다.

## 설치 및 책임 분리

| 배포 단위 | 관리 방식 | 포함 리소스 |
| --- | --- | --- |
| Gateway API·Envoy Gateway CRD | 공식 CRD Helm Chart | Gateway API CRD, Envoy Gateway 확장 CRD |
| Envoy Gateway Controller | 공식 Helm Chart | Controller Deployment, RBAC, ServiceAccount, ConfigMap |
| COSMOS Gateway 설정 | 자체 Helm Chart | GatewayClass, EnvoyProxy, Gateway, HTTPRoute, 정책 CR |
| NLB·CloudFront·WAF·Security Group | Terraform/CDK | AWS 네트워크와 엣지 보안 리소스 |
| Rate Limit Redis | 자체 Helm Chart 또는 Terraform | 클러스터 Redis 또는 ElastiCache |

CRD는 일반 리소스보다 먼저 설치되어야 하므로 CRD Chart와 Controller Chart를 분리한다. Controller Chart에서는 CRD 중복 설치를 비활성화한다. Argo CD Sync Wave는 `CRD → Controller → Gateway 설정 → Application Route` 순으로 적용한다.

## 환경별 데이터 플레인

Controller와 GatewayClass는 클러스터에 한 세트를 두고, Gateway와 Envoy 데이터 플레인은 dev·stage·prod 환경별로 분리한다.

| 구성 요소 | 수량·정책 |
| --- | --- |
| EKS Cluster | 1 |
| Envoy Gateway Controller | 1세트 |
| GatewayClass | 1 |
| EnvoyProxy | 환경별 1개 |
| Gateway | dev·stage·prod 각 1개 |
| Envoy Deployment·Service | 환경별 별도 Fleet |
| Prod Envoy Pod | 최소 2개 |
| Stage Envoy Pod | 초기 1개 |
| Dev Envoy Pod | 초기 1개 |
| mergeGateways | false |

환경별 분리 이유는 dev·stage 설정 오류의 prod 전파 방지, TLS·Route·정책 격리, prod 독립 HPA, 로그·메트릭 구분이다. Envoy 데이터 플레인의 replicas, resources, PDB, HPA, nodeSelector, topology spread는 Controller가 생성하는 Deployment를 직접 수정하지 않고 `EnvoyProxy` CR로 선언한다.

## 라우팅

| Route | 외부 노출 | Backend |
| --- | --- | --- |
| Auth API | 허용 | Spring Auth ClusterIP |
| Core API | 허용 | Spring Core ClusterIP |
| Battle API | 허용 | Spring Battle ClusterIP |
| AI LLM | 금지 | Core에서 ClusterIP 호출 |
| Judge API | 금지 | Core에서 ClusterIP 호출 |
| DB·Redis | 금지 | 허용된 Pod만 직접 연결 |

Host·Path·Header 기반 조건은 `HTTPRoute`로 정의하고 Canary는 `backendRefs.weight`로 구성한다. Service selector에는 version을 포함하지 않고, Canary Backend를 분리할 때는 별도 Service와 안정적인 instance label을 사용한다.

## TLS·JWT·보안

- 사용자 TLS는 CloudFront에서 종료한다.
- CloudFront → Envoy 구간 암호화 방식은 NLB VPC Origin 제약과 인증서 운영 방식을 PoC하여 확정한다.
- Gateway는 JWT 서명과 만료를 선검증하고, Spring은 비즈니스 인가 전에 JWT를 다시 검증한다.
- Auth만 Private Key를 보유하며 Envoy와 Spring은 공개 JWKS를 사용한다.
- Gateway·Spring·AI·Judge·DB 사이의 접근은 NetworkPolicy와 Security Group을 함께 적용한다.
- 외부 또는 Gateway가 AI·Judge·DB·Redis에 직접 접근하는 경로는 허용하지 않는다.

## Rate Limit과 장애 제어

| 기능 | 적용 원칙 |
| --- | --- |
| WAF Rate Control | IP·공격 패턴 기반 엣지 방어 |
| Local Rate Limit | Envoy Pod별 순간 Burst 방어 |
| Global Rate Limit | 전체 Envoy Fleet에서 JWT `sub`·Route별 공유 제한 |
| Rate Limit 저장소 | Refresh Token Redis와 분리된 Redis 사용 |
| Timeout | API 종류별 P99와 SLO를 기준으로 설정 |
| Retry | GET·HEAD 등 멱등 요청에만 최대 1회 후보 |
| POST Retry | Idempotency-Key가 보장된 요청만 허용 |
| Circuit Breaker | Backend 동시성·Pending 요청을 부하테스트로 산정 |
| Health | Kubernetes readiness를 기본으로 사용하고 Active Health Check는 선택 적용 |

Global Rate Limit 수치와 fail-open/fail-close 정책은 로그인, 일반 API, Battle, 제출 API별로 부하테스트와 장애 시나리오를 거쳐 확정한다. Redis 장애가 전체 API 장애로 확대되지 않도록 제한 정책과 복구 절차를 함께 검증한다.

# 15. Helm Chart

## 설계 결론

> COSMOS의 Kubernetes 리소스는 Helm Chart로 통일한다. Kustomize는 공식 Chart가 필수 필드를 values로 노출하지 않는 경우에만 예외적으로 사용한다.
>

## 관리 도구 경계

| 대상 | 관리 도구 | 이유 |
| --- | --- | --- |
| EKS·VPC·Node Group·IAM | Terraform/CDK | Kubernetes 외부 AWS 인프라 |
| EBS CSI Driver | EKS Managed Add-on | AWS 관리형 설치·업그레이드 사용 |
| Envoy Gateway Controller | 공식 Helm Chart | 공식 CRD·Controller·RBAC 사용 |
| Cluster Autoscaler | 공식 Helm Chart | Auto Discovery values 지원 |
| KEDA | 공식 Helm Chart | 공식 CRD·Operator 사용 |
| Karpenter | 공식 Helm Chart | 공식 CRD·Controller 사용 |
| Vault Secrets Operator | 공식 Helm Chart | 공식 Controller·CRD 사용 |
| COSMOS Application·Worker·Job | 자체 Helm Chart | Workload와 정책을 같은 배포 단위로 관리 |
| StatefulSet·PVC | 자체 Helm Chart | 데이터 워크로드별 수명주기 분리 |
| Gateway·Route·Envoy 정책 | 자체 Helm Chart | COSMOS 트래픽 정책 관리 |
| NetworkPolicy | 자체 Helm Chart | Workload label·port와 함께 변경 |
| Kustomize | 예외적 Post-renderer | 공식 Chart의 설정 누락 시에만 사용 |

Terraform이 관리할 AWS 리소스를 Helm Chart에서 생성하지 않는다. Secret 평문도 values 파일에 저장하지 않고 Vault Secrets Operator 또는 승인된 비밀 관리 경로를 사용한다.

## Chart 구조

```
helm/
├── library/
│   └── cosmos-common/
├── workloads/
│   ├── spring-auth/
│   ├── spring-core/
│   ├── spring-battle/
│   ├── ai-llm/
│   ├── judge-api/
│   ├── judge-worker/
│   ├── ai-problem-generator/
│   └── ai-problem-delivery/
├── stateful/
│   ├── mysql/
│   ├── backend-redis/
│   ├── ai-postgres/
│   ├── judge-postgres/
│   └── judge-redis/
├── platform/
│   ├── cosmos-foundation/
│   ├── cosmos-network-baseline/
│   ├── cosmos-karpenter-config/
│   └── cosmos-gateway-config/
└── addons-values/
    ├── envoy-gateway/
    ├── cluster-autoscaler/
    ├── keda/
    ├── karpenter/
    ├── vault-secrets-operator/
    └── monitoring/
```

## Library Chart와 배포 Chart

`cosmos-common`은 직접 설치하지 않는 Library Chart다. 다음 공통 템플릿만 제공한다.

- 표준 label·selector
- Pod·Container securityContext
- Probe
- resources
- image와 imagePullPolicy
- nodeSelector·affinity·tolerations
- topologySpreadConstraints
- 공통 annotation과 checksum

서비스별 Chart는 독립적으로 렌더링·검증·배포한다. Library Chart에 서비스별 포트, Probe 경로, HPA 수치, NetworkPolicy 목적지를 넣지 않는다. 공통화는 반복 문법을 줄이기 위한 것이며 서비스 간 설정을 강제로 동일하게 만들기 위한 것이 아니다.

## Workload Chart 포함 리소스

각 서비스 Chart는 해당 서비스와 함께 변경되어야 하는 리소스를 같은 단위로 관리한다.

| Chart 종류 | 포함 리소스 |
| --- | --- |
| Spring·AI·Judge API | Deployment, Service, ServiceAccount, ConfigMap, HPA, PDB, NetworkPolicy |
| Judge Worker | Deployment, ServiceAccount, KEDA ScaledObject, TriggerAuthentication, PDB, Queue NetworkPolicy |
| Karpenter Config | NodePool, EC2NodeClass |
| AI Batch | CronJob, ServiceAccount, ConfigMap, NetworkPolicy |
| Stateful | StatefulSet, Headless/ClusterIP Service, PVC template, ConfigMap, NetworkPolicy |
| Foundation | Namespace, ResourceQuota, LimitRange, StorageClass, 공통 RBAC, PriorityClass |
| Network Baseline | default-deny, CoreDNS 허용, 환경 격리 |
| Gateway Config | GatewayClass, EnvoyProxy, Gateway, HTTPRoute, SecurityPolicy, BackendTrafficPolicy |

서비스별 NetworkPolicy는 Workload label과 Service port를 같은 helper에서 사용한다. Namespace 전체에 적용하는 default-deny와 DNS 허용은 `cosmos-network-baseline` Chart에서 관리한다.

## 환경별 Values

각 Chart는 공통 기본값과 환경별 값을 분리한다.

```
spring-core/
├── Chart.yaml
├── values.yaml
├── values.schema.json
├── values-dev.yaml
├── values-stage.yaml
├── values-prod.yaml
└── templates/
```

- `values.yaml`: 안전한 공통 기본값과 구조
- `values-dev.yaml`: 개발용 replica·resource·endpoint
- `values-stage.yaml`: 운영 전 검증값
- `values-prod.yaml`: 운영 replica·resource·HPA·PDB
- `values.schema.json`: 필수값, 타입, 허용 범위 검증

환경 파일에는 비밀번호, JWT Private Key, OAuth Secret, API Key를 저장하지 않는다. 이미지에는 mutable tag 대신 최종적으로 digest를 전달하고, Git SHA와 제품 버전은 label·annotation으로 기록한다.

## Stateful Chart 수명주기

StatefulSet과 PVC는 일반 애플리케이션과 별도 Chart 및 Argo CD Application으로 관리한다.

- Chart 삭제가 PVC·PV 삭제로 이어지지 않도록 Retain 정책과 Argo CD 삭제 보호를 적용한다.
- StorageClass는 Foundation Chart가 관리한다.
- PVC 크기 변경은 확장 절차와 백업 확인 후 수행한다.
- StatefulSet의 immutable field 변경은 Chart upgrade만으로 해결하지 않고 데이터 이전·복구 Runbook을 따른다.
- DB Schema Migration은 애플리케이션 Deployment와 분리된 Job 또는 승인된 파이프라인 단계로 실행한다.

## 공식 Add-on Chart 원칙

- Chart 버전과 Application 버전을 명시적으로 고정한다.
- 공식 values로 가능한 설정은 values로 처리한다.
- CRD와 Controller의 수명주기가 다르면 Chart와 Argo CD Application을 분리한다.
- 공식 Chart를 복사하거나 Fork하기 전에 확장 필드와 `extraObjects` 지원 여부를 확인한다.
- Add-on 버전은 EKS Kubernetes 버전 호환성을 확인한 뒤 승격한다.

Envoy Gateway는 CRD Chart, Controller Chart, COSMOS Gateway Config Chart를 분리한다.

## Argo CD 적용 방식

Argo CD는 Helm을 `helm install`이 아니라 manifest renderer로 사용하고, 실제 동기화와 생명주기를 Argo CD가 담당한다. 따라서 `helm ls`를 운영 기준으로 사용하지 않는다.

| Sync 순서 | 대상 |
| --- | --- |
| 1 | Namespace·CRD·EKS Add-on 사전 조건 |
| 2 | Controller·Operator |
| 3 | Foundation·Storage·공통 RBAC |
| 4 | Stateful |
| 5 | Application·Worker·CronJob |
| 6 | Gateway Route·Traffic Policy |

각 서비스는 독립 Argo CD Application으로 관리하여 한 서비스의 변경이 전체 COSMOS 재배포로 확장되지 않게 한다.

## Kustomize 예외 도입 조건

다음 조건을 모두 만족할 때만 Helm 렌더링 결과에 Kustomize 후처리를 허용한다.

1. 외부 공식 Chart를 사용한다.
2. 필요한 Kubernetes 필드가 values 또는 공식 확장 지점으로 노출되지 않는다.
3. Chart Fork의 장기 업그레이드 비용이 더 크다.
4. 패치 범위가 작고 안정적인 label로 대상을 선택할 수 있다.
5. Chart 업그레이드마다 패치 적용 여부를 자동 검증한다.

현재 설계에는 필수 Kustomize 후처리 항목이 없다. 패치가 반복되거나 서비스 핵심 동작에 영향을 주면 Post-renderer를 유지하지 않고 자체 Chart 또는 공식 기능으로 전환한다.

# 16. ArgoCD

ArgoCD의 동작 흐름

> 이미지 push와 values 변경을 하나의 CI 작업으로 묶고 git에 반영하면, 빌드 성공시 바로 배포 시작으로 이어지기 때문에 배포 승인 지점이 없어진다.
>

🔑 애플리케이션 이미지 생성과 쿠버네티스 배포를 분리

- 애플리케이션 CI는 코드 테스트·이미지 빌드·취약점 검사·ECR Push까지 담당한다.
- Dev는 이미지 Push 성공 이벤트를 받은 Cloud 중앙 Job이 Dev values의 image tag·digest를 직접 Commit하고, Argo CD가 Auto Sync한다.
- Prod는 Cloud 중앙 Job이 Prod values 변경 PR을 생성하고, 운영자의 PR 승인·Merge를 배포 승인 지점으로 사용한다.
- Prod PR이 Merge되면 Argo CD가 Auto Sync하므로 별도의 Manual Sync는 사용하지 않는다.
- GitOps 저장소인 Cloud 레포지토리를 배포 상태의 단일 진실 공급원으로 사용한다.

⚠️ 애플리케이션이 여러개로 나눠져있기 때문에 Cloud 레포지토리를 GitOps로 사용한다

❓과연 레지스트리에 이미지 push 및 helm의 values.yaml를 수정해서 argocd와 sync를 맞추는 작업을 어떻게 해야될까?

> [!IMPORTANT]
> ✅
>
> **확정된 배포 원칙**
>
> - Dev: 애플리케이션 PR Merge → CI·이미지 검증 → ECR에 Git SHA tag와 immutable digest Push → GitOps Bot이 해당 서비스의 Dev values만 직접 Commit → Argo CD Auto Sync
> - Prod: Dev에서 검증된 **동일 digest**로 Prod values 변경 PR 생성 → GitOps CI → 운영자 승인·Merge → Prod Application은 OutOfSync로 대기 → 운영자 Manual Sync
> - Argo CD는 애플리케이션 저장소나 ECR의 최신 tag를 직접 탐색하지 않고 GitOps 저장소만 감시한다.
> - 애플리케이션 CI는 Argo CD API나 EKS에 직접 배포하지 않는다. Dev 경로 수정은 제한된 Bot 자격증명으로만 수행한다.
> - GitOps CI는 애플리케이션 테스트·이미지 취약점 검사를 반복하지 않고, 변경 경로·digest·Helm 렌더링·정책·diff만 검증한다.

### 구성요소 정리

| 구성 요소 | 역할 |
| --- | --- |
| 애플리케이션 저장소 | Spring·FastAPI·Judge 소스 코드 관리 |
| 각 애플리케이션 레포지토리 CI | 테스트, 이미지 빌드, 취약점 검사, ECR Push |
| Amazon ECR | Git SHA 태그가 적용된 컨테이너 이미지 저장 |
| GitOps 저장소 (Cloud 레포지토리) | 환경별 Helm values와 배포 이미지 버전 관리 |
| Argo CD | GitOps 저장소와 EKS 리소스 상태 비교·동기화 |
| EKS | 승인된 컨테이너 이미지 실행 |

### 파이프라인

```
┌─────────────────────────────┐
│ 애플리케이션 저장소          │
│ dev / prod                  │
└──────────────┬──────────────┘
               │ CI
               ▼
┌─────────────────────────────┐
│ Amazon ECR                  │
│ 서비스별 컨테이너 이미지     │
└──────────────┬──────────────┘
               │ image-published 이벤트
               ▼
┌─────────────────────────────┐
│ Cloud GitOps 저장소          │
│ Helm Chart·환경별 values     │
└──────────────┬──────────────┘
               │ Git 변경
               ▼
┌─────────────────────────────┐
│ Argo CD                     │
│ Git과 EKS 상태 동기화        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Amazon EKS                  │
│ Deployment RollingUpdate    │
└─────────────────────────────┘
```

## 전체 배포 흐름

```
Application Repository
  └─ PR Merge
      └─ Test / Lint / SAST / Dependency·Image Scan
          └─ ECR: <git-sha> tag + sha256 digest
              └─ GitOps Repository values 변경
                  ├─ Dev: Bot direct commit → Argo CD Auto Sync
                  └─ Prod: Promotion PR → 운영자 Merge → Manual Sync
```

## Dev 파이프라인

1. 개발자가 서비스 저장소에 PR을 생성하고 필수 CI를 통과시킨다.
2. PR이 Merge되면 서비스 CI가 테스트·정적 분석·의존성 및 이미지 취약점 검사를 수행한다.
3. 검증을 통과한 이미지만 ECR에 `git-sha` tag와 immutable digest로 Push한다.
4. CI의 GitOps Bot이 `environments/dev/<service>/values.yaml`에서 해당 서비스 digest만 변경한다.
5. Dev 경로는 사람 승인 없이 Bot이 GitOps main branch에 Commit한다. 개발자 직접 Push와 다른 서비스·Prod 경로 수정은 금지한다.
6. Argo CD Dev Application이 Git 변경을 감지해 Auto Sync한다.
7. Sync 완료 후 Health와 Smoke/API 테스트를 수행한다. 실패하면 자동 Prod 승격을 금지하고 GitOps Commit을 Revert한다.

| Dev 설정 | 값 |
| --- | --- |
| Sync | Auto Sync |
| Prune | 활성화 |
| Self Heal | 활성화 |
| Allow Empty | 비활성화 |
| 승인 | 애플리케이션 PR 승인 이후 별도 배포 승인 없음 |
| Rollback | 이전 digest로 Git Revert 후 Auto Sync |
| 금지 | CI의 Argo CD API·`kubectl` 직접 호출 |

## Prod 파이프라인

1. Dev 배포와 Smoke 테스트를 통과한 digest만 승격 대상으로 선택한다.
2. Promotion Bot이 Dev values의 동일 digest를 `environments/prod/<service>/values.yaml`에 반영하는 PR을 생성한다.
3. GitOps CI는 Helm lint·template, `values.schema.json`, server-side dry-run, 정책 검사와 Argo diff를 수행한다.
4. Dev와 Prod digest가 다르거나, 이미지 재빌드가 발생하거나, 허용되지 않은 경로가 변경되면 Merge를 차단한다.
5. 운영자가 PR을 승인·Merge한다. 이 시점에는 Prod Application이 OutOfSync가 될 뿐 배포는 시작하지 않는다.
6. 운영자가 승인된 배포 시간에 Manual Sync를 실행한다. 삭제가 포함된 Prune은 변경 내용을 확인한 후 실행한다.
7. Health·P95·오류율·Queue SLO·Smoke 테스트를 확인한 뒤 배포 완료를 선언한다.
8. 중단 기준을 충족하면 이전 digest로 Revert PR을 Merge하고 다시 Manual Sync한다.

| Prod 설정 | 값 |
| --- | --- |
| Sync | Manual Sync |
| Auto Sync | 비활성화 |
| 승인 1 | GitOps PR Review·Merge |
| 승인 2 | 운영자 Argo CD Manual Sync |
| Artifact | Dev에서 검증한 동일 digest |
| Rollback | Revert PR Merge 후 Manual Sync |
| 금지 | 환경별 이미지 재빌드·가변 tag·라이브 리소스 직접 수정 |

## 저장소와 책임 경계

| 구성요소 | Source of Truth | 변경 주체 | Argo CD 감시 |
| --- | --- | --- | --- |
| 서비스 저장소 | 코드·Dockerfile·CI | 개발자·서비스 CI | 아니오 |
| Amazon ECR | 검증된 컨테이너 이미지 | 서비스 CI | 이미지 Pull만 수행 |
| GitOps Dev 경로 | Dev 배포 희망 상태 | 제한된 GitOps Bot | 예 |
| GitOps Prod 경로 | Prod 배포 희망 상태 | Promotion Bot·운영자 | 예 |
| EKS 라이브 상태 | Git 선언의 실행 결과 | Argo CD | 비교 대상 |

GitOps 저장소는 하나의 main branch에서 환경별 디렉터리를 분리한다.

```
gitops/
├── charts/
│   └── <service>/
├── environments/
│   ├── dev/<service>/values.yaml
│   └── prod/<service>/values.yaml
└── argocd/
    ├── applicationsets/
    └── projects/
```

## Argo CD 리소스 구조

| 리소스 | 역할 | 핵심 정책 |
| --- | --- | --- |
| ApplicationSet | 환경×서비스별 Application 생성 | 서비스 추가 시 Application 복사·누락 방지 |
| AppProject-dev | Dev 권한·대상 격리 | Dev Namespace만 허용, Auto Sync |
| AppProject-prod | Prod 권한·대상 격리 | 운영자 그룹만 Sync 권한 |
| Service Application | 서비스별 Chart와 환경 values 적용 | 한 서비스의 실패가 다른 서비스 배포를 차단하지 않음 |
| Webhook | Git Commit 직후 Refresh 유도 | 실패해도 기본 Reconciliation으로 최종 수렴 |
| Sync Wave / Hook | 기반 리소스·Migration·Workload·검증 순서 제어 | 의존성이 있는 구간에만 사용 |

## 이미지 승격 규칙

- 실제 배포 식별자는 ECR digest이며 Git SHA tag는 추적용으로 사용한다.
- `latest` 또는 가변 tag만으로 배포하지 않는다.
- Prod는 Dev에서 검증한 digest를 그대로 사용하며 환경별로 이미지를 다시 Build하지 않는다.
- CI는 자기 서비스의 Dev values만 변경할 수 있다.
- Secret 값은 GitOps values에 저장하지 않고 승인된 외부 Secret 전달 경로를 사용한다.
- HPA·KEDA 대상 Deployment의 replica는 GitOps와 Autoscaler의 소유권 충돌이 없도록 분리한다.

## 실패와 복구 원칙

- GitOps 저장소를 유일한 희망 상태와 Rollback 기준으로 사용한다.
- 라이브 클러스터의 `kubectl edit` 또는 이미지 tag 덮어쓰기로 복구하지 않는다.
- Dev는 실패 Commit Revert 후 Auto Sync, Prod는 Revert PR Merge 후 Manual Sync한다.
- DB Migration은 하위 호환되는 expand/contract 방식을 우선하고, 파괴적 변경은 별도 승인을 받는다.
- SyncFailed·Degraded·장시간 OutOfSync는 Argo CD Notifications로 알림한다.
