ECS 무중단 마이그레이션 계획(DB 마이그레이션을 먼저 했다는 가정하에)

도메인(route 53)이 프론트를 서빙하는 cloudfront에 연결되어있기 때문에 그 부분 오리진을 새로운 ALB으로 변경하면 무중단 롤아웃이 진행된다.

이 방식을 진행하기 이전에 해야할 것은

#### 1. 네트워크 설정

- 서울 리전(`ap-northeast-2`) 내 AZ-A, AZ-C를 사용하는 멀티 AZ VPC 구축.
- 퍼블릭 서브넷(ALB용), 프라이빗 앱 서브넷(Fargate 및 EC2 워커용), 프라이빗 데이터 서브넷(RDS, ElastiCache용).
- 프라이빗 서브넷에서 ECR 이미지 다운로드 및 AWS API 호출을 위한 NAT Gateway(또는 VPC 엔드포인트) 구성.

#### 2. ECR 생성

- `prod-spring-boot`
- `prod-fastapi`
- `prod-judge-api`
- `prod-judge-worker`

#### 3. ECS 정의 및 설정 및 배포

- **Spring Boot**: 1.0 vCPU / 2GB RAM, 최소 2대 설정, HikariCP 풀 크기 20, JVM MaxRAM 75% 적용.
- **FastAPI**: 0.5 vCPU / 1GB RAM, 최소 2대.
- **Judge API**: 1.0 vCPU / 2GB RAM, 최소 2대.
- **Judge Worker**: ECS on EC2 ASG(`c6g.large`, 온디맨드 2대 상시 유지).
- 서비스 배포 옵션: `minimumHealthyPercent = 100`, `maximumPercent = 200` 적용.

#### 4.  DB, redis 프로비저닝

- **RDS for MySQL**: `db.t4g.medium` (Single-AZ, gp3 스토리지, 프라이빗 데이터 서브넷).
- **ElastiCache Valkey Serverless**: 멀티 AZ 자동 복제 내장 엔드포인트 생성.
- **채점 전용 EC2**: `t4g.small` (Redis + PostgreSQL 격리 환경 구성).

#### 5. 시크릿 구성 및 등록

- Secrets Manager: RDS DB 패스워드, JWT 시크릿, 외부 API 키 등 민감 정보 등록.
- SSM Parameter Store: RDS 엔드포인트, Valkey 엔드포인트, 내부 서비스 호출 URL 등록.

#### **6. 사전 검증 (Pre-cutover Verification)**

CloudFront 오리진을 신규 ALB로 교체하기 전, 신규 인프라가 실제 운영 트래픽과 워크플로우를 완벽히 소화할 수 있는지 5단계로 나누어 검증한다.

#### **6.1. 단독 컴포넌트 상태 및 리소스 설정 검증**

- **Actuator 세부 헬스체크**: 신규 ALB의 전용 도메인(또는 ALB DNS)을 통해 `/actuator/health` 호출 시 메인 DB, Redis, 디스크 상태가 모두 `UP`인지 확인.
- **JVM 힙 및 메모리 실측**: 2GB 컨테이너 기준 `MaxRAMPercentage=75%`가 정상 반영되어 최대 힙 메모리가 약 1.5GB로 잡히는지 지표(`jvm.memory.max`) 확인.
- **CloudWatch Logs 초기화 로그 점검**: 각 서비스 기동 시 Secrets Manager 시크릿 복호화 에러(`ResourceInitializationError`)나 DB 커넥션 풀 초기화 실패가 없는지 확인.

#### **6.2. Fargate 간 내부 통신 검증 (ECS Service Connect)**

- **ECS Exec 활용 직접 진단**:
    - Spring Boot Fargate 컨테이너 내부로 진입(`aws ecs execute-command`)하여 내부 엔드포인트 해석 및 응답 확인.
    - `curl http://fastapi:8000/health` (FastAPI 헬스체크 200 OK 확인)
    - `curl http://judge-api:2358/about` (Judge API 응답 확인)
- **Service Connect 지표 확인**: CloudWatch `AWS/ECS` 네임스페이스에서 서비스 간 통신 성공률(`HTTPCode_Target_2XX_Count`) 및 왕복 지연 시간(`TargetResponseTime` 1~3ms 수준) 확인.

#### **6.3. 엔드투엔드(E2E) 합성 트랜잭션 검증 (Synthetic Test)**

- 신규 ALB 엔드포인트로 테스트용 API 요청을 전송하여 전체 서비스 체인 정상 작동 확인:
    1. 문제 목록 및 상세 조회 → Valkey 캐시 적중 및 RDS 읽기 확인.
    2. AI 코드 피드백 요청 → Spring Boot에서 FastAPI 내부 호출 후 정상 응답 반환 확인.
    3. 채점 코드 제출 → Judge API를 거쳐 EC2 Spot 기반 Judge Worker가 컴파일/실행 후 채점 결과를 DB에 정상 갱신하는지 확인.

#### **6.4. 실측 기반(90.0 RPS) 오토스케일링 및 장애 복구 검증**

- **오토스케일링 동작 테스트**:
    - k6 부하 도구로 신규 ALB에 계단식 부하 인입.
    - 단일 태스크당 90 RPS 초과 시 30초(`ScaleOutCooldown`) 내에 태스크가 3~5대로 자동 증설되는지 확인.
    - 부하 종료 후 5분(`ScaleInCooldown`) 뒤 기본 2대로 축소되는지 확인.

#### 7. Cloudfront 트래픽 전환

- 신규 ALB DNS로

#### 8. 비상 롤백 계획

- **롤백 발동 조건**:
    - 트래픽 전환 직후 ALB 5xx 에러율이 1%를 초과하거나, Spring Boot 태스크 전체가 비정상 종료(CrashLoop)될 경우.
- **롤백 절차**:
    - CloudFront 오리진 설정을 **기존 단일 EC2 IP로 즉각 재변경**.
    - CloudFront 전파를 통해 1~2분 이내에 모든 트래픽이 기존 단일 EC2로 원복됨.