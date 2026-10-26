# COSMOS LLMOps 설계안

## 1. 목표

알고리즘 문제 생성 모델을 지속적으로 고도화하려면 학습·평가·운영 결과를 다음 개선 작업에 연결하고, 검증된 모델만 서비스에 반영해야 한다. 현재 작업은 Colab 또는 외부 GPU 서버, Google Drive, Hugging Face, 로컬 평가 스크립트와 임시 서빙 환경에 나뉘어 있다. 이 과정에서 팀원이 설정과 결과를 직접 옮기고 기록하느라 시간이 들며, 실험 간 비교와 재현도 어려워진다. 따라서 이 설계는 도구를 추가하는 것 자체가 아니라, 반복 실험의 수작업을 줄이고 결과를 한 흐름으로 확인할 수 있는 LLMOps 파이프라인을 도입하는 것을 목표로 한다.

| 현재 문제 | 작업에 미치는 영향 | 해결을 위해 도입하는 구성 |
|---|---|---|
| 학습 조건과 손실값이 학습 콘솔 출력에 흩어지고, 산출물 위치도 사람이 따로 기록함 | 세션 종료 뒤 조건을 잃거나 실험 결과를 다시 찾고 재현하기 어려움 | 코랩이나 외부 GPU 서버(RunPod·Modal 등) 어디서 학습하든 MLflow에 실행 식별자, 설정, 환경, 손실값과 모델 계보를 실시간 기록하고, 비학습 오픈소스 모델 평가 시에도 동일하게 평가 실행 기록과 모델 버전을 보존 |
| 프롬프트를 바꿔도 결과와 프롬프트 버전의 연결이 명확하지 않음 | 어떤 프롬프트가 품질을 바꿨는지 비교하기 어렵고 운영 문제의 원인을 찾기 어려움 | Git에서 프롬프트 원본과 변경 이력을 관리하고, Langfuse(오픈소스 LLM 엔지니어링 및 관측성 플랫폼)를 도입하여 프롬프트 버전과 공통 실행 식별자를 연결하고 LangGraph 실행 트레이스를 실시간 관측 |
| 생성·채점·요약 결과가 로컬 JSONL과 수동 관리에 의존함 | 결과 파일을 찾고 정리·공유하는 반복 작업이 생기며 실행 간 비교가 번거로움 | AI 팀원이 구축한 기존 평가기(`evals/`)를 그대로 사용하면서 MLflow에 실행 지표를, Langfuse에 노드별 상세 트레이스를, S3에 JSONL·보고서를 자동 보관하고 공통 실행 식별자로 연결 |
| 학습 환경(코랩·GPU 서버), Hugging Face, 로컬 스크립트, ngrok 사이에서 사람이 단계마다 자료와 설정을 전달함 | 반복 작업 시간이 늘고 설정 누락·잘못된 버전 선택 가능성이 커짐 | **1) 학습을 하는 경우(`trained_model`)**와 **2) 비학습 오픈소스 모델을 사용하는 경우(`base_model`)** 두 가지 경로를 모두 GitHub Actions 입력창에서 선택해 실행할 수 있게 하고, 평가부터 운영 등록까지 단일 파이프라인으로 자동화 |
| 검증된 모델을 승인부터 운영 반영까지 이어 주는 파이프라인이 없음 | 후보 모델의 운영 반영 여부와 롤백 경로가 불명확함 | 학습 모델이든 비학습 모델이든 동일하게 AI 팀 평가기(`evals/`) 검증과 사람 승인 후 AWS SSM Parameter Store에 버전을 등록하고, 새벽 배치 시점에 꺼내어 Modal 서버리스 GPU 추론으로 배포·롤백 |

도입 후에는 AI 팀원이 같은 설정을 다시 입력하거나 파일을 수동 복사하지 않고, 비학습 오픈소스 모델(`Qwen/Qwen3.5-122B-A10B-FP8` 등)이나 파인튜닝 학습 모델(`Qwen3.8-27B` 등) 모두 동일한 평가·승인 흐름을 거쳐 결과를 한곳에서 확인할 수 있어야 한다. 본 설계서는 오픈소스 및 학습 모델을 도입하는 운영 환경(AWS ECS Fargate 기반 서비스 환경)을 기준으로 작성하며, 초기 배포 환경은 설계 범위에서 제외한다. 새벽 01:00 문제 재고 생성 배치(`Trigger.BATCH`)의 문제 출제 노드에는 승인된 모델을 Modal 서버리스 GPU 엔드포인트로 연동하고, 주간에 DB 재고가 기준 이하로 떨어졌을 때 실행하는 실시간 온디맨드 문제 생성(`Trigger.ON_DEMAND`)에는 Gemini API를 사용한다. 추론과 학습 모두 FastAPI 컴퓨팅과 분리한다.

### 사용성과 성공 기준

이 파이프라인은 기록을 남기기 위한 관리 도구에 그치지 않는다. AI 팀원이 반복 작업에 쓰는 시간과 수동 정리 작업을 줄이고, 익숙한 작업 환경과 평가 화면에서 적은 조작으로 평가를 시작하고 결과를 확인할 수 있어야 한다. 자동화가 팀원의 기존 작업보다 번거롭다면 도입 목표를 달성한 것으로 보지 않는다.

- 파이프라인 진입은 **① 비학습 모델을 사용하는 경우(`base_model`)**와 **② 학습을 하는 경우(`trained_model`)** 두 가지 경우의 수를 모두 지원한다. GitHub Actions 실행 화면(`workflow_dispatch`)의 드롭다운 선택창에서 유형과 모델 식별자만 지정하면 별도 콘솔 조작 없이 평가가 시작된다.
- 실행 식별자, 학습 조건(`cosmos_train_config.json`), 코드·프롬프트·데이터셋·모델 버전은 자동으로 생성·연결한다. 팀원이 값을 복사해 문서나 JSONL에 다시 입력하지 않게 한다.
- 평가 생성·채점·요약은 AI 팀원이 작성한 기존 평가기(`evals/`)를 한 번의 실행으로 이어서 수행하고, 중단된 작업은 이어서 실행할 수 있게 한다. 완료 화면에서 비교 결과, 실패 사례, Langfuse 트레이스, MLflow 실행, S3 산출물로 바로 이동할 수 있게 한다.
- 같은 설정의 반복 실행은 저장된 설정을 선택해 재실행하고, 모든 결과는 고정된 버전과 연결해 재현할 수 있게 한다.
- 도입 전 최근 실험의 작업자 직접 투입 시간과 수동 단계 수를 측정한다. 초기 목표는 반복 실험의 직접 투입 시간을 50% 이상 줄이고, 메타데이터·파일 연결의 수동 입력을 없애는 것이다. 첫 10회 실행 후 실제 변화와 사용 불편을 확인해 목표와 화면 흐름을 조정한다.
- 사용성 목표는 AI 팀원이 별도 인프라 지식 없이 평가까지 완료하고, 만족도를 간단한 설문으로 확인하는 것이다. 평가 실행의 90% 이상이 메타데이터 누락 없이 기록되는지도 운영 수용 기준으로 둔다.

---

## 2. 현재 확인된 구조와 전제

- **두 가지 모델 도입 경로(비학습 모델 vs 파인튜닝 학습 모델) 동시 지원**:
  1. **비학습 모델을 사용하는 경우 (`base_model`, 현재 V2 기본 적용)**: 별도 파인튜닝 없이 오픈소스 대형 모델인 **`Qwen/Qwen3.5-122B-A10B-FP8`**(MoE 구조, 전체 122B / 활성 10B, FP8 양자화본 약 120GB)을 그대로 평가하고 새벽 배치 추론에 사용한다. 비학습 모델이라 하더라도 무검증 상태로 운영에 넣지 않고, 반드시 평가기(`evals/`)를 거쳐 MLflow·Langfuse·S3에 성적표를 기록한 뒤 승인 시 AWS SSM Parameter Store에 파라미터 값으로 등록하여 새벽 배치 때 꺼내 쓰는 동일한 거버넌스를 적용한다.
  2. **학습을 하는 경우 (`trained_model`, V2 이후 지속 고도화)**: 코랩 A100(40GB)에서 Unsloth 기반 4bit QLoRA(`unsloth/Qwen3.8-27B-unsloth-bnb-4bit`)로 학습하거나, 16bit LoRA가 필요한 모델(`Qwen3.6-27B`, `gemma-4-26B` 등)은 80GB 이상 외부 GPU 서버(RunPod·Modal)에서 학습한다.
- **실제 학습 및 병합·양자화 노트북(`NB1`, `NB2`) 구조 확인 결과**:
  - **학습 노트북(`NB1`)**: Hugging Face `Trainer`에서 `SAVE_EVERY = 10`, `push_to_hub = True`, `hub_strategy = 'checkpoint'`로 설정되어 10 스텝마다 비공개 저장소(`{HF_USER}/cosmos-problemgen-{MODEL_KEY}-lora-{RUN_NAME}`)의 `last-checkpoint/`로 자동 백업하며, 학습 완료 시 최종 어댑터와 함께 하이퍼파라미터 요약 파일인 **`cosmos_train_config.json`**을 업로드한다. 현재 `report_to = 'none'`으로 설정되어 있으므로 이를 **`report_to = 'mlflow'`로 한 단어만 변경**하면 실시간 손실값이 MLflow로 자동 전송된다.
  - **샤드 단위 병합 및 양자화 노트북(`NB2`)**: Unsloth 멀티모달 래퍼(`ImageTextToText`, `language_model.layers.N`) 위에서 학습된 어댑터는 원본 모델의 비전(`visual`, `vision`) 및 `mtp` 레이어와 텐서 경로가 달라 단순 동적 마운트 대신, GPU 없이 CPU에서 원본 16bit safetensors 샤드를 하나씩 내려받아 $W' = W + (B \times A) \times \frac{\alpha}{r}$ 수식으로 직접 합치는 **`lora_merge.py`**를 통해 `...-merged`(약 55GB) 저장소를 생성한다. 이후 필요시 `llm-compressor`를 통해 보정 데이터 없는 `W4A16`(RTN, 약 17GB) 양자화 모델(`...-w4a16`)을 생성한다.
  - **서빙 및 토크나이저 필수 제약**: Qwen3.5 계열 모델은 `transformers >= 5.0` 버전이 필수이며, `<think>` 추론 토큰이 출력에 섞여 나오지 않도록 채팅 템플릿 적용 시 반드시 **`enable_thinking=False`** 옵션을 학습과 서빙 양쪽에 동일하게 부여해야 한다.
- **평가는 AI 팀원이 구축한 평가기(`evals/`)를 그대로 사용**: 별도의 평가 스크립트를 새로 만들지 않고, AI 팀원이 이미 구현해 둔 3단계 평가 하네스(`evals.generate` → `evals.score` → `evals.summarize`)를 그대로 실행한다. `requests_v1.jsonl`의 고정 72건으로 `generate_problem` 노드만 모델별 생성하고, 결과를 저장한 뒤 운영 그래프의 정적·의미 검증(`static_validate`, `semantic_validate`)을 재생한다. 결과 JSONL은 요청별 덧붙이기 방식이라 중단 후 재개할 수 있고, `evals.summarize`가 생성하는 비교표에는 모델별·요청별 통과율, 폐기 사유, 다양성 지표가 담긴다. [평가 하네스 PR #75](https://github.com/100-hours-a-week/KTB4-9th-AI/pull/75)
- **Langfuse 중심 관측성 도입 및 역할 분담**:
  - 기존에는 LangSmith를 임시로 사용했으나, 상용 요금제 제약과 팀원의 요구사항에 맞춰 오픈소스 기반 LLM 관측성 및 프롬프트 관리 플랫폼인 **Langfuse**를 도입한다.
  - LangGraph 노드별 상세 실행 트레이스(노드별 입출력, LLM 프롬프트/응답, 지연 시간, 토큰 사용량 및 비용)와 프롬프트 버전 관리를 Langfuse에서 일원화하여 모니터링한다.
  - 도구 간 책임 분담을 명확히 정의한다:
    - **MLflow**: 모델 수준의 실험 관리, 학습 손실값, `evals.summarize`의 최종 집계 평가 성적표(통과율, 폐기율, 다양성 점수), 모델 레지스트리 관리.
    - **Langfuse**: 실행 수준의 상세 트레이스(LangGraph 노드 및 LLM 호출 스텝별 관측), 토큰 사용량/비용 모니터링, 프롬프트 버전 관리.
    - **S3**: 모델 가중치(Safetensors), 평가 결과 원본 JSONL, 비교표 보고서 등 대용량 불변 아티팩트 보관.
    - **AWS SSM Parameter Store**: 운영에 승인된 최신 모델 버전 식별자의 단일 진실 공급원 및 무중단 롤백 제어.
- 현재 운영 브랜치 코드(`src/problem/nodes/generate_problem.py`)의 프롬프트 버전 상수는 `generate_problem/v8`이며, 평가 하네스 PR에서는 `v9`에서 `v10`으로 개정하여 입출력 예시 스키마 순서를 `input → description(필수) → output`으로 재배치하고 `problem_examples`를 제약조건 뒤로 이동한 뒤 Gemini 72건 재측정을 완료했다.
- 문제 생성 그래프 흐름은 모순 검사를 정답 코드 생성 앞단으로 당겨(`check_duplicate → check_contradiction → generate_ref_code → semantic_validate`), 지문 모순 발생 시 불필요한 코드 생성 API 호출을 조기 차단하도록 개선되었다.
- PR은 Judge0 실행에 메모리 제한이 전달되지 않고 `static_validate`도 실행 제한 값의 범위를 확인하지 않는 문제를 기록했다. 이를 보완하기 전에는 기존 그래프 통과율만으로 운영 승격을 승인하지 않고, 실행 제한 정상 여부를 별도 필수 품질 게이트로 둔다.
- 저장소의 운영 AI는 FastAPI와 LangGraph 기반이며, 현재 LLM 호출부(`src/client/llm.py`)는 `ChatGoogleGenerativeAI`를 통해 Gemini API만 단일 호출한다. 또한 그래프 상태(`GraphState`)에는 이미 생성 경로를 구분하는 `trigger` 필드(`Trigger.BATCH` vs `Trigger.ON_DEMAND`)와 노드별 모델 설정을 기록하는 `node_models` 필드가 구현되어 있다.
- **배치 스케줄링 구성 (EventBridge 제외, FastAPI 내장 APScheduler + DB 자문 락 활용)**: AWS ECS Fargate 운영 환경에서 별도의 EventBridge Scheduler와 일회성 배치 전용 ECS 태스크를 분리하지 않고, FastAPI 컨테이너 내부에 이미 탑재된 인프로세스 스케줄러인 **APScheduler**(`BATCH_ENABLED=true`, 새벽 01:00 생성 / 새벽 03:00 전송)를 그대로 사용한다. ECS Fargate의 다중 태스크(2~4개)가 동시에 떠 있더라도, AI 레포(`src/db/lock.py`)에 구현된 PostgreSQL 자문 락(`pg_try_advisory_lock`)을 통해 단 1개의 태스크만 배치를 실행하므로 중복 실행이 원천 차단된다.
- **GPU 추론 방식 (Modal 서버리스 GPU + 대용량 볼륨 캐싱)**: 인스턴스를 API로 직접 켜고 끄는 복잡한 수명주기 관리 코드가 필요한 가상머신 방식 대신, 요청 시에만 자동 기동되고 유휴 시 1분 내 전원이 자동 차단(0대로 축소)되는 **Modal 서버리스 엔드포인트**를 기본 평가·운영 추론 백엔드로 채택한다. 특히 확정된 `Qwen/Qwen3.5-122B-A10B-FP8`(약 120GB)이나 병합 모델(`...-merged`, 약 55GB)은 용량이 매우 크므로 **Modal Volume에 사전 캐싱**하고 고사양 GPU(`H200` 141GB 또는 `B200` 180GB, 소형 양자화 모델은 `L4`/`A100`)에 즉시 마운트하여 콜드 스타트를 최소화한다.
- **모니터링 및 알림 (PLG 스택 일원화)**: EventBridge, CloudWatch 지표 필터, Lambda 및 파이썬 코드 내 웹훅 발송 로직을 배제한다. ECS Fargate 태스크 정의에 포함된 **FireLens(`aws-for-fluent-bit` 사이드카)**가 FastAPI 컨테이너의 표준 출력 로그를 모니터링 서버의 **Loki**로 직접 푸시하고, **Grafana Alerting**이 LogQL로 배치 완료·경고·실패를 감지하여 디스코드 알림을 직접 발송한다.

따라서 LLMOps는 **모델 준비 계층(학습 트랙 / 비학습 트랙)**, **자동 평가·승격 계층**, **모델 추론 계층**, **기존 FastAPI 그래프 계층**으로 나눈다. 검증과 승인을 거친 모델(학습 모델 및 비학습 오픈소스 모델 모두 포함)은 AWS SSM Parameter Store에 등록되어 새벽 문제 재고 생성 배치(`Trigger.BATCH`)의 문제 출제 노드에 적용되며, 후속 검증·정답 코드 생성 노드와 주간 실시간 온디맨드 생성(`Trigger.ON_DEMAND`)은 Gemini API를 사용한다.

---

## 3. 제안 아키텍처

### 3.0 전체 엔드투엔드 파이프라인 핵심 흐름 (학습 / 비학습 투트랙 지원)

COSMOS LLMOps 파이프라인은 **1) 파인튜닝 학습을 하는 경우(`trained_model`)**와 **2) 비학습 오픈소스 모델을 사용하는 경우(`base_model`, 예: `Qwen/Qwen3.5-122B-A10B-FP8`)** 두 가지 진입 경로를 모두 지원하며, 평가 단계부터는 단일 파이프라인으로 합류하여 검증된 모델만 AWS SSM 파라미터에 저장하고 새벽 배치에서 꺼내 쓰도록 동작한다.

```mermaid
flowchart TD
    subgraph Flow1 ["1. 모델 준비 진입점 - 학습 / 비학습 2가지 경우의 수"]
        direction TB
        subgraph TrackA ["경우 1: 학습을 하는 경우 · trained_model"]
            F1_Train["코랩 A100 또는 외부 GPU 학습 · NB1<br/>(Unsloth LoRA · 10 step마다 HF 체크포인트 백업)"]
            F1_Merge["샤드 단위 무-GPU 병합 및 양자화 · NB2<br/>(lora_merge.py → -merged / -w4a16 업로드)"]
            F1_Train -->|report_to='mlflow' 실시간 손실값 기록| F1_MLflow["MLflow 대시보드<br/>(공인 HTTPS 도메인 연결)"]
            F1_Train -->|최종 어댑터 + cosmos_train_config.json| F1_Merge
        end

        subgraph TrackB ["경우 2: 비학습 모델을 사용하는 경우 (base_model · V2 기본)"]
            F1_Base["오픈소스 베이스 모델 또는 프롬프트 개정<br/>(예: Qwen/Qwen3.5-122B-A10B-FP8 · v10)"]
        end

        F1_Dispatch["GitHub Actions 실행 · workflow_dispatch<br/>드롭다운 선택: base_model 또는 trained_model<br/>모델 ID 입력: Qwen/Qwen3.5-122B-A10B-FP8 등"]

        F1_Merge --> F1_Dispatch
        F1_Base --> F1_Dispatch
    end

    subgraph Flow4 ["4. 주간 온디맨드 실시간 서비스 - FastAPI"]
        direction TB
        F4_Shortage["사용자 문제 풀이 중 DB 재고 부족 발생"]
        F4_FastAPI["FastAPI 웹 서비스 · ECS Fargate<br/>Trigger.ON_DEMAND"]
        F4_Gemini["상용 Gemini API"]

        F4_Shortage --> F4_FastAPI
        F4_FastAPI -->|GPU 켜지 않고 즉시 호출| F4_Gemini
    end

    subgraph Flow2 ["2. 공통 자동 평가 파이프라인 - 인프라 CI 및 AI 팀 평가기"]
        direction TB
        F2_Modal["Modal 서버리스 GPU 기동 · H200/B200/A100<br/>(Modal Volume 캐싱 모델 마운트 · enable_thinking=False)"]
        F2_Eval["AI 팀 평가기 실행 (72건 요청셋)<br/>evals.generate → score → summarize"]
        F2_AutoOff["평가 완료 후 유휴 시 GPU 자동 종료<br/>(0대로 자동 축소 · 유휴 비용 0원)"]
        F2_Save["결과 JSONL · 비교표 S3 보관 및<br/>MLflow 평가 지표 · Langfuse 트레이스 기록"]
        F2_PR["GitHub PR 코멘트에 비교표 게시"]
        F2_Discord["디스코드 채널로 평가 요약 알림 발송"]

        F2_Modal --> F2_Eval
        F2_Eval --> F2_AutoOff
        F2_Eval --> F2_Save
        F2_Save --> F2_PR
        F2_Save --> F2_Discord
    end

    subgraph Flow3 ["3. 승인 및 새벽 배치 운영 - AWS SSM 저장 및 정기 배치"]
        direction TB
        F3_Approve["담당자 디스코드 알림 및 비교표 확인 후 수동 승인"]
        F3_SSM["Modal 볼륨에 승인 모델 캐싱 확인 및<br/>AWS SSM Parameter Store에 활성 model_version 등록"]

        F3_CronGen["FastAPI 내부 APScheduler<br/>(매일 새벽 01:00 KST)"]
        F3_DBLock["PostgreSQL 자문 락 확인<br/>(LockKey.BATCH_GENERATE 다중 태스크 중복 방지)"]
        F3_BatchGen["배치 생성 그래프 실행 · Trigger.BATCH<br/>SSM에서 model_version 값을 꺼내어 Modal 호출"]
        F3_ModalProd["Modal 서버리스 GPU<br/>(요청 시 자동 기동 · 유휴 시 1분 내 자동 전원 차단)"]
        F3_DB["AI DB 버퍼 적재"]
        F3_LogsGen["FastAPI 표준 출력 로그 배출<br/>(생성 완료 / 경고 / 실패 로그)"]

        F3_CronSend["FastAPI 내부 APScheduler<br/>(매일 새벽 03:00 KST)"]
        F3_DBLockSend["PostgreSQL 자문 락 확인<br/>(LockKey.BATCH_SEND 다중 태스크 중복 방지)"]
        F3_BatchSend["python -m src.batch send 실행<br/>(GPU 없이 Spring 전송)"]
        F3_LogsSend["FastAPI 표준 출력 로그 배출<br/>(전송 완료 / 거부 / 실패 로그)"]

        F3_PLG["PLG 모니터링 스택<br/>(ECS FireLens → Loki → Grafana Alerting)"]
        F3_Discord["디스코드 웹훅 알림 발송<br/>(Grafana Alerting 직접 전송)"]

        F3_Approve --> F3_SSM
        F3_CronGen --> F3_DBLock
        F3_DBLock -->|락 획득 성공 태스크 1개만| F3_BatchGen
        F3_BatchGen <-->|추론 요청 및 응답| F3_ModalProd
        F3_BatchGen --> F3_DB
        F3_BatchGen --> F3_LogsGen
        F3_LogsGen --> F3_PLG

        F3_CronSend --> F3_DBLockSend
        F3_DBLockSend -->|락 획득 성공 태스크 1개만| F3_BatchSend
        F3_BatchSend --> F3_LogsSend
        F3_LogsSend --> F3_PLG

        F3_PLG --> F3_Discord
    end

    F1_Dispatch --> F2_Modal
    F2_Save -->|평가 통과율·폐기 사유 기록| F1_MLflow
    F2_Discord --> F3_Approve
```

#### 핵심 흐름 상세 설명

1. **1단계: 모델 준비 진입점 - 학습 / 비학습 두 가지 경우의 수**
   - **경우 1: 학습을 하는 경우 (`trained_model`, V2 이후 파인튜닝 확장)**
     - AI 팀원이 코랩 A100(`Qwen3.8-27B` 4bit QLoRA) 또는 외부 80GB+ GPU 서버에서 학습 노트북(`NB1`)을 실행한다. `TrainingArguments`의 `report_to="mlflow"` 설정을 통해 학습 루프가 돌 때마다 손실값과 하이퍼파라미터가 공인 HTTPS 도메인의 MLflow 서버로 실시간 전송된다.
     - 학습 도중에는 10 스텝마다 Hugging Face 비공개 저장소의 `last-checkpoint/`로 자동 백업되며, 학습 완료 시 최종 어댑터와 `cosmos_train_config.json`이 업로드된다. 이후 샤드 단위 병합 스크립트(`lora_merge.py`, GPU 불필요) 및 선택적 `W4A16` 양자화를 통해 서빙용 모델 저장소(`...-merged` 또는 `...-w4a16`)가 준비된다. (단순 Push 웹훅을 걸면 10 스텝 체크포인트마다 CI가 실행되므로, 완료 후 `workflow_dispatch` 또는 `cosmos_train_config.json` 기준으로만 평가를 시작한다.)
   - **경우 2: 비학습 모델을 사용하는 경우 (`base_model`, 현재 V2 기본)**
     - 별도 학습 없이 **`Qwen/Qwen3.5-122B-A10B-FP8`** 같은 오픈소스 베이스 모델을 도입하거나 프롬프트 버전(`v8 → v10`)만 변경하여 검증하는 경로다.
     - 학습 과정이 없으므로 GitHub 저장소의 Actions 탭에서 `[Run workflow]` 버튼을 눌러 드롭다운에서 **`base_model`을 선택하고 모델 ID(`Qwen/Qwen3.5-122B-A10B-FP8`)를 입력**하여 즉시 2단계 자동 평가를 시작한다.

2. **2단계: 공통 자동 평가 파이프라인 - 인프라 CI 및 AI 팀 평가기(`evals/`)**
   - **서버리스 vLLM 기동 및 대용량 볼륨 캐싱**: GitHub Actions가 선택한 모델 ID로 Modal 서버리스 GPU 엔드포인트를 호출한다. `Qwen/Qwen3.5-122B-A10B-FP8`(약 120GB)이나 병합 모델(`...-merged`, 약 55GB)을 매번 다운로드하지 않도록 **Modal Volume에 사전 캐싱된 가중치**를 즉시 마운트하고, `transformers >= 5.0` 및 `enable_thinking=False` 옵션이 적용된 vLLM으로 추론을 수행한다.
   - **AI 팀 평가기 그대로 실행**: AI 팀원이 구축한 평가기(`python -m evals.generate` → `python -m evals.score` → `python -m evals.summarize`)를 그대로 실행하여 72건의 고정 요청셋(`requests_v1.jsonl`)에 대한 문제 생성, 운영 그래프 검증 재생(`static_validate`, `semantic_validate`), 모델별 비교표 산출을 수행한다.
   - **학습/비학습 공통 MLflow·Langfuse·S3 기록**:
     - `trained_model`인 경우 학습 시 생성된 MLflow Run(또는 연결된 평가 Run)에 평가 통과율과 폐기 사유 지표를 기록하고, **`base_model`인 경우에도 MLflow에 평가 전용 Run을 자동 생성하여 모델 ID, 프롬프트 버전, 통과율, 폐기율을 동일하게 기록**한다.
     - 세부 그래프 실행 트레이스는 Langfuse에 자동 기록되고, 결과 JSONL과 `evals.summarize` 비교표는 S3에 영구 보관되며, GitHub PR 코멘트와 디스코드 채널로 비교표 요약 알림이 실시간 발송된다.
   - **즉각적인 비용 차단**: 평가기 실행이 끝나면 Modal 컨테이너는 유휴 대기 시간(1분) 후 0대로 자동 축소되어 GPU 유휴 비용을 원천 차단한다.

3. **3단계: 승인 및 새벽 배치 운영 - AWS SSM 파라미터 저장 및 정기 배치**
   - **휴먼 인 더 루프 수동 승인 및 AWS SSM 파라미터 등록**: 디스코드 알림과 비교표를 검토한 담당자가 승인하면, GitHub Actions가 **학습 모델이든 비학습 모델(`Qwen/Qwen3.5-122B-A10B-FP8`)이든 동일하게 AWS SSM Parameter Store(`/cosmos/prod/model_version`)에 승인된 모델 식별자를 파라미터 값으로 저장**한다(학습 모델은 S3 불변 경로 백업 및 Modal Volume 동기화 포함).
   - **01:00 KST 문제 생성 배치**: 매일 새벽 01:00에 ECS Fargate에서 구동 중인 FastAPI 컨테이너 내부의 APScheduler가 생성 배치를 시작한다. PostgreSQL 자문 락(`pg_try_advisory_lock(LockKey.BATCH_GENERATE)`)을 호출하여 다중 Fargate 태스크(2~4개) 중 단 1개의 태스크만 진입한다. 락을 획득한 태스크는 `boto3`로 **AWS SSM Parameter Store에 저장된 승인 모델 파라미터 값을 꺼내어** Modal 서버리스 GPU 엔드포인트로 추론 요청을 보낸다. Modal은 첫 요청에 자동 기동되고 배치 완료 1분 뒤 전원을 스스로 차단하므로, FastAPI 코드에 GPU 시작·종료 제어 로직이나 모델 재배포가 전혀 필요 없다.
   - **03:00 KST 메인 서버 전송 배치**: 매일 새벽 03:00에 FastAPI 내부 APScheduler가 `LockKey.BATCH_SEND` 자문 락을 획득한 단일 태스크에서 GPU 없이 `src/batch/send.py`를 실행하여 버퍼의 문제들을 Spring 백엔드 API로 전송한다.
   - **PLG 기반 디스코드 알림 일원화**: 배치가 완료되거나 실패할 때 FastAPI 컨테이너가 배출하는 표준 출력 로그를 ECS 태스크 내 **FireLens(`aws-for-fluent-bit` 사이드카)**가 수집해 모니터링 EC2의 **Loki**로 푸시하고, **Grafana Alerting**이 이를 감지하여 디스코드 채널로 상태 메시지를 직접 발송한다.

4. **4단계: 주간 온디맨드 실시간 서비스 - FastAPI 웹 서비스**
   - **주간 실시간 트래픽 대응**: 낮 시간대 사용자가 문제를 풀다가 DB 재고가 순간적으로 부족해지는 상황이 발생하면, ECS Fargate에서 상시 무중단으로 떠 있는 FastAPI 웹 서버가 즉시 요청(`Trigger.ON_DEMAND`)을 수신하고 상용 **Gemini API**를 호출하여 수초 내에 문제를 생성한다.

---

### 모델 자산 및 저장소 흐름

이 흐름은 AI 팀이 새 모델 후보(학습 모델 또는 비학습 오픈소스 모델)를 검증하고 운영에 올려도 되는지 판단하는 과정이다. 서비스에서 요청을 처리하는 흐름은 다음 3.1절에서 따로 설명한다.

```mermaid
flowchart TD
    subgraph Prep ["1. 모델 후보 준비 (학습 / 비학습 투트랙)"]
        SRC[공개 데이터] --> PREP[전처리·Gemini 한국어 번역·검사]
        PREP --> DATA[Hugging Face / Drive: 한국어 학습 데이터]
        CODE[GitHub: 코드·설정·프롬프트] --> TRAIN[코랩 A100 / 외부 GPU: Unsloth LoRA 학습 NB1]
        DATA --> TRAIN
        TRAIN -->|report_to='mlflow' 실시간 기록| ML[MLflow: 학습·평가 기록]
        TRAIN -->|최종 어댑터 + cosmos_train_config.json| MERGE[샤드 단위 무-GPU 병합 및 양자화 NB2: lora_merge.py]
        MERGE -->|병합/양자화 모델 업로드| HF[Hugging Face 비공개 저장소: -merged / -w4a16]

        BASE[비학습 오픈소스 모델 후보<br/>예: Qwen/Qwen3.5-122B-A10B-FP8]
    end

    HF -->|trained_model 선택 실행| ACTIONS[GitHub Actions: workflow_dispatch]
    BASE -->|base_model 선택 실행| ACTIONS

    ACTIONS -->|학습 모델일 때 불변 백업| S3[S3: 버전 고정 저장]
    ACTIONS -->|평가 엔드포인트 호출| EVALMODEL[Modal 서버리스 GPU 엔드포인트]
    VOL[(Modal Volume: 122B-FP8 및 병합 모델 사전 캐싱)] -.->|즉시 마운트| EVALMODEL
    EVALMODEL --> EVAL[AI 팀 평가기: evals.generate · score · summarize]
    ACTIONS --> EVAL
    EVAL -->|학습/비학습 공통 평가 지표 기록| ML
    EVAL -->|LangGraph 실행 추적 및 프롬프트 관측| LF[Langfuse: 상세 트레이스·프롬프트 버전 관리·토큰 관측]
    EVAL -->|결과 JSONL·비교표| S3
    EVAL -->|평가 완료 알림| DISCORD[디스코드: 평가 결과 알림]
    EVAL --> REVIEW{사람 승인?}
    REVIEW -->|반려| FIX[프롬프트/모델 수정 후 재실험]
    REVIEW -->|승인| PROMOTE[GitHub Actions: 운영 대기 버전 등록]
    PROMOTE -->|승인 model_version 파라미터 저장<br/>(학습 모델 / 비학습 모델 공통)| RELEASE[AWS SSM Parameter Store:<br/>/cosmos/prod/model_version]

    FASTAPI_SCHED[ECS FastAPI 내장 APScheduler: 01:00 생성 / 03:00 전송]
    FASTAPI_SCHED -->|01:00 KST 자문 락 획득 후 문제 생성| GEN[AI 생성 배치: 그래프 실행·DB 버퍼 저장]
    RELEASE -->|배치 시작 시 파라미터 값 조회| GEN
    GEN <-->|서버리스 추론 요청 (자동 기동 및 자동 전원 차단)| MODAL[Modal 서버리스 GPU: 승인 모델 서빙]
    VOL -.->|동일 캐싱 볼륨 마운트| MODAL
    GEN -->|표준 출력 로그 배출| LOKI[Loki: ECS FireLens 로그 수집]
    LOKI -->|LogQL 완료/경고/실패 실시간 감지| GRAFANA[Grafana Alerting]
    GRAFANA -->|디스코드 웹훅 직접 발송| DISCORD_BATCH[디스코드: 배치 완료/에러 알림]
    FASTAPI_SCHED -->|03:00 KST 자문 락 획득 후 전송 실행| SENDTASK[FastAPI 전송 태스크: send 로직]
    SENDTASK -->|미전송 버퍼 전송| SPRING[Spring API]
    SENDTASK -->|전송 로그 배출| LOKI
```

### 구성 요소

| 구성 | 책임 | 권장 저장 위치 |
|---|---|---|
| 학습·병합·평가 코드 | 전처리, 학습 노트북(`NB1`), 무-GPU 샤드 병합(`NB2` `lora_merge.py`), AI 팀 평가기(`evals/`) | `KTB4-9th-AI` 저장소 또는 별도 `COSMOS-LLMOps` 저장소 |
| 프롬프트 | 템플릿 원본과 검토 이력 (`generate_problem/v10` 등) | Git 저장소를 원본으로 관리. 실행에는 `LLMConfig.prompt_version`과 Git 커밋 기록 |
| 데이터셋 | 공개 원본, 전처리 결과, 한국어 번역 학습 데이터(`train.jsonl`, `val.jsonl`), 고정 평가셋(`requests_v1.jsonl`) | 학습·검증 JSONL과 고정 평가셋(72건)을 분리 관리하며 S3 및 Hugging Face 비공개 저장소에 기준 사본 보관 |
| 학습 및 평가 메타데이터 | 학습 하이퍼파라미터(`cosmos_train_config.json`), 손실값, 비학습/학습 모델의 평가 통과율 및 폐기 사유 지표 | MLflow Tracking. 학습 시 `report_to="mlflow"`로 실시간 전송하며, 비학습 모델 평가 시에도 GitHub Actions가 평가 요약 지표를 MLflow에 기록 |
| 모델 산출물 | 비학습 오픈소스 모델(`Qwen/Qwen3.5-122B-A10B-FP8`), 학습 어댑터(`-lora-`), 샤드 병합본(`-merged`), 양자화본(`-w4a16`) | Hugging Face 저장소를 전달 경로로 사용하고, 서빙 대상 모델 가중치는 Modal Volume에 사전 캐싱(학습 모델은 S3에도 불변 백업) |
| 프롬프트 버전 연결 | 프롬프트 버전, 변경 이력, 실행별 사용 버전 | 원본과 변경 이력은 Git에 두고, 승인된 버전을 Langfuse 프롬프트 관리에 등록하며 실행 시 공통 `run_id`, `prompt_version`, Git 커밋을 Langfuse 메타데이터·태그와 MLflow 파라미터에 함께 기록 |
| 평가·운영 추적 | 고정 평가셋(72건), 요청별 점수, 비교표, 실제 그래프 실행 이력 | AI 팀이 만든 기존 평가기(`evals/`)가 점수·비교표를 계산하고 MLflow가 요약 지표를 보관. Langfuse는 LangGraph 노드별 상세 실행 트레이스와 토큰/비용을 관측 |
| Langfuse 관측 및 추적 | 그래프 실행 계층, 노드별 입력·출력, 모델·프롬프트 버전 태그, 실행 시간, 토큰 사용량/비용, 오류·재시도 | Langfuse. LangGraph CallbackHandler와 연동하여 세부 실행 트레이스를 수집하고 프롬프트 버전을 통합 관리 |
| 평가 산출물 보관 | 평가기 결과 JSONL, `evals.summarize` 기준선 비교표 | S3에 실행별 불변 저장. MLflow에는 요약 지표와 결과 경로를, Langfuse에는 공통 실행 식별자를 기록 |
| 배치 관제 및 알림 | 배치 성공 여부, 소요 시간, 부분 미달 경고, 실패 로그 감지 및 디스코드 알림 | PLG 스택(ECS FireLens + Loki + Grafana Alerting). 파이썬 코드 수정 및 EventBridge 추가 없이 알림 처리 |
| 운영 모델 지정 | 다음 배치에서 사용할 승인 모델 식별자 (학습 모델 및 비학습 모델 공통) | AWS SSM Parameter Store(`/cosmos/prod/model_version`)에 승인된 모델 식별자를 저장하고, 01:00 배치 시작 시 `boto3`로 조회하여 호출. 컨테이너 재배포 없이 즉시 전환·롤백 가능 |

**GitHub Actions 수동 실행 입력창(`workflow_dispatch`)을 통한 학습 / 비학습 투트랙 제어**:
- AI 팀원이나 인프라 담당자가 GitHub 웹 UI의 Actions 탭에서 `[Run workflow]` 버튼을 누르면 드롭다운 메뉴(`type: choice`)로 두 가지 경우를 직접 선택할 수 있게 구성한다.
```yaml
on:
  workflow_dispatch:
    inputs:
      track_type:
        description: "평가 유형 선택 (비학습 베이스 모델 vs 학습된 모델)"
        required: true
        type: choice
        options:
          - base_model      # 경우 2: 비학습 모델을 사용하는 경우 (이번 V2 기본)
          - trained_model   # 경우 1: 학습을 하는 경우 (V2 이후 파인튜닝 확장)
      model_id:
        description: "평가 및 배포할 모델 ID (예: Qwen/Qwen3.5-122B-A10B-FP8 또는 팀레포/cosmos-problemgen-...-merged)"
        required: true
        default: "Qwen/Qwen3.5-122B-A10B-FP8"
      prompt_version:
        description: "프롬프트 버전 태그 (예: generate_problem/v10)"
        required: false
        default: "generate_problem/v10"
```
- **`base_model` 선택 시**: 어댑터 병합이나 S3 가중치 복사 단계를 건너뛰고, Modal Volume에 캐싱된 해당 오픈소스 모델(`Qwen/Qwen3.5-122B-A10B-FP8`)로 즉시 `evals/` 평가기를 실행한 뒤 MLflow에 평가 Run을 생성하고, 승인 시 SSM Parameter Store에 해당 `model_id`를 그대로 저장한다.
- **`trained_model` 선택 시**: Hugging Face 비공개 저장소에 올라온 학습 모델(`cosmos_train_config.json` 및 병합/양자화 가중치)을 S3 불변 경로와 Modal Volume에 동기화한 뒤 `evals/` 평가기를 실행하고, 학습 시 기록된 MLflow 메타데이터와 평가 결과를 연결한 후 승인 시 SSM Parameter Store에 저장한다.

**MLflow Tracking 서버 인프라 및 외부 GPU 서버·코랩 연동 보안 (기존 인프라 자원 활용으로 신규 프로비저닝 최소화)**:
- MLflow Tracking 서버는 별도의 신규 ALB나 신규 RDS 인스턴스를 추가 프로비저닝하여 불필요한 인프라 비용이 늘어나지 않도록, 이미 상시 운영 중인 모니터링 EC2와 공인 ALB의 호스트 라우팅을 공유한다.
- 기존 공인 ALB의 호스트 기반 라우팅과 ACM 무료 SSL 인증서(또는 모니터링 서버 리버스 프록시)를 활용하여 서브도메인(`https://mlflow.도메인`)으로 라우팅하고, 실행 메타데이터는 서비스 운영 RDS에 영향을 주지 않도록 **모니터링 EC2의 도커 컴포즈에 경량 PostgreSQL(`postgres:15-alpine`) 컨테이너를 분리 배포**하여 호스트 EBS 볼륨에 영속화하며, 아티팩트는 S3 버킷(`cosmos-mlops-artifacts`)을 재사용한다. (단, 모니터링 EC2는 상시 구동 인스턴스이므로 기본 인스턴스/EBS 고정비가 존재하며, 컨테이너 추가에 따른 메모리 점유 및 디스크 사용량 모니터링이 필요하다.)
- 외부 GPU 서버나 코랩, GitHub Actions에서 접속할 때는 MLflow HTTP 기본 인증을 필수로 거치게 하며, 학습 환경에는 AWS 계정 자격 증명을 절대 두지 않고 오직 환경 변수(`MLFLOW_TRACKING_URI`, `MLFLOW_TRACKING_USERNAME`, `MLFLOW_TRACKING_PASSWORD`) 3가지만을 통해 안전하게 메타데이터를 전송하도록 격리한다.

**서버리스 vLLM 기동 및 Modal Volume 대용량 가중치 사전 캐싱 설계**:
- 현재 V2 확정 모델인 `Qwen/Qwen3.5-122B-A10B-FP8`(약 120GB)이나 27B 학습 병합본(`...-merged`, 약 55GB / `...-w4a16`, 약 17GB)을 컨테이너 기동 때마다 Hugging Face에서 다운로드하면 콜드 스타트가 10분~20분 이상 지연된다.
- 따라서 **Modal Volume**에 대상 모델 가중치를 사전에 1회 다운로드(캐싱)해 두고, 평가 및 새벽 배치 시 기동되는 Modal GPU 컨테이너(`H200` 141GB / `B200` 180GB 또는 양자화 모델용 `A100`/`L4`)에 해당 볼륨을 즉시 마운트하여 **콜드 스타트를 1분 안팎으로 단축**한다.
- 컨테이너 이미지는 Qwen3.5 계열 아키텍처를 지원하는 최신 `vllm` 및 `transformers >= 5.0`으로 구성하며, 채팅 템플릿 호출 시 `enable_thinking=False`를 기본 적용하여 `<think>` 토큰 노출을 원천 차단한다.
- Modal 서버리스 환경은 요청이 끝나면 설정된 유휴 시간(`scaledown_window=60`) 후 컨테이너를 자동으로 0대로 축소하여 종료하므로, 좀비 GPU 과금이 물리적으로 발생하지 않는다.

---

## 3.1 ECS Fargate 운영 배포 아키텍처와의 연결 및 PLG 알림 설계

현재 AI 코드의 새벽 배치는 FastAPI 프로세스 내부 APScheduler(`src/batch/scheduler.py`)가 `Asia/Seoul` 시간대로 01:00 생성(`run_generate`)과 03:00 전송(`run_send`)을 예약한다. `BATCH_ENABLED=true` 환경 변수가 설정되면 두 작업이 함께 등록된다. 본 설계에서는 운영 환경인 **AWS ECS Fargate**에서 별도의 EventBridge Scheduler와 배치 전용 일회성 태스크를 분리하지 않고, **FastAPI 컨테이너 내부의 APScheduler(`BATCH_ENABLED=true`)와 PostgreSQL 자문 락을 그대로 유지**하여 아키텍처를 단순화한다.

현재 생성 배치(`src/batch/generate.py`)는 `daily`(데일리 5개 보충) → `battle`(배틀 1개 생성) → `normal`(Spring 조합별 미풀이 재고 조회 후 목표치 3개 대비 부족분 생성)의 3단계를 순차 실행한다. 만들어진 문제는 그래프 검증 통과 후 AI DB에 미전송 상태(`is_sent=False`)로 저장된다. 03:00 전송 배치(`src/batch/send.py`)는 이 버퍼에서 데일리·배틀·일반 문제를 읽어 Spring API에 청크 단위로 보내고 성공 건을 전송 완료로 표시한다. 두 진입점은 AI 레포(`src/db/lock.py`)에 구현된 PostgreSQL 자문 락(`LockKey.BATCH_GENERATE = 1001`, `LockKey.BATCH_SEND = 1002`)으로 보호되므로, ECS Fargate에서 다중 태스크(2~4개)가 실행 중이더라도 락을 먼저 획득한 단 1개의 태스크만 배치를 수행하고 나머지 태스크는 즉시 종료하여 중복 실행을 완벽히 막는다.

문제 생성 그래프(`src/problem/graph.py`) 내부에는 문제 출제(`generate_problem`), 모순 검사(`check_contradiction` / `semantic_validate`), 정답 코드 생성(`generate_ref_code`), 테스트케이스 및 해설 생성(`generate_testcase`, `generate_solution_code`, `generate_nl_keyword`) 등 여러 LLM 호출 노드가 존재한다. 이 중 오픈소스/학습 모델을 적용하고 평가기(`evals.generate`)로 품질을 검증하는 대상은 **`generate_problem`(일반 문제) 및 `generate_battle_problem`(배틀 문제) 출제 노드**다. 

`GraphState.trigger == Trigger.BATCH`일 때 출제 노드는 AWS SSM Parameter Store(`/cosmos/prod/model_version`)에 저장된 승인 모델(학습 모델 또는 비학습 `Qwen/Qwen3.5-122B-A10B-FP8` 등)을 Modal 서버리스 엔드포인트로 호출하고, 정확한 코드 작성과 검증이 필요한 후속 노드 및 `Trigger.ON_DEMAND`(주간 실시간 생성) 경로는 상용 Gemini API를 호출한다. 이때 `build_chat_model()`을 무리하게 확장하는 대신, 저장소에 이미 구현되어 있는 **`use_local_model()` 컨텍스트 블록**으로 배치 생성 노드를 감싸는 방식을 채택한다. 이 방식은 기존 `call_local_structured`와 `node_models`(`called_config`) 기록 구조를 그대로 활용하므로 불필요한 신규 라이브러리(`langchain-openai` 등) 추가 없이 일관성을 유지할 수 있다.

또한 팀 내 역할 분담 및 브랜치 병합 충돌을 방지하기 위해 다음과 같이 책임을 명확히 구분한다.
- **AI 애플리케이션 개발자 (#98 이슈)**: `src/` 애플리케이션 내부 로직을 전담하며, 배치 출제 노드(일반·배틀)를 `use_local_model()` 컨텍스트로 감싸고, 3회 지수 백오프 재시도 및 Gemini 비상 폴백을 구현한다. 배치에서 사용할 모델명은 SSM 조회 모듈을 호출하여 가져온다.
- **인프라 / LLMOps 엔지니어 (#106 이슈)**: Modal 볼륨 캐싱(`download_model.py`) 및 서버리스 vLLM 서빙(`modal_serve.py`), AWS SSM Parameter Store 조회·5분 TTL 인메모리 캐싱 모듈(`src/client/ssm.py`: `get_active_model_version(default_model=...) -> str`), GitHub Actions 투트랙 평가 및 SSM 승격 파이프라인(`.github/workflows/llmops-eval.yml`), MLflow 및 S3 평가 지표 로깅을 전담한다.

```mermaid
flowchart TD
    GH[GitHub Actions CI/CD] --> ECS[AWS ECS Fargate: FastAPI 서비스]
    ECS --> FastAPI[FastAPI 컨테이너: LangGraph]
    FastAPI --> Sched[내장 APScheduler: BATCH_ENABLED=true]

    Spring[Spring Boot 백엔드] -->|재고 부족 요청 · Trigger.ON_DEMAND| FastAPI
    FastAPI -->|주간 실시간 요청 및 검증 노드 호출| Gemini[Gemini API]

    Approve[사람 승인: 학습 모델 또는 비학습 모델] --> Release[AWS SSM Parameter Store:<br/>/cosmos/prod/model_version]
    Release -->|01:00 배치 시작 시 boto3로 파라미터 값 조회| GenJob

    Sched -->|매일 01:00 KST: 자문 락 1001 획득 태스크 1개만 진입| GenJob[01:00 생성 배치: generate.py]
    GenJob <-->|Trigger.BATCH 출제 노드 추론 요청<br/>(자동 기동 및 유휴 시 1분 내 전원 차단)| Modal[Modal 서버리스 GPU: 승인 모델 서빙]
    GenJob -->|그래프 검증 통과 후 미전송 버퍼 저장| DB[(AI 서비스 DB: 생성 버퍼)]
    GenJob -->|표준 출력 로그 배출| FireLens[ECS FireLens: Fluent Bit 사이드카]

    Sched -->|매일 03:00 KST: 자문 락 1002 획득 태스크 1개만 진입| SendJob[03:00 전송 배치: send.py]
    SendJob -->|미전송 결과 조회| DB
    SendJob -->|Spring API로 전송 (GPU 불필요)| Spring
    SendJob -->|표준 출력 로그 배출| FireLens

    FireLens -->|사설망 로그 직접 푸시| Loki[Loki: 모니터링 EC2]
    Loki --> Grafana[Grafana Alerting: LogQL 실시간 평가]
    Grafana --> Discord[디스코드 웹훅 알림 직접 발송]

    GenJob -.->|Modal 3회 재시도 실패 시 비상 폴백| Gemini
```

역할과 배포 경계는 다음과 같다.

| 경계 | 역할 | 배포 단위 | 모델 변경 시 동작 |
|---|---|---|---|
| FastAPI API 서비스 | 온디맨드 그래프 실행(`Trigger.ON_DEMAND`), 검증·재시도·폐기 처리 | AWS ECS Fargate 태스크 | 온디맨드 경로는 Gemini를 사용하고 내장 APScheduler로 새벽 배치 예약 |
| 정기 생성 배치 | Spring 재고와 AI DB 버퍼를 확인해 부족분 생성 후 미전송 버퍼에 저장 | FastAPI 컨테이너 내 01:00 스케줄 태스크, 자문 락(`1001`) 획득 태스크 1개에서 기존 `src/batch/generate.py` 실행 | SSM Parameter Store에서 승인된 `model_version`(학습 또는 비학습 모델)을 조회해 Modal 엔드포인트를 호출. ECS 재배포 및 인스턴스 온/오프 제어 코드 불필요 |
| 정기 전송 배치 | 미전송 문제 버퍼를 조회해 Spring API로 전송 | FastAPI 컨테이너 내 03:00 스케줄 태스크, 자문 락(`1002`) 획득 태스크 1개에서 기존 `src/batch/send.py` 실행 | GPU 없이 전송하며 자문 락으로 다중 태스크 중복 전송을 방지 |
| 모델 추론 | 정기 문제 재고 생성 배치에 승인된 모델(비학습 `Qwen3.5-122B-FP8` 또는 학습 병합 모델) 제공 | Modal 서버리스 GPU 엔드포인트 (Modal Volume 사전 캐싱 마운트) | 첫 요청 시 자동 기동되고 유휴 시 1분 내 전원이 자동 차단(0대 축소)되어 유휴 과금 0원 |
| 모델 자산 | 가중치, 토크나이저, 추론 설정(`cosmos_train_config.json`), 체크섬 보관 | Modal Volume, 불변 S3 객체(학습 모델), MLflow 모델 레지스트리 항목 | 새 버전 경로 추가 및 동기화. 기존 버전 덮어쓰기 금지 |
| 관제 및 알림 | 01:00 생성 및 03:00 전송의 완료·경고·실패 감지, 디스코드 알림 발송 | PLG 스택(ECS FireLens + Loki + Grafana Alerting) | 파이썬 코드 수정 및 EventBridge 없이 컨테이너 표준 출력을 감지하여 Grafana에서 디스코드 직접 발송 |

#### ECS Fargate의 PLG 연동 및 배치 디스코드 알림 상세 설계 (실제 코드 로그 매핑)

ECS Fargate는 호스트 서버에 직접 접근할 수 없으므로, 태스크 정의에 AWS 공식 `aws-for-fluent-bit` 이미지를 **FireLens 사이드카 컨테이너**로 구성한다. FastAPI 컨테이너의 `logDriver`를 `awsfirelens`로 지정하면 CloudWatch Logs 비용 없이 사설망 내 모니터링 EC2의 Loki(`http://<모니터링_EC2_사설IP>:3100/loki/api/v1/push`)로 표준 출력 로그가 직접 푸시된다(메트릭은 Prometheus의 `ecs_sd_configs`로 수집).

애플리케이션 파이썬 코드(`generate.py`, `send.py`)에 웹훅 통신 코드를 넣지 않고, 현재 코드가 출력하는 실제 로그 문자열을 Grafana Alerting의 LogQL로 감지하여 디스코드로 전송한다. 특히 `generate_normal()`은 모든 조합의 재고가 충분할 때 `'일반 문제 생성 끝'` 대신 `'모든 조합의 재고가 충분해 일반 문제를 만들지 않음'`을 출력하고, 슬롯 생성 실패 시 예외 대신 `WARNING` 로그를 남기므로 이를 빠짐없이 매핑한다.

| 배치 구분 | 알림 등급 | 감지할 실제 코드 로그 패턴 (`src/batch/generate.py`, `send.py`) | Grafana LogQL 쿼리 조건 예시 |
|---|---|---|---|
| **01:00 생성 배치** | **성공 (초록)** | `일반 문제 생성 끝: %d/%d개, %.0f초`<br/>또는 `모든 조합의 재고가 충분해 일반 문제를 만들지 않음` | `count_over_time({job="ecs-fastapi"} \|~ "일반 문제 생성 끝\|모든 조합의 재고가 충분해 일반 문제를 만들지 않음" [5m]) > 0` |
| **01:00 생성 배치** | **경고 (노랑)** | `채우지 못한 조합: %s`<br/>또는 `배틀 문제를 %d번 시도했지만 만들지 못함`<br/>또는 `Spring 재고를 받지 못해 버퍼 재고만 보고 생성함` | `count_over_time({job="ecs-fastapi"} \|~ "채우지 못한 조합\|시도했지만 만들지 못함\|Spring 재고를 받지 못해" [5m]) > 0` |
| **01:00 생성 배치** | **실패 (빨강)** | `생성 배치 단계 실패: %s`<br/>또는 `생성 배치를 시작하지 못함` | `count_over_time({job="ecs-fastapi"} \|~ "생성 배치 단계 실패\|생성 배치를 시작하지 못함" [5m]) > 0` |
| **03:00 전송 배치** | **성공 (초록)** | `일반 문제 전송 끝: %d개` | `count_over_time({job="ecs-fastapi"} \|= "일반 문제 전송 끝" [5m]) > 0` |
| **03:00 전송 배치** | **실패 (빨강)** | `전송 배치 단계 실패: %s`<br/>또는 `전송 배치를 시작하지 못함`<br/>또는 `데일리 전송 실패`<br/>또는 `배틀 전송 실패`<br/>또는 `Spring 장애가 계속돼 일반 문제 전송을 멈춤`<br/>또는 `Spring이 거부한 문제`<br/>또는 `Spring 저장은 됐지만 전송 표시에 실패함` | `count_over_time({job="ecs-fastapi"} \|~ "전송 배치 단계 실패\|전송 배치를 시작하지 못함\|데일리 전송 실패\|배틀 전송 실패\|일반 문제 전송을 멈춤\|Spring이 거부한 문제\|전송 표시에 실패함" [5m]) > 0` |

**새벽 01:00 Modal 엔드포인트 장애 시의 긴급 대응 정책**:
1. **Modal 엔드포인트 자동 재시도**: 일시적인 콜드 스타트 지연이나 네트워크 순단 발생 시, 클라이언트 레벨에서 최대 3회(지수 백오프) 재시도를 수행한다.
2. **비상 Gemini 자동 폴백**: Modal 엔드포인트가 3회 재시도에도 응답하지 않거나 크레딧 소진·클라우드 장애가 발생한 경우, 03:00 Spring 전송 배치 전까지 서비스 재고 고갈(아침 사용자 장애)을 방지하기 위해 사전에 합의된 '비상 Gemini 폴백 플래그(`BATCH_FALLBACK_TO_GEMINI=true`)'에 따라 즉시 상용 Gemini API로 전환하여 당일 부족분 재고를 보충하고 경고 로그를 남긴다.
3. **PLG 긴급 알람**: 폴백 경고 로그 또는 배치 실패 로그가 찍히는 즉시 Grafana Alerting이 이를 감지하여 운영 담당자의 디스코드 채널로 긴급 경보를 발송한다.

---

## 3.2 기존 작업 방식과의 괴리 해소 및 AI 팀원 작업 가이드

인프라 파이프라인이 고도화되더라도 AI 팀원의 기존 핵심 로직(`src.batch` 배치 코드, `NB1`·`NB2` 학습/병합 노트북, `evals/` 평가기, 관측성 트레이스 수집)은 수정 없이 재사용되며, 수작업으로 진행되던 서버 기동, 로그 복사, 알림 발송을 인프라가 대신 감싸서 자동화한다.

| 작업 영역 | 기존 수행 방식 | 개선된 방식 및 인프라 자동화 | AI 팀원이 실제로 수행할 작업 |
| :--- | :--- | :--- | :--- |
| **새벽 배치 작업** | FastAPI 웹 서버 내부 APScheduler가 01:00 생성과 03:00 전송을 프로세스 안에서 실행 | EventBridge 없이 기존 APScheduler 스케줄(`BATCH_ENABLED=true`)과 진입점 코드를 100% 유지하며, 추론 호출처만 SSM 파라미터 값을 읽어 Modal 서버리스 엔드포인트로 연결. ECS 다중 태스크 중복 실행은 PostgreSQL 자문 락으로 방어 | **배치 코드 변경 없음**. 기존 `src.batch` 코드는 그대로 유지되며, 배포 환경 변수(`BATCH_ENABLED=true`) 설정 유지 |
| **모델 추론 분기** | 모든 문제 생성 요청을 상용 Gemini API(`ChatGoogleGenerativeAI`)로 단일 처리 | 새벽 정기 배치(`Trigger.BATCH`)의 문제 출제 노드(일반·배틀)는 AWS SSM에 저장된 승인 모델을 Modal 엔드포인트로 호출하고, 주간 실시간 온디맨드 요청(`Trigger.ON_DEMAND`) 및 검증 노드는 Gemini API로 자동 분기 | AI 팀원(#98)이 `use_local_model()` 컨텍스트로 배치 노드를 감싸고 비상 폴백을 구현하며, 인프라(#106)가 제공하는 `src/client/ssm.py`의 `get_active_model_version()`을 호출해 모델명을 조회 |
| **학습 메트릭 및 평가 기록** | 코랩 콘솔의 손실값과 로컬 평가 결과를 사람이 직접 복사해 노션이나 시트에 기록 | **1) 학습 시**: 코랩(`NB1`)에서 MLflow로 실시간 손실값 자동 저장<br/>**2) 비학습 모델 평가 시**: GitHub Actions가 평가 완료 후 MLflow에 모델명·프롬프트 버전·통과율을 자동 기록 | 학습 노트북(`NB1` 셀 13)의 `report_to = 'none'`을 **`report_to = 'mlflow'`로 한 단어 수정** 및 코랩 Secret에 MLflow 접속 정보 1회 등록 |
| **그래프 실행 추적** | LangChain·LangGraph에 연결된 LangSmith로 실행 추적 확인 | **Langfuse로 통합 관측**. LangGraph 실행 config에 `langfuse` CallbackHandler를 연결하여 노드별 입출력, 레이턴시, 토큰/비용 실시간 수집 및 프롬프트 버전 태깅 | 환경 변수(`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`) 등록 및 CallbackHandler 연결 |
| **평가 및 배포 (학습/비학습 공통)** | 코랩에서 vLLM+ngrok을 띄우고 로컬에서 주소를 복사해 수동 채점 | GitHub Actions 화면에서 **`base_model`(비학습) 또는 `trained_model`(학습)을 선택**해 실행하면, Modal 서버리스 GPU에서 AI 팀 평가기(`evals/`)를 자동 실행 후 PR 비교표 게시 및 디스코드 알림 발송. 승인 시 AWS SSM 파라미터 자동 갱신 | GitHub Actions에서 모델 유형·이름 선택 후 실행 버튼을 누르고, 디스코드/PR에 올라온 `evals.summarize` 비교표 확인 후 승인 클릭 |
| **배치 모니터링 알림** | 알림 부재 또는 애플리케이션 코드 내 웹훅 직접 호출 고민 | **PLG 스택(ECS FireLens + Loki + Grafana)**이 표준 콘솔 로그를 실시간 감지하여 디스코드로 자동 발송 | **파이썬 알림 코드 0줄**. 기존 `logger.info`, `logger.warning`, `logger.error` 그대로 유지 |

### AI 팀원 관점의 핵심 변경 상세

1. **학습 모델과 비학습 모델 모두 동일한 방식으로 평가·배포**:
   - 이번 V2처럼 학습 없이 `Qwen/Qwen3.5-122B-A10B-FP8`을 사용할 때는 GitHub Actions에서 `track_type: base_model`만 골라 실행하면 평가기(`evals/`)가 돌고 MLflow·S3에 결과가 저장된 뒤, 승인 즉시 AWS SSM Parameter Store에 등록되어 다음 날 새벽 01:00 배치부터 바로 적용된다.
   - 추후 V2 이후에 새로운 파인튜닝 모델을 실험할 때는 `track_type: trained_model`만 고르면 동일한 파이프라인을 그대로 탈 수 있다.

2. **코랩 학습 노트북(`NB1`) 적용 코드 예시 (단 1줄 변경)**:
   - 현재 AI 팀원의 `NB1` 노트북 셀 13에는 이미 Hugging Face `Trainer`와 체크포인트 자동 업로드(`push_to_hub=True`)가 구현되어 있으므로, `report_to` 인자만 `'mlflow'`로 바꾸면 모든 스텝별 손실값(`loss`)과 검증 손실값(`eval_loss`)이 실시간으로 MLflow 대시보드에 그려진다.
   ```python
   # NB1 노트북 셀 2: Colab Secret에서 MLflow 접속 정보 로드 (1회 추가)
   os.environ['MLFLOW_TRACKING_URI'] = userdata.get('MLFLOW_TRACKING_URI')
   os.environ['MLFLOW_TRACKING_USERNAME'] = userdata.get('MLFLOW_TRACKING_USERNAME')
   os.environ['MLFLOW_TRACKING_PASSWORD'] = userdata.get('MLFLOW_TRACKING_PASSWORD')

   # NB1 노트북 셀 13: TrainingArguments 설정 (기존 'none' -> 'mlflow' 한 단어 변경)
   kw = dict(
       output_dir = OUT_DIR,
       ...,
       push_to_hub = True, hub_model_id = HUB_REPO, hub_private_repo = True,
       hub_strategy = 'checkpoint',
       report_to = 'mlflow',   # 기존 'none'에서 'mlflow'로 변경!
       run_name = f"{MODEL_KEY}-{RUN_NAME}",
       seed = SEED,
   )
   ```

3. **샤드 단위 병합(`NB2` `lora_merge.py`)의 CI 자동화 가능**:
   - AI 팀원이 작성한 `NB2`의 파트 A(`lora_merge.py`)는 모델을 GPU에 올리지 않고 CPU에서 safetensors 샤드를 하나씩 받아 병합 후 Hugging Face에 올리는 구조이므로, 코랩을 켜지 않고 GitHub Actions(또는 서버 CPU 작업)에서 자동으로 실행되도록 통합할 수 있다.

---

## 3.3 다중 추론 인프라 유연화 및 비용 최적화 (인프라 엔지니어 관점)

인프라 엔지니어링 관점에서 이번 LLMOps 파이프라인의 핵심은 **상시 고정 비용을 0원으로 방어하면서, 코드 수정이나 컨테이너 재배포 없이 연산 자원이 필요한 순간에만 서버리스로 GPU를 가동하고 자동 종료하는 고효율 자원 수명주기를 구축하는 것**이다.

```mermaid
flowchart TD
    subgraph Client ["클라이언트 계층 (비즈니스 로직 수정 0%)"]
        EVAL_CLI["AI 팀 평가기 · evals/"]
        BATCH_CLI["새벽 생성 배치 · src.batch / Trigger.BATCH"]
    end

    subgraph Router ["추론 공급자 추상화 계층 · src/client/llm.py"]
        SSM_PARAM["AWS SSM Parameter Store 조회<br/>(/cosmos/prod/model_version)"]
        ENV_ROUTER{"INFERENCE_PROVIDER<br/>및 모델 분기"}
        SSM_PARAM --> ENV_ROUTER
    end

    subgraph Providers ["GPU 추론 공급자 (OpenAI 호환 /v1/chat/completions)"]
        direction TB
        subgraph P_Modal ["1단계 (현재 기본): Modal 서버리스 GPU"]
            MODAL_EP["Modal 서버리스 엔드포인트 · H200/B200/A100<br/>(Modal Volume 캐싱 · 자동 기동 및 1분 내 0대 축소)"]
        end

        subgraph P_RunPod ["2단계 (대용량 확장 시): RunPod 온디맨드 GPU"]
            RUNPOD_EP["RunPod 온디맨드 GPU Pod<br/>(네트워크 볼륨 캐싱 + vLLM)"]
        end

        subgraph P_Gemini ["비상 폴백 및 온디맨드: 상용 API"]
            GEMINI_EP["상용 Gemini API<br/>(주간 실시간 생성 및 배치 비상 폴백)"]
        end
    end

    EVAL_CLI --> ENV_ROUTER
    BATCH_CLI --> SSM_PARAM

    ENV_ROUTER -->|modal 기본 선택 시| MODAL_EP
    ENV_ROUTER -->|향후 runpod 확장 선택 시| RUNPOD_EP
    MODAL_EP -.->|3회 재시도 실패 또는 크레딧 소진 시| GEMINI_EP
    RUNPOD_EP -.->|품절 시 대체 기종 시도 후 우회| MODAL_EP
```

#### 1. 추론 인터페이스의 표준화 (OpenAI 규격 호환) 및 무중단 모델 전환
- Modal의 서버리스 vLLM 서빙 엔드포인트와 RunPod 위에서 구동되는 vLLM은 모두 업계 표준인 **OpenAI 호환 엔드포인트(`POST /v1/chat/completions`)**를 제공한다.
- 따라서 기존 AI 팀원이 작성한 배치 코드(`src.batch`)와 평가기(`evals/`)는 내부 그래프 로직 변경 없이, `src/client/llm.py`에서 `langchain-openai`(`ChatOpenAI`)를 통해 Modal 엔드포인트 주소와 AWS SSM Parameter Store에서 읽어온 `model_version`만 넘기면 학습 모델이든 비학습 모델(`Qwen/Qwen3.5-122B-A10B-FP8`)이든 100% 동일하게 동작한다.
- 특히 모델 버전과 프롬프트 설정을 도커 이미지에 하드코딩하지 않고 **SSM Parameter Store**로 분리함으로써, 모델에 이상이 생겼을 때 **ECS 컨테이너 재빌드·재배포(10~15분 소요) 없이 SSM 파라미터 값 변경만으로 10초 이내에 이전 버전이나 기본 모델로 즉시 롤백**할 수 있다.

#### 2. 인프라 비용 분석 및 상시 고정비 방어
- **MLflow Tracking 서버 (신규 전용 RDS 생성 비용 방어)**:
  - 신규 전용 RDS 인스턴스나 전용 ALB를 별도로 생성할 때 발생하는 추가 고정비(월 수만 원)를 방어하기 위해, 기존 공인 ALB 호스트 라우팅과 이미 24시간 가동 중인 모니터링 EC2의 도커 컴포즈에 경량 PostgreSQL 컨테이너(`postgres:15-alpine`)를 배포한다. 단, 모니터링 EC2 자체의 기본 인스턴스/EBS 고정비는 이미 지출 중인 인프라이며, 메모리 부하와 디스크 증가를 관리하여 EC2 스펙 상향(Scale-up)에 따른 비용 인상을 억제한다.
- **운영 배치 및 평가 추론 (유휴 비용 0원)**:
  - `Qwen/Qwen3.5-122B-A10B-FP8`을 수용할 수 있는 H200(141GB) 또는 B200(180GB) 급 GPU를 AWS에서 상시 인스턴스로 켜두면 월 수백만 원의 고정비가 발생하므로 이를 배제한다.
  - Modal 서버리스 GPU 엔드포인트를 사용하여, 문제 생성이 진행되는 수 분~수십 분의 순수 연산 시간에 대해서만 초 단위로 비용(30달러 무료 크레딧 우선 차감)을 지불하고, 배치가 끝나면 1분 뒤 0대로 자동 축소되어 유휴 비용이 0원이다.
- **PLG 기반 알림 파이프라인 (추가 비용 0원)**:
  - AWS EventBridge, CloudWatch Logs 지표 필터, SNS, Lambda를 추가 생성하지 않고 ECS 태스크의 FireLens 사이드카와 기존 모니터링 서버의 Loki, Grafana Alerting을 그대로 활용하여 CloudWatch 로그 수집비 및 알림 인프라 추가 비용이 0원이다.

#### 3. 장애 대비 다중 가용성 폴백 체계
- **1순위 (기본 운영)**: 새벽 01:00 FastAPI 내부 APScheduler가 SSM 파라미터 값을 읽어 Modal 서버리스 GPU 엔드포인트를 호출하여 배치 생성 수행 (일시 오류 시 지수 백오프 3회 재시도).
- **2순위 (비상 최종 폴백)**: Modal 엔드포인트가 3회 재시도에도 실패할 경우, 03:00 Spring 서버 전송 마감 전 당일 부족분 재고를 안전하게 보충하기 위해 즉시 상용 Gemini API로 폴백하여 생성 수행 후 PLG 스택을 통해 디스코드 경고 알림 발송.

---

## 4. 표준 실험 및 모델 검증 흐름

### 4.1 변경 준비 (비학습 트랙 / 학습 트랙 선택)
각 실험과 모델 도입은 다음 두 가지 경로 중 하나로 시작한다. 실행 식별자는 자동 생성하며 예시는 `exp-2026-10-18-a1b2c3` 형식으로 한다.
- **비학습 모델을 사용하는 경우 (`base_model`)**: 도입할 오픈소스 모델 식별자(예: `Qwen/Qwen3.5-122B-A10B-FP8`) 또는 개정된 프롬프트 버전(`generate_problem/v10` 등)을 준비하고 바로 4.5절의 자동 평가 단계로 진입한다.
- **학습을 하는 경우 (`trained_model`)**: 4.2절~4.4절의 데이터 준비, LoRA 학습, 샤드 병합 과정을 거쳐 4.5절의 자동 평가 단계로 진입한다.

### 4.2 데이터 준비 (학습을 하는 경우)
공개 원천 데이터와 사용 조건을 등록하고, 재현 가능한 전처리·정제·분할을 수행한다. 학습용 텍스트는 Gemini로 한국어 번역하고, 번역 누락·빈 결과·JSONL 스키마 오류와 품질 검사를 통과한 결과만 학습·검증 데이터셋(`train.jsonl`, `val.jsonl`) 버전으로 발행한다. 고정 평가 요청셋(`requests_v1.jsonl`, 72건)은 학습 데이터와 별도로 관리하며 학습에 섞지 않는다. 각 데이터셋 버전에 다음을 기록한다.

- 원천 데이터 출처와 사용 조건
- 전처리 코드 커밋 해시
- Gemini 모델 식별자·버전, 번역 프롬프트 버전·해시, 번역 설정과 실행 식별자
- 번역 전후 샘플 수, 실패·재시도 수, 자동 검사 통과율과 사람 검수 기록
- 샘플 수, 분할 비율, 중복·누락 검사 결과
- 파일 SHA-256 및 비식별화 검사 결과

### 4.3 학습 (학습을 하는 경우 - 코랩 A100 또는 외부 GPU 서버)
모델 크기와 VRAM 요구량에 따라 학습 연산 환경을 선택한다. 4bit QLoRA가 지원되는 `Qwen3.8-27B` 등은 코랩 A100(40GB)에서, 16bit LoRA가 필요한 모델(`Qwen3.6-27B`, `gemma-4-26B` 등)은 80GB 이상 외부 GPU 서버(RunPod·Modal)에서 버전 관리된 학습 노트북(`NB1`)을 실행한다.

학습 프롬프트는 서빙 때 vLLM이 만드는 프롬프트와 바이트 단위로 동일하게 `apply_chat_template(..., add_generation_prompt=True, enable_thinking=False)`로 구성하고 정답 JSON 부분에만 손실값을 부여한다. 학습 시작 시 `report_to="mlflow"` 설정을 통해 공인 HTTPS로 연결된 MLflow 서버(`https://mlflow.도메인`)에 하이퍼파라미터와 스텝별 손실값(`loss`, `eval_loss`)이 실시간 기록되며, 10 스텝마다 Hugging Face 비공개 저장소의 `last-checkpoint/`로 체크포인트가 자동 백업된다. 학습 완료 시 최종 어댑터와 **`cosmos_train_config.json`**을 업로드한다. 학습 실행에는 다음을 필수 기록한다.

- 기반 모델명 및 정확한 모델 리비전
- 학습 연산 환경 및 GPU 사양
- 학습 데이터셋 버전 및 해시
- 에포크, 스텝, 배치 크기, 그래디언트 누적 스텝, 학습률 스케줄러, 최적화기, 시드(`3407`)
- QLoRA/LoRA 어댑터 설정(`r=16`, `alpha=16`, `lora_dropout=0`, 양자화 설정)
- 실시간 학습 손실값, 유효성 검증 손실값 곡선 및 `best_model_checkpoint`
- 생성된 산출물의 Hugging Face 저장소 경로, `cosmos_train_config.json` 및 S3 백업 체크섬

### 4.4 샤드 단위 병합 및 양자화 패키징 (학습을 하는 경우)
Unsloth 멀티모달 래퍼 위에서 학습된 LoRA 어댑터를 vLLM에서 안정적으로 서빙하기 위해 `NB2`의 병합·양자화 파이프라인을 수행한다.

- **샤드 단위 무-GPU 병합 (`lora_merge.py`)**: 모델을 GPU에 올리지 않고 CPU 환경에서 원본 16bit 모델의 safetensors 샤드를 하나씩 내려받아 비전(`visual`, `vision`) 및 `mtp` 레이어를 제외한 언어 모델 레이어에 $W' = W + (B \times A) \times \frac{\alpha}{r}$ 수식으로 어댑터를 병합한 뒤, Hugging Face 비공개 저장소(`...-merged`)에 업로드한다.
- **선택적 4bit 양자화 (`llm-compressor` W4A16)**: L4 등 소형 GPU 서빙이 필요한 경우, 병합된 모델을 `llm-compressor`의 RTN(`W4A16`, 출력층·비전·`mtp`·`in_proj_a/b` 제외) 방식으로 압축하여 `...-w4a16` 저장소에 업로드한다.

### 4.5 AI 팀 평가기(`evals/`) 자동 실행 (학습 / 비학습 공통)
GitHub Actions에서 `workflow_dispatch`로 평가 유형(`base_model` 또는 `trained_model`)과 모델 식별자(예: `Qwen/Qwen3.5-122B-A10B-FP8` 또는 `...-merged`)를 지정해 실행하면, 고정 요청셋(`requests_v1.jsonl`, 72건)으로 **AI 팀원이 만든 기존 평가기(`evals/`)**를 자동 실행한다. 상시 GPU 서버를 두지 않고 **Modal 서버리스 GPU 엔드포인트를 호출하여 평가를 수행하고 유휴 시 자동 종료**하는 격리 수명주기를 적용한다.

- **서버리스 vLLM 기동 및 볼륨 마운트**: 평가 트리거 시 Modal Volume에 사전 캐싱된 모델 가중치(`Qwen/Qwen3.5-122B-A10B-FP8` 또는 학습 병합 모델)를 마운트하여 vLLM 엔드포인트를 준비한다(`transformers >= 5.0`, `enable_thinking=False` 적용). 대용량 가중치의 인터넷 재다운로드가 없으므로 1분 안팎으로 추론을 시작한다.
- **AI 팀 평가기 3단계 실행 (`evals.generate` → `evals.score` → `evals.summarize`)**:
  1. `python -m evals.generate`: 고정 72건 요청셋(`requests_v1.jsonl`)에 대해 후보 모델의 `generate_problem` 출제 노드를 실행하여 결과를 JSONL에 기록한다(요청별 덧붙이기 방식이라 중단 시 이어서 실행 가능).
  2. `python -m evals.score`: 생성된 문제에 대해 실제 운영 그래프의 정적 검증(`static_validate`)과 의미 검증(`semantic_validate`, 모순 검사·정답 코드 생성·Judge0 테스트케이스 검증)을 그대로 재생하여 채점한다.
  3. `python -m evals.summarize`: 모델별·요청별 통과율, 단계별 폐기 사유, 다양성 지표를 집계하여 기준선 모델(Gemini 등)과의 비교표를 생성한다.
- **학습 / 비학습 공통 아티팩트 및 추적 연동**:
  - **MLflow**: 학습 모델(`trained_model`)과 비학습 모델(`base_model`) 모두 동일하게 `evals.summarize`가 산출한 통과율, 단계별 폐기율, 사용 프롬프트 버전(`v10`), 모델 식별자를 MLflow 평가 지표로 기록하여 모든 후보 모델의 성적표를 한곳에서 비교할 수 있게 한다.
  - **Langfuse 및 S3**: 72건 그래프 실행 트레이스는 Langfuse에 자동 기록되고, 결과 JSONL과 비교표 원문은 실행별 S3 경로에 불변 보관된다.
- **완료 후 자동 축소 및 다채널 알림**: 평가 요청이 종료되면 Modal GPU 컨테이너는 유휴 시간 경과 후 0대로 자동 축소되어 과금을 차단하며, GitHub Actions가 비교표를 GitHub PR 코멘트에 게시하고 디스코드 웹훅으로 평가 완료 요약 알림을 자동 전송한다.

AI 팀 평가기(`evals/`)가 검증하는 필수 지표:

| 영역 | 지표 예시 |
|---|---|
| 요청 준수 | 난이도·카테고리 일치율 |
| 형식 준수 | 제목·본문·선택 근거 길이, 예시 개수, 필수 언어 제한 충족률 |
| 스키마 | 숫자/문자 제약조건 형식, 입력·출력 조건 누락률 |
| 문제 정합성 | 공개 예시 정답 일치율, 정답 코드·테스트케이스 Judge0 실행 통과율 |
| 중복 및 다양성 | 참고 문제와 지문 유사도 및 초과 비율, 출제 다양성 지표 |
| 출력 안전성 | 잘림 비율, `<think>` 노출 비율(`enable_thinking=False` 검증), JSON 파싱 실패율 |
| 생성 그래프 | 단계별 지연, 오류율, 단계별 폐기 사유 및 폐기율, 재시도 횟수, 최종 통과 문제 수 |
| 비용·성능 | 토큰 수, 평균 및 p95 지연 시간, GPU 실행 시간 |

### 4.6 사람 승인 및 AWS SSM 파라미터 등록 기준 (학습 / 비학습 공통)

인프라 CI에서 평가기 실행이 완료되더라도 자동으로 운영에 반영되지 않는다. `evals.summarize` 평가 보고서가 생성되면 담당자가 승인 또는 반려하며, 승인 조건은 프로젝트에서 합의한 다음 기준을 모두 만족해야 한다.

1. 요청 난이도·카테고리 일치율은 100%여야 한다.
2. 제목 30자(`MAX_TITLE_LENGTH`), 지문 2048자(`MAX_CONTENT_LENGTH`), 선택 근거 100자(`MAX_CATEGORY_REASON_LENGTH`) 제한과 JSON 스키마를 모두 만족해야 한다.
3. 공개 예시는 1~3개여야 하고, 4개 언어별(`PYTHON`, `JAVA`, `JAVASCRIPT`, `CPP`) 실행 제한과 입력·출력 제약조건을 갖춰야 한다. 숫자형 제약에는 범위가 있고 문자열형 제약의 숫자 범위 필드는 비어 있어야 한다.
4. 공개 예시는 지문 규칙에 따라 계산한 출력과 일치하고, 생성된 정답 코드와 테스트 케이스가 Judge0에서 검증되어야 한다(실행 제한 정상 전달 확인 포함).
5. `<think>` 노출, 잘림, JSON 파싱 실패는 0건이어야 한다.
6. 참고 문제와의 지문 겹침이 정한 비교 방식으로 50%를 넘으면 실패 처리한다.
7. 실제 LangGraph 생성 흐름(`evals.score` 재생 결과)에서 실질 통과율·폐기율·지연이 기준선 대비 프로젝트에서 합의한 허용 범위 내에 있어야 한다.
8. 사람이 `evals.summarize` 비교표와 평가 샘플을 확인하고 승인 기록을 남긴다.

승인이 완료되면 **1) 학습을 한 경우(`trained_model`)**와 **2) 비학습 모델을 사용하는 경우(`base_model`, 예: `Qwen/Qwen3.5-122B-A10B-FP8`)** 모두 동일하게 MLflow Model Registry에 평가 계보와 함께 등록하고, 운영 대기 릴리스 설정인 **AWS SSM Parameter Store(`/cosmos/prod/model_version`)에 승인된 모델 식별자와 manifest 경로를 파라미터 값으로 저장**한다. 승인 시점에는 즉시 배치를 실행하지 않으며, 실제 운영 반영은 다음 새벽 01:00 KST 정기 생성 배치가 시작할 때 해당 SSM 파라미터 값을 꺼내어 수행한다.

### 4.7 전체 엔드투엔드 운영 승격 시나리오 요약

1. **[진입 경로 선택]**
   - **경우 1 (학습을 하는 경우)**: AI 팀원이 코랩 A100 또는 외부 GPU 서버에서 학습(`NB1`, `report_to="mlflow"`로 손실값 실시간 기록) 및 샤드 병합(`NB2` `lora_merge.py`)을 완료해 Hugging Face 비공개 저장소에 올린 뒤, GitHub Actions에서 `track_type: trained_model`로 평가 워크플로를 실행한다.
   - **경우 2 (비학습 모델을 사용하는 경우 · V2 기본)**: 별도 학습 없이 GitHub Actions에서 `track_type: base_model`과 오픈소스 모델 식별자(`Qwen/Qwen3.5-122B-A10B-FP8`)를 선택해 평가 워크플로를 실행한다.
2. GitHub Actions가 대상 모델 가중치가 Modal Volume에 캐싱되어 있는지 확인(학습 모델의 경우 S3 불변 경로에도 백업)하고, Modal 서버리스 GPU 엔드포인트를 호출하여 AI 팀 평가기(`evals.generate` → `evals.score` → `evals.summarize`)를 실행한다.
3. 평가가 완료되면 Modal GPU는 1분 뒤 자동으로 0대로 축소되어 비용을 차단하고, GitHub Actions는 결과 JSONL과 비교표를 S3에 저장하며 **학습/비학습 여부와 무관하게 MLflow에 평가 통과율·폐기 사유 지표를 기록**한다(세부 그래프 실행은 Langfuse에 자동 기록). 동시에 디스코드 채널로 평가 요약 알림을 발송하고 GitHub PR에 비교표를 게시한다.
4. AI 팀원과 운영 담당자가 `evals.summarize` 비교표와 샘플을 검토하고 수동 승인을 진행한다.
5. 승인 시 GitHub Actions는 승인된 모델 식별자(`Qwen/Qwen3.5-122B-A10B-FP8` 또는 학습 모델 버전)를 **AWS SSM Parameter Store(`/cosmos/prod/model_version`)에 운영 대기 파라미터 값으로 저장**하고 종료한다.
6. 매일 새벽 01:00 ECS Fargate의 FastAPI 내부 APScheduler가 생성 배치(`run_generate`)를 시작한다. 다중 태스크 중 PostgreSQL 자문 락(`LockKey.BATCH_GENERATE`)을 획득한 1개 태스크가 **AWS SSM Parameter Store에서 저장된 모델 파라미터 값을 꺼내어**, `Trigger.BATCH` 생성 그래프의 문제 출제 노드에서 Modal 서버리스 GPU 엔드포인트를 호출해 부족한 문제 재고를 AI DB 버퍼에 적재한다. 생성이 완료되면 Modal GPU는 1분 뒤 자동 종료되며, FastAPI가 배출한 완료/경고/실패 표준 로그를 PLG 스택(ECS FireLens → Loki → Grafana Alerting)이 감지하여 디스코드로 알림을 발송한다. (Modal 3회 재시도 실패 시 비상 Gemini 폴백 수행)
7. 매일 새벽 03:00 ECS Fargate의 FastAPI 내부 APScheduler가 전송 배치(`run_send`)를 시작한다. 자문 락(`LockKey.BATCH_SEND`)을 획득한 1개 태스크가 GPU 없이 AI DB 버퍼의 미전송 문제를 Spring 백엔드 API로 전송하고, 배출된 전송 완료/실패 로그를 PLG 스택이 감지하여 디스코드로 알림을 발송한다.
8. 운영 중 품질 이상이 발견되면 컨테이너 재배포 없이 **SSM Parameter Store의 파라미터 값만 이전 승인 버전(또는 기본 Gemini API)으로 변경하여 10초 내에 즉시 롤백**한다.

---

## 5. 실험 기록 스키마

학습 모델(`trained_model`)과 비학습 모델(`base_model`) 평가 실행 모두 공통 `run manifest`를 생성하여 S3 및 MLflow 메타데이터와 연결한다.

```json
{
  "run_id": "exp-2026-10-18-a1b2c3",
  "track_type": "base_model",
  "run_type": "evaluation",
  "created_at": "2026-10-18T15:00:00+09:00",
  "git_commit": "a1b2c3d",
  "provider": "modal",
  "model": {
    "model_id": "Qwen/Qwen3.5-122B-A10B-FP8",
    "quantization": "FP8",
    "enable_thinking": false,
    "train_config_uri": null
  },
  "dataset": {"version": "requests_v1", "count": 72},
  "prompt": {"version": "generate_problem/v10", "git_commit": "a1b2c3d"},
  "eval_summary": {
    "total_requests": 72,
    "static_pass_rate": 0.958,
    "semantic_pass_rate": 0.889,
    "schema_error_count": 0,
    "results_s3_uri": "s3://cosmos-mlops/evals/exp-2026-10-18-a1b2c3/"
  },
  "ssm_parameter": "/cosmos/prod/model_version",
  "status": "completed"
}
```

---

## 6. 구현 순서 및 신뢰성 검증 계획

### 1단계: 기록 누락 제거 및 기반 환경 구성
- 프롬프트, 데이터셋, 평가 결과의 S3 보관 경로와 명명 규칙을 정한다.
- 기존 AWS 자원(공인 ALB 호스트 라우팅 `https://mlflow.도메인` + ACM 인증서, S3 버킷) 및 이미 운영 중인 모니터링 EC2 도커 컴포즈에 경량 PostgreSQL 컨테이너(`postgres:15-alpine`)를 배포하여 신규 RDS 생성 비용과 운영 DB 간섭 없이 MLflow Tracking 서버를 구축하고, GitHub Actions 및 Colab Secret 환경 변수에 기본 인증 접속 정보를 등록한다.
- 코랩 학습 노트북(`NB1` 셀 13)의 `report_to` 설정을 `'mlflow'`로 변경하여 학습 시 손실값이 실시간 기록되도록 연결하고, 비학습 모델 평가 시에도 GitHub Actions에서 MLflow로 평가 요약 지표를 기록하는 로깅 스크립트를 구성한다.
- AI 팀 평가기(`evals/`)로 고정 요청셋(`requests_v1.jsonl`, 72건)에 대한 Gemini 기준선 결과를 S3 및 MLflow에 보관한다.

### 2단계: Modal 볼륨 캐싱, Langfuse 연결 및 ECS PLG 알림 연동
- Modal Volume에 V2 확정 모델인 `Qwen/Qwen3.5-122B-A10B-FP8`(약 120GB) 및 후보 모델 가중치를 사전 캐싱하고, `transformers >= 5.0` 및 `enable_thinking=False`가 적용된 서버리스 vLLM 엔드포인트(`modal_serve.py`)를 구성하여 콜드 스타트를 1분 이내로 단축한다.
- LangGraph 및 평가기 실행 시 **Langfuse** CallbackHandler(`langfuse.callback.CallbackHandler`)를 연결하여 세부 노드별 입출력, 실행 시간, 토큰 비용, 그리고 공통 `run_id`와 `prompt_version` 태그가 함께 기록되도록 구성한다.
- **PLG 모니터링 스택**에서 ECS Fargate 태스크 정의에 **FireLens(`aws-for-fluent-bit` 사이드카)**를 구성하여 FastAPI 컨테이너 로그를 모니터링 서버의 Loki에 직접 적재하고, Grafana Alerting에 3.1절의 LogQL 규칙(01:00 생성 완료/경고/실패, 03:00 전송 완료/실패)과 디스코드 연락망을 등록한다.

### 3단계: 투트랙(`base_model` / `trained_model`) 자동 평가 CI 및 SSM 승격 구현
- GitHub Actions에 `workflow_dispatch` 입력창(`track_type: base_model | trained_model`, `model_id`, `prompt_version`)을 가진 평가 워크플로(`.github/workflows/llmops-eval.yml`)를 구현한다. (`trained_model`이고 어댑터만 올라온 경우 `NB2`의 `lora_merge.py` 무-GPU 샤드 병합을 CI에서 자동 수행할 수 있도록 연결한다.)
- Modal 서버리스 엔드포인트를 대상으로 AI 팀원이 작성한 `python -m evals.generate` → `python -m evals.score` → `python -m evals.summarize`를 순차 실행하고, 결과 JSONL과 비교표를 S3와 MLflow에 기록한다.
- GitHub PR 코멘트에 `evals.summarize` 비교표를 자동 게시하고 디스코드 채널로 평가 완료 알림을 발송하며, 담당자 승인 시 **AWS SSM Parameter Store(`/cosmos/prod/model_version`)**에 승인된 모델 식별자를 자동 업데이트하도록 구성한다.

### 4단계: 승인 모델 운영 배치 연동 및 장애 주입 검증
- AI 팀원(#98)이 `src/` 앱 계층에서 `use_local_model()` 컨텍스트 블록으로 `Trigger.BATCH` 출제 노드(일반·배틀)를 감싸고, 인프라(#106)가 제공하는 `src/client/ssm.py`의 `get_active_model_version()`을 호출하여 AWS SSM Parameter Store에서 조회한 `model_version`으로 Modal 엔드포인트를 호출하도록 연결한다 (`Trigger.ON_DEMAND` 및 검증 노드는 Gemini API 유지).
- **다중 태스크 동시성 경합 검증**: ECS Fargate에서 다중 태스크(2~4개)가 떠 있을 때 PostgreSQL 자문 락(`pg_try_advisory_lock`)을 통해 단 1개의 태스크만 배치를 실행하고 나머지 태스크는 즉시 건너뛰는 것을 Loki 로그로 검증한다.
- **장애 주입 및 무중단 롤백 검증**: Modal 엔드포인트 타임아웃/오류를 인위적으로 주입하여 ① 지수 백오프 3회 재시도 후 비상 Gemini 폴백(`BATCH_FALLBACK_TO_GEMINI=true`)으로 문제 생성이 정상 완주되는지, ② 폴백 경고 로그가 ECS FireLens → Loki → Grafana를 거쳐 1분 내 디스코드 경보로 발송되는지, ③ SSM Parameter Store 값 변경만으로 재배포 없이 10초 내 모델 롤백이 이루어지는지 엔드투엔드로 검증하고 지표를 기록한다.

---

## 7. 보안과 운영 원칙

- **자격 증명 분리**: 외부 GPU 서버(RunPod·Modal), Colab, GitHub Actions의 자격 증명은 각 플랫폼의 비밀 저장소에서 주입하며 Git이나 콘솔 출력에 남기지 않는다. 코랩 Secret에는 Hugging Face 토큰과 MLflow 기본 인증 정보만 두며 AWS 자격 증명은 절대 두지 않는다. AWS S3 업로드 및 SSM Parameter Store 갱신은 GitHub Actions의 OIDC 임시 자격 증명과 ECS 태스크 IAM 역할로 수행한다.
- **MLflow 공인 통신 보안**: 인터넷을 경유하는 외부 학습 환경·GitHub Actions와 MLflow 간의 통신은 HTTPS 인증서와 HTTP 기본 인증을 통해 보호한다.
- **불변 저장소 원칙**: S3 모델 가중치, 데이터셋, 평가 결과 JSONL은 버전 고정 경로에 불변으로 저장하며 덮어쓰기를 금지한다.
- **컴퓨팅 및 네트워크 격리**: 학습용 GPU 서버 및 Modal 서버리스 추론 환경은 운영 ECS Fargate의 FastAPI 태스크와 물리적으로 분리하여 운영 웹 서버의 리소스 간섭을 원천 차단한다. Modal 엔드포인트는 인증 토큰을 통해 허가된 평가 워크플로와 배치 태스크에서만 호출하도록 통제한다.

---

## 8. 결론 및 요약

본 설계안은 기존의 상시 GPU 운영 방식과 수동 평가·배포 병목에서 탈피하여, **Modal 서버리스 GPU 엔드포인트와 대용량 볼륨 사전 캐싱을 채택함으로써 인스턴스를 켜고 끄는 복잡한 인프라 제어 코드 없이 요청 시에만 GPU를 자동 가동하고 유휴 시 1분 내 전원을 자동 차단(0대 축소)**하는 비용 최적화 아키텍처를 제시한다.

특히 **1) 파인튜닝 학습을 하는 경우(`trained_model`, `NB1` 학습 및 `NB2` 무-GPU 샤드 병합)**와 **2) 비학습 오픈소스 모델을 사용하는 경우(`base_model`, 이번 V2 확정 모델인 `Qwen/Qwen3.5-122B-A10B-FP8` 등)** 두 가지 경우의 수를 모두 GitHub Actions 드롭다운 선택 하나로 실행할 수 있도록 설계했다. 어느 경로든 **AI 팀원이 구축한 평가기(`evals.generate` → `evals.score` → `evals.summarize`)를 동일하게 거쳐 MLflow·Langfuse·S3에 성적표를 남기고, 승인된 모델만 AWS SSM Parameter Store에 저장되어 새벽 01:00 배치 시점에 꺼내 쓰도록 일원화**함으로써 무검증 배포를 막고 컨테이너 재배포 없는 10초 내 즉시 롤백을 달성한다.

마지막으로 운영 배포 환경인 **AWS ECS Fargate**에서는 별도의 EventBridge Scheduler 없이 **기존 FastAPI 내부 APScheduler와 PostgreSQL 자문 락(`pg_try_advisory_lock`)을 활용해 다중 태스크 중복 실행을 원천 차단**하고, **ECS FireLens 사이드카 + Loki + Grafana Alerting으로 구성된 PLG 모니터링 스택**으로 배치 완료·경고·실패 알림을 처리함으로써 파이썬 알림 코드 0줄, 신규 전용 인프라 프로비저닝 최소화, 유휴 GPU 비용 0원으로 신뢰성 높은 LLMOps 파이프라인을 완성한다.
