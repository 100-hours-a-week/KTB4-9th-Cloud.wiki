<h2>1. 목표</h2>
<p>알고리즘 문제 생성 모델을 지속적으로 고도화하려면 학습·평가·운영 결과를 다음 개선 작업에 연결하고, 검증된 모델만 서비스에 반영해야 한다. 현재 작업은 Colab 또는 외부 GPU 서버, Google Drive, Hugging Face, 로컬 평가 스크립트와 임시 서빙 환경에 나뉘어 있다. 이 과정에서 팀원이 설정과 결과를 직접 옮기고 기록하느라 시간이 들며, 실험 간 비교와 재현도 어려워진다. 따라서 이 설계는 도구를 추가하는 것 자체가 아니라, 반복 실험의 수작업을 줄이고 결과를 한 흐름으로 확인할 수 있는 LLMOps 파이프라인을 도입하는 것을 목표로 한다.</p>

현재 문제 | 작업에 미치는 영향 | 해결을 위해 도입하는 구성
-- | -- | --
학습 조건과 손실값이 학습 콘솔 출력에 흩어지고, 산출물 위치도 사람이 따로 기록함 | 세션 종료 뒤 조건을 잃거나 실험 결과를 다시 찾고 재현하기 어려움 | 코랩이나 외부 GPU 서버(RunPod·Modal 등) 어디서 학습하든 MLflow에 실행 식별자, 설정, 환경, 손실값과 모델 계보를 실시간 기록하고, 모델·데이터 산출물은 버전이 고정된 저장소에 보존
프롬프트를 바꿔도 결과와 프롬프트 버전의 연결이 명확하지 않음 | 어떤 프롬프트가 품질을 바꿨는지 비교하기 어렵고 운영 문제의 원인을 찾기 어려움 | Git에서 프롬프트 원본과 변경 이력을 관리하고, 현재 LangGraph·LangChain에 자동 통합된 LangSmith 실행 추적에 프롬프트 버전과 공통 실행 식별자를 태그로 연결
생성·채점·요약 결과가 로컬 JSONL과 수동 관리에 의존함 | 결과 파일을 찾고 정리·공유하는 반복 작업이 생기며 실행 간 비교가 번거로움 | 기존 평가 하네스를 유지하면서 MLflow에 실행 지표를, S3에 JSONL·보고서를 자동 보관하고 공통 실행 식별자로 연결
학습 환경(코랩·GPU 서버), Hugging Face, 로컬 스크립트, ngrok 사이에서 사람이 단계마다 자료와 설정을 전달함 | 반복 작업 시간이 늘고 설정 누락·잘못된 버전 선택 가능성이 커짐 | 노트북이나 학습 스크립트에서 설정 선택과 학습·평가를 시작하고, 실행 식별자와 다음 단계 입력을 자동 전달
검증된 모델을 승인부터 운영 반영까지 이어 주는 파이프라인이 없음 | 후보 모델의 운영 반영 여부와 롤백 경로가 불명확함 | 통계적 품질 검정·사람 승인 후 모델 버전을 명시적으로 승격하고, FastAPI와 분리된 RunPod GPU 추론으로 배포·롤백


<h3>4.6 승인 및 운영 배포</h3>
<p>평가 보고서가 생성되면 담당자가 승인 또는 반려한다. 승인 조건은 다음을 모두 만족해야 한다.</p>
<ol>
<li>
<p><strong>요청 및 형식 준수</strong>: 요청 난이도·카테고리 일치율 100%, 제목 30자 / 지문 2048자 / 선택 근거 100자 제한 및 JSON 스키마 충족.</p>
</li>
<li>
<p><strong>공개 예시 및 실행 제약</strong>: 공개 예시 1~3개 충족, 4개 언어별 실행 제한 및 입출력 제약조건 형식 적합.</p>
</li>
<li>
<p><strong>코드 및 정합성 검증</strong>: 공개 예시 정답 일치 및 정답 코드·테스트케이스의 Judge0 실행 통과 (컴파일 및 런타임 오류 0건).</p>
</li>
<li>
<p><strong>출력 안전성</strong>: <code>&lt;think&gt;</code> 노출 0건, 문장 잘림 0건, JSON 파싱 실패 0건.</p>
</li>
<li>
<p><strong>표절 방지</strong>: 참고 문제와의 지문 중복률 50% 미만.</p>
</li>
<li>
<p><strong>통계적 비열등성 검정</strong>:</p>
<ul>
<li>
<p>상용 Gemini API 기준선 대비 72건 골든셋 3회 반복 측정의 문항별 짝지어진 차이 분포($\Delta = P_{model} - P_{base}$)를 계산한다.</p>
</li>
<li>
<p>단측 95% 신뢰구간 하한($L_{95\%}$)이 비열등성 허용 한계인 <strong>5.0%p를 초과</strong>해야 승인 가능하다.</p>
<p>$$<br>
\text{품질 판정식}: L_{95\%}(P_{model} - P_{base}) &gt; -5.0\%p<br>
$$</p>
</li>
</ul>
</li>
<li>
<p><strong>하드웨어 사이징 및 지연 시간 적정성</strong>:</p>
<ul>
<li>지정된 GPU 프로필 메모리 대비 15% 이상의 안전 마진을 확보해야 한다.</li>
<li>동시 요청 4건 기준 p95 지연 시간이 60초 이내여야 한다.</li>
</ul>
</li>
<li>
<p><strong>사람 승인</strong>: 담당자가 평가 비교표와 대표 샘플을 확인하고 서명 기록을 남긴다.</p>
</li>
</ol>
<p>승인된 모델은 MLflow Model Registry에 학습 계보와 함께 등록하고, 운영 대기 릴리스 설정인 SSM Parameter Store에 불변 모델 버전 식별자·체크섬·GPU 프로필을 기록한다. 승인 시점에는 RunPod 운영 Pod를 기동하거나 즉시 모델을 전환하지 않으며, 실제 배포는 다음 01:00 KST 배치 스케줄러가 시작할 때 수행한다.</p>
<h3>4.7 2차 배포 운영 승격 흐름</h3>
<ol>
<li>모델 후보가 고정 평가셋과 통계적 비열등성 검정을 통과한다.</li>
<li>릴리스 manifest에 모델 버전, 기반 모델 리비전, 어댑터 정보, vLLM 설정, 검증된 GPU 프로필, 체크섬, 평가 실행 식별자를 기록한다.</li>
<li>외부 GPU 서버 또는 코랩에서 학습 완료 이벤트가 정확한 어댑터 리비전과 실행 식별자를 전달해 평가 GitHub Actions 워크플로를 자동 시작한다.</li>
<li>어댑터 산출물을 Hugging Face 비공개 저장소에서 검증하여 S3 불변 경로에 복사한다. Actions는 OIDC로 AWS 임시 자격 증명을 발급받는다.</li>
<li>Actions가 manifest의 GPU 프로필과 일치하는 평가용 RunPod 온디맨드 GPU Pod를 기동하고(또는 초기 무료 크레딧 활용 시 Modal 엔드포인트 사용), 네트워크 볼륨에 캐싱된 베이스 모델 위에 신규 LoRA 어댑터를 동적 마운트하여 vLLM을 실행한다. 헬스체크 통과 후 <code>evals.generate</code> → <code>evals.score</code> → <code>evals.summarize</code>를 실행하고 결과를 MLflow, S3, LangSmith에 연결한 뒤, 해당 GPU Pod를 즉시 완전 종료한다. 동시에 디스코드 채널로 평가 요약 알림을 발송하여 팀원들에게 검토를 요청한다.</li>
<li>평가 보고서가 생성되면 AI 팀원이 비교표와 샘플을 검토하고 수동 승인을 진행한다.</li>
<li>승인 시 GitHub Actions는 승인된 불변 모델 manifest의 S3 경로를 SSM Parameter Store의 운영 대기 값으로 등록하고 종료한다.</li>
<li>매일 01:00 EventBridge Scheduler가 ECS 생성 배치 작업을 시작한다. ECS 작업은 승인 manifest를 읽고 운영 Pod를 시작하며, 품절 시 네트워크 볼륨이 위치한 동일 데이터센터 내 대체 GPU 기종 풀로 최대 3회 재시도하고, 실패 시 Modal 엔드포인트로 우회한다. 헬스체크 통과 후 <code>python -m src.batch generate</code>를 실행하고 생성 결과는 AI DB 버퍼에 저장한 뒤 Pod를 즉시 중지한다. (01:20까지 추론 환경 확보 실패 시 디스코드 긴급 알림 및 01:30 비상 Gemini 폴백 수행)</li>
<li>매일 03:00 EventBridge Scheduler가 별도 ECS 작업으로 <code>python -m src.batch send</code>를 실행해 AI DB 버퍼를 Spring으로 전송한다. 이 작업은 GPU 없이 수행된다.</li>
<li>기준을 벗어나면 배치 실행 설정에서 사용할 모델 버전을 이전 승인 버전으로 되돌린다.</li>
</ol>
<hr>
<h2>5. 실험 기록 스키마</h2>
<p>모든 실행은 공통 <code>run manifest</code>를 생성한다.</p>
<pre><code class="language-json">{
  &quot;run_id&quot;: &quot;exp-2026-10-15-a1b2c3&quot;,
  &quot;run_type&quot;: &quot;evaluation&quot;,
  &quot;created_at&quot;: &quot;2026-10-15T10:30:00+09:00&quot;,
  &quot;git_commit&quot;: &quot;a1b2c3d&quot;,
  &quot;provider&quot;: &quot;vllm&quot;,
  &quot;base_model&quot;: {&quot;name&quot;: &quot;Qwen/Qwen2.5-14B-Instruct&quot;, &quot;revision&quot;: &quot;immutable-rev-1&quot;},
  &quot;adapter_artifact&quot;: {&quot;uri&quot;: &quot;s3://cosmos-mlops/models/algo-v2/...&quot;, &quot;sha256&quot;: &quot;e3b0c44...&quot;},
  &quot;dataset&quot;: {&quot;version&quot;: &quot;problem-eval-v3&quot;, &quot;sha256&quot;: &quot;4f53cda...&quot;},
  &quot;prompt&quot;: {&quot;version&quot;: &quot;generate_problem/v10&quot;, &quot;git_commit&quot;: &quot;a1b2c3d&quot;, &quot;rendered_sha256&quot;: &quot;9b12a6f...&quot;},
  &quot;hardware_profile&quot;: {
    &quot;tested_gpu&quot;: &quot;NVIDIA RTX 4090 (24GB)&quot;,
    &quot;peak_vram_gb&quot;: 17.8,
    &quot;kv_cache_headroom_percent&quot;: 34.2,
    &quot;recommended_profile&quot;: &quot;gpu-24gb&quot;
  },
  &quot;metrics&quot;: {
    &quot;format_pass_rate&quot;: 1.0,
    &quot;mean_pass_rate&quot;: 0.915,
    &quot;paired_diff_vs_baseline&quot;: -0.013,
    &quot;one_sided_95_ci_lower&quot;: -0.038,
    &quot;schema_error_count&quot;: 0,
    &quot;p95_latency_sec&quot;: 48.2
  },
  &quot;status&quot;: &quot;completed&quot;
}
</code></pre>
<hr>
<h2>6. 구현 순서</h2>
<h3>1단계: 기록 누락 제거 및 기반 환경 구성</h3>
<ul>
<li>프롬프트, 데이터셋, 평가 코드의 위치와 명명 규칙을 정한다.</li>
<li><code>run manifest</code> 스키마와 JSONL 평가 결과 스키마를 정한다.</li>
<li>기존 운영 공인 ALB의 호스트 라우팅(<code>mlflow.도메인</code>)과 기존 RDS 내부의 분리된 논리 데이터베이스(<code>mlflow</code>)를 재사용하여 추가 고정비 없이 ECS Fargate에 MLflow Tracking 서버를 배포하고, 외부 GPU 서버(RunPod·Modal) 및 Colab의 Secret 환경 변수에 기본 인증 접속 정보를 등록한다.</li>
<li>GPU 서버 학습 스크립트 또는 코랩 노트북 시작 시 실행 식별자를 만들고 학습 조건·손실값을 MLflow에 실시간 기록하며 체크포인트를 Hugging Face 비공개 저장소에 올린다.</li>
<li>1차 배포의 Gemini API로 고정 평가셋을 3회 반복 실행하여 비열등성 판정의 기준선 데이터를 보관한다.</li>
</ul>
<h3>2단계: 실험 추적 및 네트워크 볼륨 캐싱 구축</h3>
<ul>
<li>RunPod 네트워크 볼륨을 생성하고 주요 후보 베이스 모델 가중치를 사전 캐싱한다.</li>
<li>현재 LangChain·LangGraph에 자동 통합되어 있는 <strong>LangSmith</strong> 추적을 그대로 유지하면서, 실행 시 공통 <code>run_id</code>와 <code>prompt_version</code> 태그가 함께 기록되도록 연결한다.</li>
<li>S3 버킷을 구성하고 GitHub Actions OIDC 연동을 통해 Hugging Face 후보 모델을 불변 S3 경로로 안전하게 복사하는 워크플로를 생성한다.</li>
<li>MLflow에 요약 지표와 VRAM 및 지연 시간 등 하드웨어 프로파일링 메타데이터를 통합 기록한다.</li>
</ul>
<h3>3단계: 자동 평가 하네스 및 품질 게이트 구현</h3>
<ul>
<li>GitHub Actions 기반 평가 워크플로를 구현하여 Modal 무료 크레딧 엔드포인트 및 RunPod 온디맨드 GPU Pod(네트워크 볼륨 마운트 + 자가 종료 타이머 내장)와 연동한다. 평가 트리거 시 후보 모델 및 LoRA 어댑터 사양에 맞춰 vLLM을 새로 기동하고, 평가 완료 즉시 Pod를 완전 종료한다.</li>
<li>72건 골든셋 3회 반복 실행 후 문항별 짝지어진 차이 기반 단측 95% 신뢰구간 산출 스크립트를 구현한다.</li>
<li>GitHub PR 코멘트에 통계 검정표, 피크 VRAM과 지연 시간 실측치, 추천 GPU 프로필을 자동 게시하고, 디스코드 채널로 평가 요약 알림을 발송하도록 구성한다.</li>
</ul>
<h3>4단계: 승인 모델 운영 배치 연동 및 비상 대응 구현</h3>
<ul>
<li>EventBridge Scheduler를 <code>Asia/Seoul</code> 시간대로 01:00 생성과 03:00 전송으로 분리 등록한다.</li>
<li>ECS 생성 배치 작업 오케스트레이터를 작성하여 RunPod 운영 Pod 기동(자가 종료 타이머 포함), 헬스체크, 기존 생성 CLI 실행, 생성 완료 후 Pod 즉시 중지 흐름을 구현한다.</li>
<li>운영 Pod 품절 시 동일 데이터센터 내 대체 GPU 기종 3회 재시도, Modal 백업 엔드포인트 우회, 디스코드 긴급 알람, 비상 Gemini 폴백 플래그를 구현하여 03:00 Spring 전송 마감 전 재고 보충을 보장한다.</li>
<li>03:00 전송 배치에서 기존 <code>python -m src.batch send</code>를 실행하여 GPU 없이 Spring API로 안전하게 전송한다.</li>
</ul>
<hr>
<h2>7. 보안과 운영 원칙</h2>
<ul>
<li><strong>자격 증명 분리</strong>: 외부 GPU 서버(RunPod·Modal), Colab, GitHub Actions의 자격 증명은 각 플랫폼의 비밀 저장소에서 주입하며 Git이나 콘솔 출력에 남기지 않는다. 학습 환경의 비밀 저장소에는 Hugging Face 토큰, GitHub App 토큰, MLflow 기본 인증 정보만 두며 AWS 자격 증명은 절대 두지 않는다. AWS 업로드는 GitHub Actions의 OIDC 임시 자격 증명으로 수행한다.</li>
<li><strong>MLflow 공인 통신 보안</strong>: 인터넷을 경유하는 외부 GPU 서버·Colab과 MLflow 간의 통신은 ACM 발급 정식 HTTPS 인증서와 기본 인증을 통해 보호한다.</li>
<li><strong>불변 저장소 원칙</strong>: S3 모델 가중치, 데이터셋, 평가 결과 JSONL은 버전 고정 경로에 불변으로 저장하며 덮어쓰기를 금지한다.</li>
<li><strong>컴퓨팅 및 네트워크 격리</strong>: 학습용 GPU 서버 및 vLLM 추론 환경은 운영 ECS Fargate와 분리한다. RunPod 엔드포인트는 내부 시크릿 토큰을 통해 허가된 ECS 작업에서만 호출하도록 통제한다.</li>
</ul>
<hr>
<h2>8. 결론 및 요약</h2>
<p>본 설계안은 기존의 상시 GPU 운영 방식에서 탈피하여, <strong>초기에는 Modal 무료 크레딧을 우선 소진하고 정기 운영 시에는 새벽 01:00 생성 배치에만 RunPod 온디맨드 GPU Pod를 켜고 즉시 중지하며, 주간 온디맨드 요청은 Gemini API로 처리</strong>하는 현실적인 비용 최적화 아키텍처를 제시한다.</p>
<p>또한 <strong>코랩 A100(40GB) 메모리 한계를 넘어서는 대형 모델도 외부 고사양 GPU 서버(RunPod H200·A100 80GB, Modal B200 등)에서 학습하면서 공인 HTTPS 기반 MLflow 서버로 손실값과 파라미터를 실시간 기록</strong>할 수 있게 지원하며, 기존 코드에 자동 통합된 <strong>LangSmith를 그대로 유지</strong>하여 AI 팀의 도구 전환 부담을 없앤다. 평가 및 배치 환경에서는 <strong>네트워크 볼륨 베이스 모델 캐싱과 동적 LoRA 마운트</strong>를 통해 온디맨드 GPU Pod의 기동 시간을 1분대로 단축하고, <strong>컨테이너 자가 종료 타이머</strong>와 <strong>동일 데이터센터 내 대체 GPU 기종 재시도 $\rightarrow$ Modal 우회 $\rightarrow$ 비상 Gemini 폴백의 3중 가용성 체계</strong>를 통해 인프라 비용 절감과 모델 품질 검증을 동시에 달성한다.</p>
<!-- notionvc: 0634d688-bd54-44ed-991f-9a92a4f4c613 -->## 1. 목표

알고리즘 문제 생성 모델을 지속적으로 고도화하려면 학습·평가·운영 결과를 다음 개선 작업에 연결하고, 검증된 모델만 서비스에 반영해야 한다. 현재 작업은 Colab 또는 외부 GPU 서버, Google Drive, Hugging Face, 로컬 평가 스크립트와 임시 서빙 환경에 나뉘어 있다. 이 과정에서 팀원이 설정과 결과를 직접 옮기고 기록하느라 시간이 들며, 실험 간 비교와 재현도 어려워진다. 따라서 이 설계는 도구를 추가하는 것 자체가 아니라, 반복 실험의 수작업을 줄이고 결과를 한 흐름으로 확인할 수 있는 LLMOps 파이프라인을 도입하는 것을 목표로 한다.

| 현재 문제 | 작업에 미치는 영향 | 해결을 위해 도입하는 구성 |
| --- | --- | --- |
| 학습 조건과 손실값이 학습 콘솔 출력에 흩어지고, 산출물 위치도 사람이 따로 기록함 | 세션 종료 뒤 조건을 잃거나 실험 결과를 다시 찾고 재현하기 어려움 | 코랩이나 외부 GPU 서버(RunPod·Modal 등) 어디서 학습하든 MLflow에 실행 식별자, 설정, 환경, 손실값과 모델 계보를 실시간 기록하고, 모델·데이터 산출물은 버전이 고정된 저장소에 보존 |
| 프롬프트를 바꿔도 결과와 프롬프트 버전의 연결이 명확하지 않음 | 어떤 프롬프트가 품질을 바꿨는지 비교하기 어렵고 운영 문제의 원인을 찾기 어려움 | Git에서 프롬프트 원본과 변경 이력을 관리하고, 현재 LangGraph·LangChain에 자동 통합된 LangSmith 실행 추적에 프롬프트 버전과 공통 실행 식별자를 태그로 연결 |
| 생성·채점·요약 결과가 로컬 JSONL과 수동 관리에 의존함 | 결과 파일을 찾고 정리·공유하는 반복 작업이 생기며 실행 간 비교가 번거로움 | 기존 평가 하네스를 유지하면서 MLflow에 실행 지표를, S3에 JSONL·보고서를 자동 보관하고 공통 실행 식별자로 연결 |
| 학습 환경(코랩·GPU 서버), Hugging Face, 로컬 스크립트, ngrok 사이에서 사람이 단계마다 자료와 설정을 전달함 | 반복 작업 시간이 늘고 설정 누락·잘못된 버전 선택 가능성이 커짐 | 노트북이나 학습 스크립트에서 설정 선택과 학습·평가를 시작하고, 실행 식별자와 다음 단계 입력을 자동 전달 |
| 검증된 모델을 승인부터 운영 반영까지 이어 주는 파이프라인이 없음 | 후보 모델의 운영 반영 여부와 롤백 경로가 불명확함 | 통계적 품질 검정·사람 승인 후 모델 버전을 명시적으로 승격하고, FastAPI와 분리된 RunPod GPU 추론으로 배포·롤백 |

도입 후에는 AI 팀원이 같은 설정을 다시 입력하거나 파일을 수동 복사하지 않고, 코랩이나 외부 GPU 서버에서 학습과 평가를 시작해 결과를 한곳에서 확인할 수 있어야 한다. 1차 배포는 Gemini API를 유지한다. 2차 배포부터 새벽 01:00~03:00 문제 재고 생성 배치에는 승인된 학습 모델을 RunPod에서 사용하고, DB 재고가 기준 이하로 떨어졌을 때 실행하는 온디맨드 문제 생성에는 Gemini API를 사용한다. 모델 학습은 모델 크기에 따라 코랩 A100(40GB) 또는 고사양 외부 GPU 서버(RunPod H200·A100 80GB, Modal B200 등)에서 수행하며, 추론과 학습 모두 FastAPI 컴퓨팅과 분리한다.

### 사용성과 성공 기준

이 파이프라인은 기록을 남기기 위한 관리 도구에 그치지 않는다. AI 팀원이 반복 작업에 쓰는 시간과 수동 정리 작업을 줄이고, 익숙한 학습 환경(코랩 노트북 또는 GPU 서버 스크립트)과 평가 화면에서 적은 조작으로 학습·평가를 시작하고 결과를 확인할 수 있어야 한다. 자동화가 팀원의 기존 작업보다 번거롭다면 도입 목표를 달성한 것으로 보지 않는다.

- 시작은 버전 관리된 학습 노트북 또는 학습 스크립트에서 데이터셋·설정·기반 모델을 선택하고 실행하는 흐름으로 제공한다. 별도 콘솔을 여러 개 오가거나 직접 명령어를 조합하지 않아도 되게 한다.
- 실행 식별자, 학습 조건, 코드·프롬프트·데이터셋·모델 버전은 자동으로 생성·연결한다. 팀원이 값을 복사해 문서나 JSONL에 다시 입력하지 않게 한다.
- 평가 생성·채점·요약은 한 번의 실행으로 이어지고, 중단된 작업은 이어서 실행할 수 있게 한다. 완료 화면에서 비교 결과, 실패 사례, LangSmith 추적, MLflow 실행, S3 산출물로 바로 이동할 수 있게 한다.
- 같은 설정의 반복 실행은 저장된 설정을 선택해 재실행하고, 모든 결과는 고정된 버전과 연결해 재현할 수 있게 한다.
- 도입 전 최근 실험의 작업자 직접 투입 시간과 수동 단계 수를 측정한다. 초기 목표는 반복 실험의 직접 투입 시간을 50% 이상 줄이고, 메타데이터·파일 연결의 수동 입력을 없애는 것이다. 첫 10회 실행 후 실제 변화와 사용 불편을 확인해 목표와 화면 흐름을 조정한다.
- 사용성 목표는 AI 팀원이 별도 인프라 지식 없이 코랩 또는 GPU 서버에서 평가까지 완료하고, 만족도를 간단한 설문으로 확인하는 것이다. 평가 실행의 90% 이상이 메타데이터 누락 없이 기록되는지도 운영 수용 기준으로 둔다.

---

## 2. 현재 확인된 구조와 전제

- 학습 데이터는 공개 원천 데이터를 전처리한 뒤 Gemini로 한국어 번역하고, 번역 결과를 JSONL로 구성해 Hugging Face에 올린 후 모델 학습에 사용하는 흐름으로 파악했다. 번역 코드·프롬프트·검수 방식과 현재 데이터셋 저장소 구성은 AI 팀에 확인이 필요하다.
- 학습 연산 환경은 모델 크기에 따라 유연하게 선택한다. 코랩 A100은 VRAM이 40GB로 제한되어 있어 대형 모델이 메모리에 올라가지 않을 수 있으므로, 40GB 이내로 학습 가능한 실험은 코랩 A100을 활용하고 40GB를 초과하는 대형 모델 학습은 RunPod(H200 141GB, A100 80GB 등)이나 Modal(B200 등)의 외부 GPU 서버에서 진행할 수 있도록 열어 둔다.
- 모델 패키징은 어댑터 동적 마운트를 기본으로 하되, 병합·양자화가 필요한 경우 GPU 서버 또는 코랩에서 수행 후 Hugging Face 비공개 저장소에 올리는 방식이다.
- 평가는 vLLM 서빙과 로컬 생성·점수화·요약 스크립트 및 실제 문제 생성 그래프를 사용한다.
- 평가 하네스 PR은 `evals.generate` → `evals.score` → `evals.summarize` 3단계다. `requests_v1.jsonl`의 고정 72건으로 `generate_problem`만 모델별 생성하고, 결과를 저장한 뒤 운영 그래프의 정적·의미 검증을 재생한다. 결과 JSONL은 요청별 덧붙이기 방식이라 중단 후 재개할 수 있고, 비교표에는 모델별·요청별 결과, 폐기 사유, 다양성 지표를 담는다. [평가 하네스 PR #75](https://github.com/100-hours-a-week/KTB4-9th-AI/pull/75)
- 현재 하네스는 LangChain·LangGraph와 자동 통합된 **LangSmith**에 생성·채점 추적을 보내며, 평가 점수 계산과 최종 비교표는 `evals/` 코드가 담당한다. 결과 파일은 로컬 `evals/results/<label>/`에 생성되고 Git에는 올리지 않는다. 본 설계에서는 AI 팀의 기존 작업 흐름과 자동 통합 이점을 그대로 살려 **LangSmith를 기본 추적 도구로 유지**하고, 점수 계산은 하네스가, 실험·평가 요약 지표와 학습 손실값 기록은 MLflow가 담당하도록 역할을 분담한다.
- 최근 프롬프트 버전은 `v9`에서 `v10`으로 개정되었으며, 입출력 예시 스키마 순서를 `input → description(필수) → output`으로 재배치하고 `problem_examples`를 제약조건 뒤로 이동하여 Gemini 72건 재측정을 완료했다.
- 문제 생성 그래프 흐름은 모순 검사를 정답 코드 생성 앞단으로 당겨(`check_duplicate → check_contradiction → generate_ref_code → semantic_validate`), 지문 모순 발생 시 불필요한 코드 생성 API 호출을 조기 차단하도록 개선되었다.
- AI 팀은 성능 기준선 확인을 위해 `Qwen3.5-35B`(Modal)와 파인튜닝 없는 `Qwen3.5-122B`(RunPod)의 제로샷 실질 통과율을 시험 측정했다. 122B는 품질 상한선 확인용이며, 실제 운영 배치는 단일 GPU(24GB/48GB/80GB)로 감당 가능한 14B~35B 양자화 LoRA 모델로 수렴하여 검토한다.
- PR은 Judge0 실행에 메모리 제한이 전달되지 않고 `static_validate`도 실행 제한 값의 범위를 확인하지 않는 문제를 기록했다. 이를 보완하기 전에는 기존 그래프 통과율만으로 운영 승격을 승인하지 않고, 실행 제한 정상 여부를 별도 필수 품질 게이트로 둔다.
- 평가 기준은 요청 일치, 출력 규칙, 제약조건 형식, 참고 문제 중복, 잘림, `<think>` 노출 등을 포함한다.
- 저장소의 운영 AI는 FastAPI와 LangGraph 기반이며, 현재 LLM 호출부는 Gemini API를 사용한다.
- AI 코드에는 `LLMConfig`의 `model_version`, `prompt_version` 필드와 각 노드의 프롬프트 버전 상수가 이미 있으며, 그래프 상태도 `node_models`로 노드별 모델 설정을 모은다. 확인한 `generate_problem` 경로는 `model_version`을 채우지 않고 프롬프트는 파이썬 상수에 들어 있다. 실행 식별자·렌더링된 프롬프트 해시·예시 입력·평가 지표를 실험 추적 저장소에 남기는 흐름은 아직 연결되어 있지 않다.
- 운영은 작은 단일 EC2에서 이뤄진다. 이 인스턴스에 학습이나 vLLM 추론을 추가하지 않는다.
- 공유된 [2차 배포 설계](https://github.com/100-hours-a-week/KTB4-9th-wiki/wiki/2%EC%B0%A8-%EB%B0%B0%ED%8F%AC#%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B8%B0%EB%B0%98-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%99%95%EC%9E%A5-%EB%B0%8F-%EC%9A%B4%EC%98%81-%EC%9E%90%EB%8F%99%ED%99%94-%EC%84%A4%EA%B3%84)는 FastAPI를 ECS Fargate의 ARM64 1 vCPU / 2GB 태스크로 운영하고, AI 처리량에 따라 2~4개까지 확장한다. 문서에는 별도의 GPU 모델 추론 서비스가 정의되어 있지 않다.
- 2차 배포 CI/CD는 `feature/* → dev` 병합 시 기존 EC2 개발 환경에 배포하고, `dev → main` 병합 시 GitHub Actions OIDC로 ECS Fargate에 무중단 롤링 배포하는 구조다.

따라서 LLMOps는 **실험·평가 계층**, **모델 추론 계층**, **기존 FastAPI 그래프 계층**으로 나눈다. 학습된 모델은 평가와 승인 후 새벽 문제 재고 생성 배치에만 사용한다. DB 재고가 기준 이하일 때 발생하는 온디맨드 생성은 Gemini API로 분기한다. FastAPI는 Fargate에서 유지하고, 예약 배치용 GPU 추론 서버는 RunPod에 별도 배포한다. 요청 종류에 따라 모델 제공자를 명시적으로 선택한다.

---

## 3. 제안 아키텍처

### 3.0 전체 엔드투엔드 파이프라인 4대 핵심 흐름

COSMOS LLMOps 파이프라인은 고비용 GPU를 상시 켜두지 않고 비용을 최소화하면서도, 모델 학습-자동 평가-안전한 배치 운영-실시간 서비스 대응을 유기적으로 연결하기 위해 다음 4가지 핵심 흐름으로 동작한다.

```mermaid
flowchart TD
    subgraph Flow1 ["1. 학습 및 실험 추적 - AI 팀"]
        direction TB
        F1_Train["GPU 서버 또는 코랩 학습<br/>(RunPod · Modal · Colab A100)"]
        F1_MLflow["MLflow 대시보드 - AWS ECS"]
        F1_HF["Hugging Face 비공개 저장소"]
        F1_GA["GitHub Actions 실행"]

        F1_Train -->|실시간 손실값·파라미터 전송| F1_MLflow
        F1_Train -->|학습 완료 즉시 자동 업로드| F1_HF
        F1_HF -->|자동 출발 신호| F1_GA
    end

    subgraph Flow4 ["4. 주간 온디맨드 실시간 서비스 - FastAPI"]
        direction TB
        F4_Shortage["사용자 문제 풀이 중 DB 재고 부족 발생"]
        F4_FastAPI["FastAPI 웹 서비스"]
        F4_Gemini["상용 Gemini API"]

        F4_Shortage --> F4_FastAPI
        F4_FastAPI -->|GPU 켜지 않고 즉시 호출| F4_Gemini
    end

    subgraph Flow2 ["2. 자동 평가 및 품질 검정 - 인프라 CI"]
        direction TB
        F2_RunPod["RunPod 온디맨드 GPU 기동<br/>(네트워크 볼륨 베이스 모델 마운트)"]
        F2_vLLM["신규 LoRA 어댑터 얹어서 vLLM 1분 만에 실행"]
        F2_Eval["72건 골든셋 3회 반복 채점 (총 216회)"]
        F2_KillGPU["RunPod GPU 즉시 완전 종료 (비용 차단)"]
        F2_Save["결과 S3 · MLflow · LangSmith 기록"]
        F2_PR["GitHub PR 코멘트에 통계 검정표 게시"]
        F2_Discord["디스코드 채널로 평가 요약 알림 발송"]

        F2_RunPod --> F2_vLLM
        F2_vLLM --> F2_Eval
        F2_Eval --> F2_KillGPU
        F2_Eval --> F2_Save
        F2_Save --> F2_PR
        F2_Save --> F2_Discord
    end

    subgraph Flow3 ["3. 승인 및 새벽 배치 운영 - 인프라 CD 및 배치"]
        direction TB
        F3_Approve["담당자 디스코드 알림 확인 후 수동 승인"]
        F3_SSM["SSM Parameter Store에 운영 대기 버전 등록"]

        F3_CronGen["EventBridge Scheduler<br/>(매일 새벽 01:00)"]
        F3_ECSTask["ECS 생성 배치 작업 실행"]
        F3_RunPodProd["RunPod GPU 켜고 승인 모델 vLLM 기동"]
        F3_BatchGen["python -m src.batch generate 실행<br/>(DB 버퍼 저장)"]
        F3_KillProd["생성 완료 즉시 RunPod GPU 전원 종료!"]

        F3_CronSend["EventBridge Scheduler<br/>(매일 새벽 03:00)"]
        F3_BatchSend["python -m src.batch send 실행<br/>(GPU 없이 Spring 전송)"]

        F3_Approve --> F3_SSM
        F3_CronGen --> F3_ECSTask
        F3_ECSTask --> F3_RunPodProd
        F3_RunPodProd --> F3_BatchGen
        F3_BatchGen --> F3_KillProd

        F3_CronSend --> F3_BatchSend
    end

    F1_GA --> F2_RunPod
    F2_Discord --> F3_Approve
```

#### 4대 핵심 흐름 상세 설명

1. **1단계: 학습 및 실험 추적 - AI 팀 중심**
    - **유연한 학습 연산 환경과 실시간 메트릭 로깅**: 코랩 A100(40GB) 메모리에 올라가는 모델은 코랩에서, 40GB를 초과하는 대형 모델은 외부 고사양 GPU 서버(RunPod H200·A100 80GB, Modal B200 등)에서 학습한다. 어느 환경에서 학습하든 아웃바운드 인터넷만 연결되어 있으면 학습 루프가 돌 때마다 손실값과 하이퍼파라미터가 공인 ALB와 HTTPS 보안 인증을 거쳐 AWS ECS의 MLflow Tracking 서버로 실시간 전송된다. 팀원은 노션이나 스프레드시트에 수작업으로 적을 필요 없이 MLflow 웹 대시보드 그래프로 실험을 실시간 모니터링한다.
    - **가중치 업로드 및 자동 트리거**: 학습이 완료되면 생성된 신규 LoRA 어댑터 가중치가 Hugging Face 비공개 저장소로 자동 업로드된다. 업로드가 완료되면 웹훅 또는 워크플로 호출을 통해 GitHub Actions로 '학습 완료' 신호가 전달된다.
2. **2단계: 자동 평가 및 품질 검정 - 인프라 CI**
    - **초고속 온디맨드 vLLM 기동**: 신호를 수신한 GitHub Actions는 RunPod 온디맨드 GPU를 즉시 1대 기동한다. 이때 10GB~20GB의 무거운 베이스 모델은 미리 마운트된 RunPod 네트워크 볼륨에서 0초 만에 불러오고, 방금 업로드된 LoRA 어댑터만 즉시 얹어 단 1분 만에 vLLM 추론 서버를 띄운다.
    - **골든셋 3회 반복 검증**: 72건의 고정 골든셋 요청에 대해 3회 반복 생성(총 216회)을 실행하여 통계적 신뢰성을 확보한다.
    - **즉각적인 비용 차단**: 채점이 완료되는 즉시 RunPod 온디맨드 GPU 컨테이너를 완전 종료하여 불필요한 GPU 유휴 비용을 원천 차단한다.
    - **결과 영구 보관 및 다채널 알림**: 평가 결과 JSONL과 요약 메트릭은 S3와 MLflow에 영구 보관되고 세부 그래프 실행 추적은 LangSmith에 자동 기록되며, GitHub PR 코멘트에 비열등성 통계 검정표가 자동으로 등록된다. 동시에 엔지니어링 디스코드 채널로 평가 요약 알림(통과율, 비용, 성능 비교 링크)이 실시간 발송된다.
3. **3단계: 승인 및 새벽 배치 운영 - 인프라 CD 및 정기 배치**
    - **휴먼 인 더 루프 수동 승인**: 디스코드 알림과 PR 검정표를 검토한 운영 담당자가 승인 버튼을 클릭하면, AWS SSM Parameter Store에 '운영 대기 버전'으로 안전하게 등록된다.
    - **01:00 KST 문제 생성 배치**: 매일 새벽 01:00에 AWS EventBridge Scheduler가 ECS Fargate 일회성 태스크를 트리거한다. ECS 태스크는 RunPod GPU를 기동하고 승인된 모델 버전을 띄운 뒤, 기존 AI 팀원의 진입점 코드(`python -m src.batch generate`)를 실행하여 부족한 문제 재고를 AI DB 버퍼에 저장한다. 생성이 완료되는 즉시 RunPod GPU 전원을 끈다.
    - **03:00 KST 메인 서버 전송 배치**: 매일 새벽 03:00에 EventBridge Scheduler가 두 번째 ECS 태스크를 실행한다. 이 태스크는 GPU 없이 순수 CPU로 `python -m src.batch send`를 실행하여 버퍼에 적재된 문제들을 Spring 백엔드 API로 안전하게 전송한다.
4. **4단계: 주간 온디맨드 실시간 서비스 - FastAPI 웹 서비스**
    - **주간 실시간 트래픽 대응**: 낮 시간대 사용자가 문제를 풀다가 DB 재고가 순간적으로 부족해지는 상황이 발생하면, ECS Fargate에 상시 무중단으로 떠 있는 FastAPI 웹 서버가 즉시 요청을 수신한다.
    - **상용 API 즉시 호출**: 온디맨드 요청 시에는 지연 시간이 발생하는 무거운 GPU 서버를 띄우지 않고, 클라우드 상용 Gemini API를 즉시 호출하여 수초 내에 문제를 생성하고 사용자에게 끊김 없는 경험을 제공한다.

---

### 모델 자산 및 저장소 흐름

이 흐름은 AI 팀이 새 학습 모델을 만들고 운영에 올려도 되는지 판단하는 과정이다. 서비스에서 요청을 처리하는 흐름은 다음 3.1절에서 따로 설명한다.

```mermaid
flowchart TD
    SRC[공개 데이터] --> PREP[전처리·Gemini 한국어 번역·검사]
    PREP --> DATA[Hugging Face: 한국어 학습 데이터]
    CODE[GitHub: 코드·설정·프롬프트] --> TRAIN[GPU 서버 또는 코랩: 모델 학습]
    DATA --> TRAIN
    TRAIN -->|설정·손실값 실시간 기록| ML[MLflow: 학습·평가 기록]
    TRAIN -->|어댑터·완료 알림| HF[Hugging Face: 후보 모델]
    TRAIN -->|실행 식별자·모델 버전| ACTIONS[GitHub Actions: 자동 진행]
    ACTIONS -->|어댑터 불변 복사·검증| S3[S3: 버전 고정 저장]
    HF --> ACTIONS
    ACTIONS -->|모델 manifest·GPU 프로필| PROFILE[GPU 프로필 자동 선택]
    PROFILE --> EVALMODEL[RunPod 온디맨드 GPU Pod: 등급별 평가 인스턴스]
    VOL[(RunPod 네트워크 볼륨: 베이스 모델 캐싱)] -.->|즉시 마운트| EVALMODEL
    EVALMODEL --> EVAL[평가 하네스: 생성·채점·요약]
    ACTIONS --> EVAL
    EVAL -->|점수·실행 정보| ML
    EVAL -->|LangGraph 자동 실행 추적| LS[LangSmith: 실행 추적·관찰]
    EVAL -->|JSONL·보고서| S3
    EVAL -->|평가 완료 알림| DISCORD[디스코드: 평가 결과 알림]
    EVAL --> REVIEW{사람 승인?}
    REVIEW -->|반려| FIX[실패 원인 수정 후 재실험]
    REVIEW -->|승인| PROMOTE[GitHub Actions: 운영 대기 버전 등록]
    PROMOTE -->|승인 모델 버전·GPU 프로필 등록| RELEASE[운영 대기 릴리스 설정]
    SCHEDULE[EventBridge Scheduler: 매일 01:00 KST] --> ORCH[ECS 생성 배치 작업]
    ORCH -->|운영 Pod 기동·준비 확인| PROD[RunPod 온디맨드 GPU Pod: 배치용 추론]
    ORCH -->|동일 그래프 코드로 생성 실행| GEN[AI 배치 CLI: 생성 그래프·DB 버퍼 저장]
    SENDSCHEDULE[EventBridge Scheduler: 매일 03:00 KST] --> SENDTASK[ECS 전송 배치 작업]
    SENDTASK -->|미전송 버퍼 전송| SPRING[Spring API]
    RELEASE -->|승인된 모델·GPU 프로필| PROD
    S3 --> PROD
```

### 구성 요소

| 구성 | 책임 | 권장 저장 위치 |
| --- | --- | --- |
| 학습·평가 코드 | 전처리, 학습 노트북/스크립트, 생성기, 점수화 코드 | `KTB4-9th-AI` 저장소 또는 별도 `COSMOS-LLMOps` 저장소 |
| 프롬프트 | 템플릿 원본과 검토 이력 | Git 저장소를 원본으로 관리. 실행에는 `LLMConfig.prompt_version`과 Git 커밋·템플릿 해시 기록 |
| 데이터셋 | 공개 원본, 전처리 결과, Gemini 한국어 번역 학습 데이터, 고정 평가셋 | 한국어 번역 JSONL은 비공개 Hugging Face 저장소의 불변 리비전으로 학습 환경(GPU 서버 또는 코랩)에 전달하고 S3에도 기준 사본을 보관. 원본·학습·평가 버전을 분리 |
| 학습 실행 메타데이터 | 하이퍼파라미터, 환경, 손실값, 학습 산출물 경로 | MLflow Tracking. GPU 서버 및 코랩에서 HTTPS로 실시간 전송하며 학습 실행과 모델 계보를 기록 |
| 모델 산출물 | LoRA 어댑터, 병합 모델, 양자화 모델 | Hugging Face 비공개 저장소를 전달 경로로 사용하고 승인된 불변 버전을 S3에 복사해 운영 기준 저장소로 사용. MLflow Model Registry에는 모델 버전·학습 계보·승인 상태를 연결 |
| 프롬프트 버전 연결 | 프롬프트 버전, 변경 이력, 실행별 사용 버전 | 원본과 변경 이력은 Git에 두고, 실행 시 공통 `run_id`, `prompt_version`, Git 커밋을 LangSmith 메타데이터·태그와 MLflow 파라미터에 함께 기록 |
| 평가·운영 추적 | 고정 평가셋, 요청별 점수, 실제 그래프 실행 이력 | 기존 평가 하네스가 점수·비교표를 계산하고 MLflow가 요약 지표를 보관. LangSmith는 LangGraph·LangChain 실행을 자동 추적 |
| LangSmith 추적 | 그래프 실행 계층, 노드별 입력·출력, 모델·프롬프트 버전 태그, 실행 시간, 오류·재시도 | LangSmith. 현재 코드와 자동 통합되어 별도 설정 변경 없이 즉시 추적하며, 공통 `run_id`와 `prompt_version` 태그를 부여해 MLflow·S3 결과와 연결 |
| 평가 산출물 보관 | 대용량 오프라인 JSONL, 기준선 비교표, 릴리스 보고서 | S3에 실행별 불변 저장. MLflow에는 지표와 결과 경로를, LangSmith에는 공통 실행 식별자를 기록 |
| 운영 모델 지정 | 다음 배치에서 사용할 승인 모델과 버전 | SSM Parameter Store에 활성 릴리스 manifest의 S3 경로를 보관하고, manifest에서 모델 식별자·체크섬·GPU 프로필을 읽음. 최신 태그를 자동 배포하지 않음 |

Google Drive는 기존 노트북을 옮기는 동안 임시 전달 수단으로 남길 수 있지만, 기준 원본 저장소로 쓰지 않는다. 데이터와 모델의 유일한 사본이 개인 계정에만 남지 않게 S3에 보존한다. 코랩 또는 외부 GPU 서버는 학습 완료 산출물을 Hugging Face 비공개 저장소에 올리고, GitHub Actions가 Hugging Face 토큰과 AWS OIDC를 이용해 S3로 복사한다. 학습 환경에는 AWS 자격 증명을 두지 않는다.

현재 AI 코드베이스는 `LangGraph` 및 `LangChain` 기반으로 작성되어 있으며 **LangSmith**와 이미 자동 통합되어 있다. 따라서 새로운 추적 도구를 도입해 AI 팀원에게 마이그레이션 부담을 주지 않고 **기존 LangSmith를 그대로 유지**한다. 프롬프트 원본과 변경 이력은 Git을 기준으로 관리하되, 실행 시 `LLMConfig`의 `prompt_version`과 공통 `run_id`를 LangSmith 실행 태그 및 메타데이터에 자동 주입하여 어떤 프롬프트와 모델 버전에서 오류가 났는지 즉시 필터링할 수 있게 한다. 모델 가중치와 학습 손실값, 평가 요약 지표는 S3와 MLflow에서 관리하며, 평가 점수와 기준선 비교표는 기존 `evals/` 하네스가 계산한다. (추후 운영 트래픽 급증으로 LangSmith 무료 추적 한도를 초과할 경우에만 오픈소스 Langfuse 자체 호스팅 전환을 선택적으로 검토한다.)

**MLflow Tracking 서버 인프라 및 외부 GPU 서버·코랩 연동 보안 (기존 AWS 자원 공유로 고정비 절감)**:

- MLflow Tracking 서버는 ECS Fargate에 배포하되, AWS 상시 고정 비용이 추가 발생하지 않도록 **신규 ALB나 신규 RDS를 별도로 생성하지 않는다**.
- 기존 2차 배포 환경에 이미 운영 중인 기존 공인 ALB의 호스트 기반 라우팅 규칙(`mlflow.도메인`)과 ACM 발급 HTTPS 인증서를 그대로 공유하며, 실행 메타데이터는 **기존 RDS 내부에 논리 데이터베이스(`CREATE DATABASE mlflow`)만 분리**하여 저장하고 아티팩트는 S3에 둔다.
- MLflow 서버가 공인 HTTPS 도메인(`https://mlflow.도메인`)으로 열려 있으므로, **코랩 노트북뿐만 아니라 RunPod(H200·A100 80GB), Modal(B200) 등 외부 GPU 서버 어디서 학습하더라도 아웃바운드 인터넷만 연결되어 있으면 학습 중 손실값과 하이퍼파라미터를 실시간으로 MLflow에 저장할 수 있다**.
- 외부 GPU 서버나 코랩에서 접속할 때는 MLflow HTTP 기본 인증을 필수로 거치게 하며, 학습 환경에는 AWS 계정 자격 증명을 절대 두지 않고 오직 환경 변수(RunPod·Modal Secret 또는 Colab Secret)에 등록된 `MLFLOW_TRACKING_URI`, `MLFLOW_TRACKING_USERNAME`, `MLFLOW_TRACKING_PASSWORD` 3가지만을 통해 안전하게 메타데이터를 전송하도록 격리한다.
- Hugging Face에서 S3로 복사하는 대형 모델과 데이터셋은 MLflow 서버를 통과시키지 않고 경로와 체크섬만 실행 기록에 남긴다.

**평가용 온디맨드 vLLM 기동, 네트워크 볼륨 캐싱 및 자가 종료 타이머 설계**:

- AI 팀원이 새로운 모델이나 LoRA 어댑터를 제출할 때마다, 이전 환경의 간섭이나 메모리 누수를 방지하기 위해 **평가 시마다 독립된 RunPod 온디맨드 GPU Pod를 새로 기동하여 vLLM을 실행(`vllm serve`)하고 평가 완료 즉시 Pod를 완전 종료**한다.
- 하지만 vLLM을 매번 새로 띄울 때마다 10GB~20GB에 달하는 베이스 모델을 인터넷에서 다운로드하면 기동 시간이 10분 이상 지연된다.
- 따라서 RunPod의 **네트워크 볼륨**에 후보 베이스 모델들을 사전에 1회 동기화(캐싱)해 두고, 새로 뜨는 컨테이너에 이 볼륨을 즉시 마운트한다.
- 컨테이너 기동 시 `vllm serve <네트워크볼륨_베이스모델경로> --enable-lora --lora-modules algo-eval=<새로운LoRA경로>` 명령어로 별도 병합 패키징 작업 없이 즉시 vLLM을 실행함으로써, 인터넷 다운로드 없이 **1분 안팎으로 vLLM을 띄워 평가를 시작**할 수 있도록 최적화한다.
- **좀비 GPU 과금 방지용 자가 종료 안전장치**: 평가나 배치를 제어하는 GitHub Actions 러너 또는 ECS 태스크가 네트워크 오류 등으로 비정상 중단될 경우 GPU Pod가 방치되어 과금 폭탄이 발생할 수 있다. 이를 원천 차단하기 위해 컨테이너 시작 명령어에 최대 가동 시간 제한(`timeout 5400 vllm serve ...` 후 컨테이너 내부에서 RunPod 종료 API 자가 호출)을 내장하여, 외부 오케스트레이터가 죽더라도 최대 90분 뒤에는 무조건 GPU 전원이 스스로 꺼지도록 이중 안전장치를 둔다.

---

## 3.1 2차 배포 아키텍처와의 연결

현재 AI 코드의 새벽 배치는 FastAPI 프로세스 내부 APScheduler가 `Asia/Seoul` 시간대로 01:00 생성과 03:00 전송을 예약한다. `BATCH_ENABLED=true`이면 두 작업이 함께 등록된다. 새 설계에서는 이 인프로세스 스케줄러가 RunPod 기동 전에 생성 배치를 시작하지 않도록 ECS API 서비스의 `BATCH_ENABLED`를 끄고, 두 배치를 EventBridge Scheduler가 별도 ECS 작업으로 실행한다. 01:00 생성 작업은 `python -m src.batch generate` 진입점을 재사용하되 RunPod 운영 Pod 기동·준비 확인·종료를 감싸는 실행 래퍼를 둔다. 03:00 전송 작업은 `python -m src.batch send`를 그대로 실행하며 GPU가 필요 없다.

현재 생성 배치는 Spring에서 조합별 재고를 조회하고, AI DB의 미전송 버퍼 재고와 합산해 부족분을 계산한다. 일반 문제는 카테고리·난이도별 미풀이 재고가 목표치 3개가 되도록 생성하고, 데일리는 미전송 수량이 5개보다 적을 때 보충하며, 배틀도 별도 생성 단계로 처리한다. 만들어진 문제는 그래프 검증 후 AI DB에 미전송 상태로 저장된다. 03:00 전송 배치는 이 버퍼에서 데일리·배틀·일반 문제를 읽어 Spring API에 보내고 성공 건을 전송 완료로 표시한다. 두 진입점은 자문 락으로 중복 실행을 막는다. 따라서 GPU Pod는 생성 CLI가 끝나면 중지할 수 있고, 03:00 전송 시간까지 유지할 필요가 없다.

```mermaid
flowchart TD
    GH[GitHub Actions: OIDC] --> ECR[FastAPI 이미지: 커밋 태그]
    GH --> ECS[ECS Fargate: FastAPI 그래프]
    Spring[Spring Boot·DB 재고 확인] -->|재고 부족 요청| FastAPI[FastAPI: 온디맨드 그래프·Gemini]
    FastAPI -->|온디맨드 요청| Gemini[Gemini API]
    S3[S3: 승인된 모델 아티팩트] -->|배치 모델 동기화| Model
    Approve[사람 승인: 운영 대기 버전 등록] --> Release[운영 대기 릴리스 설정]
    Schedule[EventBridge Scheduler: 매일 01:00 KST] --> GenTask[ECS 생성 배치 작업: Pod 관리 + 기존 CLI]
    GenTask -->|운영 Pod 기동·준비 확인·추론 요청| Model[RunPod 온디맨드 GPU Pod: 승인 학습 모델]
    GenTask -->|그래프 실행·미전송 결과 저장| DB[AI 서비스 DB: 생성 버퍼]
    Release -->|승인 manifest 경로·GPU 프로필| Model
    SendSchedule[EventBridge Scheduler: 매일 03:00 KST] --> SendTask[ECS 전송 배치 작업: 기존 CLI]
    GenTask -->|생성 완료 후 Pod 중지| Model
    SendTask -->|미전송 결과 조회| DB
    SendTask -->|Spring API로 전송| Spring
    Model --> Metrics[RunPod 지표: 배치 추론·GPU]
    FastAPI --> CW[CloudWatch: 요청·지연·오류]
    GenTask -.->|동일 센터 대체 기종 실패 시 Modal 우회 후 비상 전환| Gemini
```

역할과 배포 경계는 다음과 같다.

| 경계 | 역할 | 배포 단위 | 모델 변경 시 동작 |
| --- | --- | --- | --- |
| FastAPI API 서비스 | 온디맨드 그래프 실행, 검증·재시도·폐기 처리 | 기존 AI 저장소의 애플리케이션 이미지 | 온디맨드 경로는 Gemini를 사용하고 배치 스케줄러는 끔 |
| 정기 생성 배치 | Spring 재고와 AI DB 버퍼를 확인해 부족분 생성 후 미전송 버퍼에 저장 | EventBridge가 시작하는 ECS 작업, 기존 `python -m src.batch generate` 진입점 재사용 | GPU 준비 확인 뒤 같은 생성 그래프를 실행하고 생성 완료 직후 RunPod Pod를 중지 |
| 정기 전송 배치 | 미전송 문제 버퍼를 조회해 Spring API로 전송 | EventBridge가 03:00에 시작하는 ECS 작업, 기존 `python -m src.batch send` 진입점 재사용 | GPU 없이 전송하며 자문 락으로 중복 전송을 방지 |
| 모델 추론 | 정기 문제 재고 생성 배치에 승인 학습 모델 제공 | 매일 시작·중지하는 RunPod 온디맨드 GPU Pod와 정확한 모델 버전·GPU 프로필 | 생성 작업 오케스트레이터가 Pod 기동을 확인하고, 품절 시 동일 데이터센터 내 대체 GPU 기종 풀 순차 시도 후 Modal 우회 |
| 모델 자산 | 가중치, 토크나이저, 추론 설정, 체크섬 보관 | 불변 S3 객체와 모델 레지스트리 항목 | 새 버전 경로 추가. 기존 버전 덮어쓰기 금지 |
| 평가·승격 | 기준선 비교, 실패 사례 보관, 승인 기록 | 평가 실행 및 운영 대기 릴리스 등록 | 사람 승인은 운영 대기 버전만 등록하고 실제 GPU 기동·배치 적용은 다음 01:00 KST 스케줄에서 수행 |

**새벽 01:00 RunPod GPU 품절 및 가용성 실패 시의 긴급 대응 정책**:

1. **동일 데이터센터 내 대체 GPU 기종 재시도 및 Modal 우회**: RunPod 네트워크 볼륨은 특정 데이터센터에 물리적으로 귀속되므로 타 리전에 Pod를 띄우면 베이스 모델 볼륨을 마운트할 수 없다. 따라서 EventBridge Scheduler가 트리거한 ECS 오케스트레이터는 매일 01:00 KST에 GPU 할당 실패(품절) 발생 시, 타 리전이 아니라 **네트워크 볼륨이 위치한 동일 데이터센터 내의 대체 GPU 기종 풀**(예: 4090 품절 시 $\rightarrow$ A5000 $\rightarrow$ L40S $\rightarrow$ A40 순)로 최대 3회(각 2분 간격) 순차 생성을 시도한다. 만약 해당 데이터센터의 가용 GPU가 모두 소진된 경우에는 즉시 2차 백업인 **Modal 서버리스 엔드포인트**로 우회하여 배치를 수행한다.
2. **긴급 운영 경보**: 동일 데이터센터 대체 기종 시도 및 Modal 우회에도 불구하고 01:20까지 추론 환경을 확보하지 못하면, ECS 작업은 즉시 CloudWatch 알람을 통해 운영 담당자의 디스코드 채널로 긴급 호출 경보를 발송한다.
3. **03:00 마감 전 비상 Gemini 대체 생성**: 03:00 Spring 전송 배치 전까지 서비스 재고 고갈(아침 사용자 장애)을 방지하기 위해, 사전에 합의된 '비상 Gemini 폴백 플래그'가 활성화되어 있는 경우에 한하여 01:30 시점에 즉시 상용 Gemini API를 사용해 당일 부족분 재고를 임시 보충하고 해당 사유와 비용 지표를 별도 태그로 기록한다.

---

## 3.2 기존 작업 방식과의 괴리 해소 및 AI 팀원 작업 가이드

인프라 파이프라인이 고도화되더라도 AI 팀원의 기존 핵심 로직(`src.batch` 배치 코드, `evals/` 평가 하네스, LangSmith 자동 추적)은 수정 없이 100% 재사용되며, 수작업으로 진행되던 서버 기동, 로그 복사, 스케줄링을 인프라가 대신 감싸서 자동화한다.

| 작업 영역 | 기존 수행 방식 | 개선된 방식 및 인프라 자동화 | AI 팀원이 실제로 수행할 작업 |
| --- | --- | --- | --- |
| **새벽 배치 작업** | FastAPI 웹 서버 내부 APScheduler가 01:00 생성과 03:00 전송을 프로세스 안에서 동시 실행 | 웹 서버 안정성 및 GPU 전원 제어를 위해 웹 내장 스케줄러를 끄고, AWS EventBridge Scheduler와 ECS 일회성 태스크로 분리 실행 | **코드 변경 없음**. 기존 `src.batch` 코드는 그대로 유지하며, 배포 설정에서 `BATCH_ENABLED=false`만 적용 |
| **모델 추론 분기** | 모든 문제 생성 요청을 상용 Gemini API로 단일 처리 | 새벽 정기 배치는 RunPod GPU 온디맨드 모델을 사용하고, 주간 실시간 재고 부족 온디맨드 요청은 Gemini API로 자동 분기 | `build_chat_model` 호출 시 요청 목적에 따라 새벽 배치 또는 온디맨드 제공자를 선택하는 기본 어댑터 분기 연동 |
| **학습 메트릭 기록** | 코랩이나 GPU 서버 콘솔에 출력되는 손실값과 스텝을 사람이 직접 복사해 노션이나 스프레드시트에 기록 | 코랩 및 외부 GPU 서버(RunPod·Modal 등) 어디서든 MLflow Tracking 서버로 손실값과 하이퍼파라미터가 실시간 전송되어 웹 대시보드 그래프로 자동 저장 | 학습 스크립트 또는 노트북 상단에 MLflow 초기화 코드 3~4줄 삽입(또는 Hugging Face Trainer의 `report_to="mlflow"` 설정) 및 환경 변수 1회 등록 |
| **그래프 실행 추적** | LangChain·LangGraph에 연결된 LangSmith로 실행 추적 확인 | **기존 LangSmith 그대로 유지**. 별도 도구 마이그레이션 없이 공통 `run_id`와 `prompt_version` 태그만 추가 연동 | 기존 LangSmith 환경 변수(`LANGCHAIN_TRACING_V2=true`) 그대로 사용 |
| **평가 및 배포** | 1번(학습) → 2번(병합/업로드) → 3번(vLLM+ngrok) 노트북을 순차 실행하고 로컬에서 ngrok 주소를 복사해 수동 채점 | Hugging Face에 신규 LoRA 어댑터 업로드 시, GitHub Actions가 RunPod GPU를 자동으로 띄워 72건 골든셋 채점 후 PR 리포트 게시 및 디스코드 알림 발송 | LoRA 어댑터 업로드 후 워크플로 트리거를 누르고, 디스코드 알림 링크나 PR 코멘트에 자동 생성된 통계 검정표를 검토한 뒤 승인 버튼 클릭 |

### AI 팀원 관점의 핵심 변경 상세

1. **FastAPI 내부 배치 분리의 배경과 조치**:
    - 웹 API 서버 안에서 대량의 문제 생성 그래프를 돌리면 사용자 요청 응답이 지연되거나 웹 서버 메모리 부족이 발생할 수 있다.
    - 특히 새벽에만 고비용 GPU를 켜고 끄는 인프라 수명주기 제어가 단일 웹 프로세스 내에서는 불가능하다.
    - 따라서 스케줄링 책임만 AWS EventBridge로 분리했을 뿐, 실제 실행되는 코드는 AI 팀원이 이미 작성한 `python -m src.batch generate` 및 `python -m src.batch send` 컨테이너 진입점을 그대로 실행한다.
2. **외부 GPU 서버(RunPod·Modal) 및 코랩 학습 스크립트 적용 코드 예시**:
    - 코랩 A100(40GB) 메모리에 올라가지 않는 대형 모델을 RunPod(H200·A100 80GB)이나 Modal(B200) 등 외부 GPU 서버에서 학습할 때도, MLflow 서버가 공인 HTTPS 도메인(`https://mlflow.도메인`)으로 열려 있으므로 **100% 동일한 방식으로 손실값과 파라미터가 실시간 저장**된다.
    - 직접 작성한 학습 루프는 물론, `Hugging Face Trainer`나 `TRL(SFTTrainer)`을 사용하는 경우에도 환경 변수 3개만 주입하면 `report_to="mlflow"` 옵션 하나로 모든 스텝별 손실값, 학습률, GPU 메모리 사용량이 자동 기록된다.
    
    ```python
    import mlflow
    import os
    
    # RunPod, Modal, Colab 어디서든 동일한 HTTPS 주소와 기본 인증 환경 변수 사용
    # os.environ["MLFLOW_TRACKING_URI"] = "<https://mlflow.도메인>"
    # os.environ["MLFLOW_TRACKING_USERNAME"] = "..."
    # os.environ["MLFLOW_TRACKING_PASSWORD"] = "..."
    mlflow.set_tracking_uri(os.environ["MLFLOW_TRACKING_URI"])
    mlflow.set_experiment("algo-problem-gen")
    
    with mlflow.start_run(run_name=f"qwen-lora-{experiment_tag}"):
        # 1) 직접 루프를 돌리는 경우: 하이퍼파라미터 및 스텝별 손실값 실시간 기록
        mlflow.log_params({"lr": learning_rate, "batch_size": batch_size, "lora_r": lora_r})
        # 학습 루프 내부: mlflow.log_metric("loss", loss.item(), step=step)
    
        # 2) Hugging Face Trainer / SFTTrainer 사용 시:
        # TrainingArguments(..., report_to="mlflow") 설정만으로 loss·파라미터 자동 전송
    ```
    
3. **평가 및 배포 수작업 해소**:
    - 기존에는 ngrok 세션 만료로 채점 중간에 연결이 끊겨 재시도하는 고통이 있었으나, 이제는 GitHub Actions가 네트워크 볼륨이 연결된 안정적인 RunPod 인스턴스를 온디맨드로 띄워 평가를 완결하고 자동 종료한다.
    - 팀원은 로컬 PC에 결과 JSONL을 파편화하여 보관할 필요 없이, S3·MLflow·LangSmith 링크가 달린 PR 코멘트 리포트만 확인하면 된다.

---

## 3.3 다중 추론 인프라 유연화 및 비용 최적화

### Modal 무료 크레딧 활용과 RunPod 온디맨드 전환 전략

AI 팀원들이 개발 및 초기 실험 단계에서 프로젝트 예산을 아끼기 위해 가입 시 제공되는 **Modal의 30달러 무료 크레딧**을 적극 활용하고 있다. 인프라 설계는 특정 단일 GPU 클라우드에 종속되지 않고, 이처럼 팀원이 확보한 무료 크레딧을 최대한 소진하면서도 장기적으로 가장 저렴한 온디맨드 인프라로 매끄럽게 이어지도록 유연하게 구성한다.

```mermaid
flowchart TD
    subgraph Client ["클라이언트 계층 (코드 수정 0%)"]
        EVAL_CLI["평가 하네스 (evals/)"]
        BATCH_CLI["새벽 생성 배치 (src.batch)"]
    end

    subgraph Router ["추론 공급자 추상화 계층"]
        ENV_ROUTER{"INFERENCE_PROVIDER<br/>환경 변수 분기"}
    end

    subgraph Providers ["GPU 추론 공급자"]
        direction TB
        subgraph P_Modal ["1단계: Modal 무료 크레딧 소진"]
            MODAL_EP["Modal 서버리스 엔드포인트<br/>(B200/A100, 30달러 무료 크레딧)"]
        end

        subgraph P_RunPod ["2단계: RunPod 상시 정기 배치 및 운영"]
            RUNPOD_EP["RunPod 온디맨드 GPU Pod<br/>(네트워크 볼륨 베이스 모델 + vLLM)"]
        end

        subgraph P_Gemini ["3단계: Gemini 긴급 장애 대응"]
            GEMINI_EP["상용 Gemini API (비상 폴백)"]
        end
    end

    EVAL_CLI --> ENV_ROUTER
    BATCH_CLI --> ENV_ROUTER

    ENV_ROUTER -->|modal 선택 시| MODAL_EP
    ENV_ROUTER -->|runpod 기본 운영 선택 시| RUNPOD_EP
    RUNPOD_EP -.->|동일 센터 대체 기종 3회 실패 시| MODAL_EP
    MODAL_EP -.->|크레딧 소진 및 실패 시| GEMINI_EP
```

#### 1. 추론 인터페이스의 표준화 (OpenAI 규격 호환)

- RunPod 위에서 구동되는 vLLM과 Modal의 서버리스 파이썬 서빙 함수는 모두 업계 표준인 **OpenAI 호환 엔드포인트(`POST /v1/chat/completions`)**를 제공한다.
- 따라서 기존 AI 팀원이 작성한 배치 코드(`src.batch`)와 평가 하네스(`evals/`)는 내부 로직 변경 없이, 환경 변수 `INFERENCE_BASE_URL`과 `INFERENCE_API_KEY`만 교체하면 뒷단의 물리적 인프라가 Modal이든 RunPod이든 100% 동일하게 동작한다.

#### 2. 비용 수명주기 2단계 실행 전략

1. **1단계: 무료 크레딧 우선 소진 (개발 및 초기 평가 하네스)**
    - 팀원이 보유한 Modal의 30달러 무료 크레딧을 최우선으로 활용한다.
    - GitHub Actions 평가 워크플로 실행 시 파라미터로 `inference_provider: modal`을 선택할 수 있으며, 이 경우 RunPod GPU를 띄우지 않고 팀원의 Modal 엔드포인트를 호출하여 초기 72건 골든셋 평가 비용을 0원으로 방어한다.
2. **2단계: RunPod 온디맨드 자동 전환 (무료 크레딧 소진 후 및 정기 새벽 배치)**
    - Modal 무료 크레딧이 모두 소진되거나, 매일 1시간 안팎 연속 실행되는 새벽 01:00 정기 생성 배치에는 시간당 단가가 가장 저렴한 RunPod 온디맨드 GPU Pod(네트워크 볼륨 베이스 모델 마운트)를 기동한다.
    - 단일 GPU 기준 RunPod의 시간당 비용이 Modal 대비 훨씬 저렴하므로, 상시 정기 운영 시점에는 RunPod을 기본 운영 추론 백엔드로 안착시킨다.

#### 3. 품절 대비 3중 가용성 폴백 체계

- **1순위 (기본 운영)**: 새벽 01:00 EventBridge Scheduler가 RunPod 온디맨드 Pod를 기동하고, 품절 시 네트워크 볼륨이 위치한 동일 데이터센터 내 대체 GPU 기종 풀을 순차 시도하여 배치 생성 수행.
- **2순위 (1차 폴백)**: 동일 데이터센터 내 가용 GPU가 모두 품절되어 3회 재시도에 실패할 경우, 백업으로 등록된 Modal 엔드포인트로 즉시 요청을 우회하여 배치 수행 시도.
- **3순위 (비상 최종 폴백)**: 01:30까지 두 클라우드 모두에서 연산 자원을 확보하지 못하면, 상용 Gemini API로 전환하여 03:00 Spring 서버 전송 마감 전 당일 부족분 재고를 긴급 보충.

---

## 4. 표준 실험 흐름

### 4.1 변경 준비

각 실험은 Git의 변경사항으로 시작한다. 프롬프트 원본과 변경 사유를 커밋하고, 고정 요청셋은 버전·해시로 식별한다. 실행 식별자는 자동 생성하며 예시는 `exp-2026-10-13-a1b2c3` 형식으로 한다.

현재 코드의 프롬프트 버전 상수(`generate_problem/v8` 등)는 유지하되 템플릿 원본을 별도 파일로 옮기는 것은 점진적으로 진행한다. 운영 코드와 평가 하네스 모두 Git 커밋 및 프롬프트 버전을 기록하고, 평가 실행 메타데이터에 템플릿 해시를 추가한다.

### 4.2 데이터 준비

공개 원천 데이터와 사용 조건을 등록하고, 재현 가능한 전처리·정제·분할을 수행한다. 학습용 텍스트는 Gemini로 한국어 번역하고, 번역 누락·빈 결과·JSONL 스키마 오류와 품질 검사를 통과한 결과만 데이터셋 버전으로 발행한다. 번역된 JSONL은 비공개 Hugging Face 데이터셋 저장소의 불변 리비전에 올리고, GitHub Actions가 그 리비전을 S3 기준 경로로 복사한다. GPU 서버 또는 코랩 학습 환경은 검증이 완료된 해당 리비전을 읽는다. 고정 평가 요청셋은 학습 데이터와 별도로 관리하며 학습에 섞지 않는다. 각 데이터셋 버전에 다음을 기록한다.

- 원천 데이터 출처와 사용 조건
- 전처리 코드 커밋 해시
- Gemini 모델 식별자·버전, 번역 프롬프트 버전·해시, 번역 설정과 실행 식별자
- 번역 전후 샘플 수, 실패·재시도 수, 자동 검사 통과율과 사람 검수 기록
- 샘플 수, 분할 비율, 중복·누락 검사 결과
- 파일 SHA-256 및 비식별화 검사 결과

### 4.3 학습 (외부 고사양 GPU 서버 또는 코랩 A100)

모델 크기와 VRAM 요구량에 따라 학습 연산 환경을 선택한다. 40GB 이내로 학습 가능한 모델은 코랩 A100(40GB)에서, 40GB를 초과하여 코랩 메모리에 올라가지 않는 대형 모델은 외부 GPU 서버(RunPod H200 141GB·A100 80GB, Modal B200 등)에서 버전 관리된 학습 스크립트 또는 노트북을 실행한다. 학습 데이터셋은 버전이 고정된 비공개 Hugging Face 데이터셋에서 내려받는다.

학습 시작 때 공인 HTTPS로 연결된 AWS ECS의 MLflow Tracking 서버에 실행을 만들고 실행 식별자와 데이터셋 버전을 지정한다. **GPU 서버와 코랩 어디서 학습하든 학습 조건(하이퍼파라미터)과 스텝별 손실값 이력은 HTTPS 기본 인증을 통해 MLflow 서버에 실시간으로 기록**되며, 어댑터 체크포인트는 Hugging Face 비공개 저장소로 주기적으로 보존한다. 학습 완료 시 스크립트가 최종 어댑터와 manifest를 Hugging Face에 불변 리비전으로 업로드한 뒤, 제한된 GitHub App 토큰으로 리비전과 실행 식별자를 전달해 GitHub Actions 워크플로를 자동 시작하고(외부 유료 GPU 서버에서 학습한 경우 업로드 직후 컨테이너를 자동 종료하여 과금을 차단) 평가 단계로 넘긴다.

- 기반 모델명 및 정확한 모델 리비전
- 학습 연산 환경(RunPod H200/A100 80GB, Modal B200, Colab A100 등) 및 GPU 사양
- 학습 데이터셋 버전 및 해시
- 에포크, 스텝, 배치 크기, 학습률, 옵티마이저, 시드
- QLoRA/LoRA 설정: rank, alpha, dropout, target modules, 양자화 설정
- 실시간 학습 로그와 손실값 이력, 어댑터 경로와 체크섬

### 4.4 어댑터 아티팩트 검증 및 선택적 패키징

LoRA 학습 산출물은 기반 모델 전체가 아니라 가벼운 어댑터 가중치다. 시간과 GPU 비용을 절약하기 위해 **기본 경로는 별도의 병합용 GPU 작업을 띄우지 않고, vLLM 실행 시 네트워크 볼륨의 기반 모델 위에 어댑터를 동적으로 마운트(`--enable-lora`)하는 방식**을 표준으로 사용한다.

- **기본 경로 (동적 LoRA 마운트)**: GitHub Actions가 Hugging Face에 업로드된 어댑터 가중치와 `adapter_config.json`을 검증한 뒤 S3 불변 경로로 즉시 복사하고 바로 평가 단계로 진입한다.
- **선택 경로 (전체 병합 및 양자화 패키징)**: 만약 어댑터를 기반 모델에 영구 병합한 뒤 AWQ 등 별도 전체 모델 양자화를 수행해야 하는 특수한 실험의 경우에만 선택적으로 RunPod 패키징 작업을 실행하여 결과 모델을 S3에 보존한다.

모델 manifest에는 `model_version`, 정확한 기반 모델 및 어댑터 리비전, 정밀도·양자화 방식, `max_context_length`, vLLM 추론 설정, 검증된 GPU 프로필, 최소 VRAM, 평가 실행 식별자, 체크섬을 기록한다. GPU 프로필은 `adapter_config.json`의 기반 모델 크기(14B, 32B/35B, 70B+ 등)로 초기 할당하되, 실제 평가 시 측정된 피크 VRAM과 동시성 조건을 바탕으로 최종 확정한다. (`gpu-24gb`, `gpu-48gb`, `gpu-80gb` 등)

### 4.5 평가

어댑터 검증 완료 후 GitHub Actions가 승인된 고정 요청셋과 평가 코드 커밋으로 평가 하네스를 자동 실행한다. 평가 빈도가 간헐적이며 모델 후보마다 크기와 구조가 달라질 수 있으므로, 상시 서버를 두지 않고 **평가할 때마다 독립된 RunPod 온디맨드 GPU Pod를 띄워 vLLM을 실행하고 평가 후 즉시 종료**(또는 무료 크레딧 소진 단계에서는 Modal 엔드포인트 호출)하는 격리 수명주기를 적용한다.

- **온디맨드 vLLM 기동 및 네트워크 볼륨 마운트**: 평가 트리거 시 워커 컨테이너를 새로 기동하고, 네트워크 볼륨에 사전 캐싱된 베이스 모델 경로와 대상 LoRA 어댑터를 인자로 전달해 vLLM 프로세스를 새로 실행한다. 베이스 모델 인터넷 재다운로드가 없으므로 1분 안팎으로 추론 준비를 완료한다.
- **반복 실행 및 하드웨어 실측**: 72건 골든셋에 대해 동일 조건 3회 반복 측정(총 216회 생성)을 수행하며, 동시에 `nvidia-smi` 및 vLLM 메트릭을 통해 피크 VRAM, KV 캐시 점유율, p95 지연 시간을 프로파일링한다.
- **완료 즉시 컨테이너 종료 및 자가 종료 타이머**: 채점 및 요약 데이터 저장이 완료되면 구동된 vLLM 컨테이너와 GPU Pod를 즉시 완전 종료한다. 또한 GitHub Actions 러너가 비정상 중단되더라도 좀비 GPU 과금이 발생하지 않도록 컨테이너 내부에 최대 가동 제한 타이머(`timeout 5400`)를 함께 적용한다.
- **디스코드 웹훅 평가 완료 알림**: 채점과 요약이 완료되는 즉시, GitHub Actions 워크플로가 디스코드 웹훅을 호출하여 모델 식별자, 평균 통과율, 기준선 대비 차이, 단측 95% 신뢰구간 통과 여부, GitHub PR 및 MLflow 대시보드 링크를 포함한 요약 카드를 운영 채널에 자동 전송한다.
- **아티팩트 및 추적 연동**: 평가 결과는 실행별 S3 경로와 MLflow에 저장하고, LangGraph·LangChain과 자동 통합된 LangSmith 추적 및 평가 실행 식별자를 서로 연결한다.

자동 평가의 필수 지표:

| 영역 | 지표 예시 |
| --- | --- |
| 요청 준수 | 난이도·카테고리 일치율 |
| 형식 준수 | 제목·본문·선택 근거 길이, 예시 개수, 필수 언어 제한 충족률 |
| 스키마 | 숫자/문자 제약조건 형식, 입력·출력 조건 누락률 |
| 문제 정합성 | 공개 예시 정답 일치율, 정답 코드·테스트케이스 실행 통과율 |
| 중복 | 참고 문제와 지문 유사도 및 초과 비율 |
| 출력 안전성 | 잘림 비율, `<think>` 노출 비율, JSON 파싱 실패율 |
| 생성 그래프 | 단계별 지연, 오류율, 폐기율, 재시도 횟수, 성공 문제 수 |
| 비용·성능 | 토큰 수, 평균 및 p95 지연 시간, 피크 VRAM, GPU 과금 시간 |

### 4.6 승인 및 운영 배포

평가 보고서가 생성되면 담당자가 승인 또는 반려한다. 승인 조건은 다음을 모두 만족해야 한다.

1. **요청 및 형식 준수**: 요청 난이도·카테고리 일치율 100%, 제목 30자 / 지문 2048자 / 선택 근거 100자 제한 및 JSON 스키마 충족.
2. **공개 예시 및 실행 제약**: 공개 예시 1~3개 충족, 4개 언어별 실행 제한 및 입출력 제약조건 형식 적합.
3. **코드 및 정합성 검증**: 공개 예시 정답 일치 및 정답 코드·테스트케이스의 Judge0 실행 통과 (컴파일 및 런타임 오류 0건).
4. **출력 안전성**: `<think>` 노출 0건, 문장 잘림 0건, JSON 파싱 실패 0건.
5. **표절 방지**: 참고 문제와의 지문 중복률 50% 미만.
6. **통계적 비열등성 검정**:
    - 상용 Gemini API 기준선 대비 72건 골든셋 3회 반복 측정의 문항별 짝지어진 차이 분포($\Delta = P_{model} - P_{base}$)를 계산한다.
    - 단측 95% 신뢰구간 하한($L_{95\%}$)이 비열등성 허용 한계인 **5.0%p를 초과**해야 승인 가능하다.
        
        $$
        \text{품질 판정식}: L_{95\%}(P_{model} - P_{base}) > -5.0\%p
        $$
        
7. **하드웨어 사이징 및 지연 시간 적정성**:
    - 지정된 GPU 프로필 메모리 대비 15% 이상의 안전 마진을 확보해야 한다.
    - 동시 요청 4건 기준 p95 지연 시간이 60초 이내여야 한다.
8. **사람 승인**: 담당자가 평가 비교표와 대표 샘플을 확인하고 서명 기록을 남긴다.

승인된 모델은 MLflow Model Registry에 학습 계보와 함께 등록하고, 운영 대기 릴리스 설정인 SSM Parameter Store에 불변 모델 버전 식별자·체크섬·GPU 프로필을 기록한다. 승인 시점에는 RunPod 운영 Pod를 기동하거나 즉시 모델을 전환하지 않으며, 실제 배포는 다음 01:00 KST 배치 스케줄러가 시작할 때 수행한다.

### 4.7 2차 배포 운영 승격 흐름

1. 모델 후보가 고정 평가셋과 통계적 비열등성 검정을 통과한다.
2. 릴리스 manifest에 모델 버전, 기반 모델 리비전, 어댑터 정보, vLLM 설정, 검증된 GPU 프로필, 체크섬, 평가 실행 식별자를 기록한다.
3. 외부 GPU 서버 또는 코랩에서 학습 완료 이벤트가 정확한 어댑터 리비전과 실행 식별자를 전달해 평가 GitHub Actions 워크플로를 자동 시작한다.
4. 어댑터 산출물을 Hugging Face 비공개 저장소에서 검증하여 S3 불변 경로에 복사한다. Actions는 OIDC로 AWS 임시 자격 증명을 발급받는다.
5. Actions가 manifest의 GPU 프로필과 일치하는 평가용 RunPod 온디맨드 GPU Pod를 기동하고(또는 초기 무료 크레딧 활용 시 Modal 엔드포인트 사용), 네트워크 볼륨에 캐싱된 베이스 모델 위에 신규 LoRA 어댑터를 동적 마운트하여 vLLM을 실행한다. 헬스체크 통과 후 `evals.generate` → `evals.score` → `evals.summarize`를 실행하고 결과를 MLflow, S3, LangSmith에 연결한 뒤, 해당 GPU Pod를 즉시 완전 종료한다. 동시에 디스코드 채널로 평가 요약 알림을 발송하여 팀원들에게 검토를 요청한다.
6. 평가 보고서가 생성되면 AI 팀원이 비교표와 샘플을 검토하고 수동 승인을 진행한다.
7. 승인 시 GitHub Actions는 승인된 불변 모델 manifest의 S3 경로를 SSM Parameter Store의 운영 대기 값으로 등록하고 종료한다.
8. 매일 01:00 EventBridge Scheduler가 ECS 생성 배치 작업을 시작한다. ECS 작업은 승인 manifest를 읽고 운영 Pod를 시작하며, 품절 시 네트워크 볼륨이 위치한 동일 데이터센터 내 대체 GPU 기종 풀로 최대 3회 재시도하고, 실패 시 Modal 엔드포인트로 우회한다. 헬스체크 통과 후 `python -m src.batch generate`를 실행하고 생성 결과는 AI DB 버퍼에 저장한 뒤 Pod를 즉시 중지한다. (01:20까지 추론 환경 확보 실패 시 디스코드 긴급 알림 및 01:30 비상 Gemini 폴백 수행)
9. 매일 03:00 EventBridge Scheduler가 별도 ECS 작업으로 `python -m src.batch send`를 실행해 AI DB 버퍼를 Spring으로 전송한다. 이 작업은 GPU 없이 수행된다.
10. 기준을 벗어나면 배치 실행 설정에서 사용할 모델 버전을 이전 승인 버전으로 되돌린다.

---

## 5. 실험 기록 스키마

모든 실행은 공통 `run manifest`를 생성한다.

```json
{
  "run_id": "exp-2026-10-15-a1b2c3",
  "run_type": "evaluation",
  "created_at": "2026-10-15T10:30:00+09:00",
  "git_commit": "a1b2c3d",
  "provider": "vllm",
  "base_model": {"name": "Qwen/Qwen2.5-14B-Instruct", "revision": "immutable-rev-1"},
  "adapter_artifact": {"uri": "s3://cosmos-mlops/models/algo-v2/...", "sha256": "e3b0c44..."},
  "dataset": {"version": "problem-eval-v3", "sha256": "4f53cda..."},
  "prompt": {"version": "generate_problem/v10", "git_commit": "a1b2c3d", "rendered_sha256": "9b12a6f..."},
  "hardware_profile": {
    "tested_gpu": "NVIDIA RTX 4090 (24GB)",
    "peak_vram_gb": 17.8,
    "kv_cache_headroom_percent": 34.2,
    "recommended_profile": "gpu-24gb"
  },
  "metrics": {
    "format_pass_rate": 1.0,
    "mean_pass_rate": 0.915,
    "paired_diff_vs_baseline": -0.013,
    "one_sided_95_ci_lower": -0.038,
    "schema_error_count": 0,
    "p95_latency_sec": 48.2
  },
  "status": "completed"
}
```

---

## 6. 구현 순서

### 1단계: 기록 누락 제거 및 기반 환경 구성

- 프롬프트, 데이터셋, 평가 코드의 위치와 명명 규칙을 정한다.
- `run manifest` 스키마와 JSONL 평가 결과 스키마를 정한다.
- 기존 운영 공인 ALB의 호스트 라우팅(`mlflow.도메인`)과 기존 RDS 내부의 분리된 논리 데이터베이스(`mlflow`)를 재사용하여 추가 고정비 없이 ECS Fargate에 MLflow Tracking 서버를 배포하고, 외부 GPU 서버(RunPod·Modal) 및 Colab의 Secret 환경 변수에 기본 인증 접속 정보를 등록한다.
- GPU 서버 학습 스크립트 또는 코랩 노트북 시작 시 실행 식별자를 만들고 학습 조건·손실값을 MLflow에 실시간 기록하며 체크포인트를 Hugging Face 비공개 저장소에 올린다.
- 1차 배포의 Gemini API로 고정 평가셋을 3회 반복 실행하여 비열등성 판정의 기준선 데이터를 보관한다.

### 2단계: 실험 추적 및 네트워크 볼륨 캐싱 구축

- RunPod 네트워크 볼륨을 생성하고 주요 후보 베이스 모델 가중치를 사전 캐싱한다.
- 현재 LangChain·LangGraph에 자동 통합되어 있는 **LangSmith** 추적을 그대로 유지하면서, 실행 시 공통 `run_id`와 `prompt_version` 태그가 함께 기록되도록 연결한다.
- S3 버킷을 구성하고 GitHub Actions OIDC 연동을 통해 Hugging Face 후보 모델을 불변 S3 경로로 안전하게 복사하는 워크플로를 생성한다.
- MLflow에 요약 지표와 VRAM 및 지연 시간 등 하드웨어 프로파일링 메타데이터를 통합 기록한다.

### 3단계: 자동 평가 하네스 및 품질 게이트 구현

- GitHub Actions 기반 평가 워크플로를 구현하여 Modal 무료 크레딧 엔드포인트 및 RunPod 온디맨드 GPU Pod(네트워크 볼륨 마운트 + 자가 종료 타이머 내장)와 연동한다. 평가 트리거 시 후보 모델 및 LoRA 어댑터 사양에 맞춰 vLLM을 새로 기동하고, 평가 완료 즉시 Pod를 완전 종료한다.
- 72건 골든셋 3회 반복 실행 후 문항별 짝지어진 차이 기반 단측 95% 신뢰구간 산출 스크립트를 구현한다.
- GitHub PR 코멘트에 통계 검정표, 피크 VRAM과 지연 시간 실측치, 추천 GPU 프로필을 자동 게시하고, 디스코드 채널로 평가 요약 알림을 발송하도록 구성한다.

### 4단계: 승인 모델 운영 배치 연동 및 비상 대응 구현

- EventBridge Scheduler를 `Asia/Seoul` 시간대로 01:00 생성과 03:00 전송으로 분리 등록한다.
- ECS 생성 배치 작업 오케스트레이터를 작성하여 RunPod 운영 Pod 기동(자가 종료 타이머 포함), 헬스체크, 기존 생성 CLI 실행, 생성 완료 후 Pod 즉시 중지 흐름을 구현한다.
- 운영 Pod 품절 시 동일 데이터센터 내 대체 GPU 기종 3회 재시도, Modal 백업 엔드포인트 우회, 디스코드 긴급 알람, 비상 Gemini 폴백 플래그를 구현하여 03:00 Spring 전송 마감 전 재고 보충을 보장한다.
- 03:00 전송 배치에서 기존 `python -m src.batch send`를 실행하여 GPU 없이 Spring API로 안전하게 전송한다.

---

## 7. 보안과 운영 원칙

- **자격 증명 분리**: 외부 GPU 서버(RunPod·Modal), Colab, GitHub Actions의 자격 증명은 각 플랫폼의 비밀 저장소에서 주입하며 Git이나 콘솔 출력에 남기지 않는다. 학습 환경의 비밀 저장소에는 Hugging Face 토큰, GitHub App 토큰, MLflow 기본 인증 정보만 두며 AWS 자격 증명은 절대 두지 않는다. AWS 업로드는 GitHub Actions의 OIDC 임시 자격 증명으로 수행한다.
- **MLflow 공인 통신 보안**: 인터넷을 경유하는 외부 GPU 서버·Colab과 MLflow 간의 통신은 ACM 발급 정식 HTTPS 인증서와 기본 인증을 통해 보호한다.
- **불변 저장소 원칙**: S3 모델 가중치, 데이터셋, 평가 결과 JSONL은 버전 고정 경로에 불변으로 저장하며 덮어쓰기를 금지한다.
- **컴퓨팅 및 네트워크 격리**: 학습용 GPU 서버 및 vLLM 추론 환경은 운영 ECS Fargate와 분리한다. RunPod 엔드포인트는 내부 시크릿 토큰을 통해 허가된 ECS 작업에서만 호출하도록 통제한다.

---

## 8. 결론 및 요약

본 설계안은 기존의 상시 GPU 운영 방식에서 탈피하여, **초기에는 Modal 무료 크레딧을 우선 소진하고 정기 운영 시에는 새벽 01:00 생성 배치에만 RunPod 온디맨드 GPU Pod를 켜고 즉시 중지하며, 주간 온디맨드 요청은 Gemini API로 처리**하는 현실적인 비용 최적화 아키텍처를 제시한다.

또한 **코랩 A100(40GB) 메모리 한계를 넘어서는 대형 모델도 외부 고사양 GPU 서버(RunPod H200·A100 80GB, Modal B200 등)에서 학습하면서 공인 HTTPS 기반 MLflow 서버로 손실값과 파라미터를 실시간 기록**할 수 있게 지원하며, 기존 코드에 자동 통합된 **LangSmith를 그대로 유지**하여 AI 팀의 도구 전환 부담을 없앤다. 평가 및 배치 환경에서는 **네트워크 볼륨 베이스 모델 캐싱과 동적 LoRA 마운트**를 통해 온디맨드 GPU Pod의 기동 시간을 1분대로 단축하고, **컨테이너 자가 종료 타이머**와 **동일 데이터센터 내 대체 GPU 기종 재시도 $\rightarrow$ Modal 우회 $\rightarrow$ 비상 Gemini 폴백의 3중 가용성 체계**를 통해 인프라 비용 절감과 모델 품질 검증을 동시에 달성한다.