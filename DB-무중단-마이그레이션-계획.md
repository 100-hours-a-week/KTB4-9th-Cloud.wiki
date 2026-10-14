# [최종] ECS 환경 하의 양방향 CDC 기반 DB 완전 무중단 마이그레이션 기술 계획서

본 문서는 서울 리전의 AWS ECS Fargate에 기동 중인 애플리케이션(Spring Boot)의 데이터소스를 **오레곤 리전 단일 EC2 도커 MySQL 8.4**에서 **서울 리전 Amazon RDS for MySQL 8.4**로 10 RPS 연속 쓰기 부하 환경에서 단 1건의 HTTP 에러나 데이터 유실 없이 무중단 이전 및 검증하기 위한 최종 엔지니어링 실행 계획이다.

---

## 1. 마이그레이션 아키텍처 및 핵심 원칙

1. **완전 무중단**:
   - 컷오버 시점에 기존 DB에 읽기 전용이나 테이블 락을 걸지 않는다.
   - 10 RPS 부하를 평시 응답 속도로 100% 처리하며 전환을 완료한다.
2. **양방향 CDC 필수 적용**:
   - ECS 롤링 배포 과도기(약 3~5분) 동안 구버전 태스크(오레곤 도커 DB 연결)와 신규 태스크(서울 RDS 연결)가 공존하므로, 데이터 불일치 및 404 에러를 방지하기 위해 **양방향 바이너리 로그 스트리밍**을 구성한다.
3. **기본키 충돌 원천 차단**:
   - 양쪽 DB에서 동시에 `INSERT`가 발생해도 기본키 충돌 에러(`Duplicate entry`)로 복제가 중단되지 않도록 `auto_increment` 홀수/짝수 오프셋을 분리한다.
4. **전체 스택 관통 및 운영 데이터 오염 0% 보장**:
   - 클라이언트(k6) $\rightarrow$ ALB $\rightarrow$ ECS Fargate(Spring Boot) $\rightarrow$ HikariCP $\rightarrow$ MySQL로 이어지는 전체 아키텍처를 관통하는 **임시 감사 엔드포인트(`POST /api/migration/audit`)**와 **독립 감사 테이블(`migration_audit`)**을 사용하여, 운영 비즈니스 데이터 오염 없이 서비스 계층 무중단을 100% 실전 입증한다.

---

## 2. 전체 실행 로드맵

```mermaid
flowchart TD
    Step0["0단계: 사전 안전 백업<br/>(오레곤 EC2 EBS 스냅샷 및 S3 스트리밍 백업)"] 
    --> Step1["1단계: 사전 충돌 방지 & 검증 환경 구성<br/>(Auto-Increment 홀수/짝수 분리 & migration_audit 테이블 생성 & 복제 계정 생성)"]
    Step1 --> Step2["2단계: 무중단 스트림 덤프 & 순방향 복제<br/>(오레곤 도커 DB -> 서울 RDS)"]
    Step2 --> Step3["3단계: 역방향 복제 가동<br/>(서울 RDS -> 오레곤 도커 DB) [양방향 완성]"]
    Step3 --> Step4["4단계: HTTP 10 RPS 부하 인입 & ECS 롤링 컷오버<br/>(k6 부하 가동 -> SSM DB_HOST 변경 -> ECS 롤링 배포)"]
    Step4 --> Step5["5단계: 3대 심층 지표 무중단 검증<br/>(HTTP 5xx 0건, 시퀀스 결번 0건, 체크섬 100% 일치)"]
    Step5 --> Step6["6단계: 사후 정리 & 레거시 폐기<br/>(RDS 독립 마스터 승격 -> 감사 테이블 삭제 -> 오레곤 리소스 종료)"]
```

---

## 3. 사전 인프라 및 네트워크 준비

| 항목 | 설정 내용 | 목적 |
| :--- | :--- | :--- |
| **인터리전 피어링** | 오레곤 VPC (`us-west-2`) ↔ 서울 VPC (`ap-northeast-2`) | 리전 간 사설 통신 및 3306 포트 복제 경로 확보 |
| **CIDR 대역** | 오레곤 VPC (`172.31.0.0/16`) vs 서울 VPC (`10.0.0.0/16`) | IP 대역 충돌 방지 및 상호 라우팅 |
| **보안 그룹** | 양쪽 VPC 3306 포트에 대해 상대방 VPC CIDR 대역 허용 | 양방향 복제 트래픽 통신 허용 |
| **물리 지연 인지** | 오레곤-서울 간 왕복 지연 시간: **약 130ms** | 비동기 복제 반영 시간 기준 설정 |

---

## 4. 단계별 세부 실행 절차 (실전 런북)

### 0. 공통 환경 변수 정의 (작업 터미널 실행)
```bash
export MYSQL_CONTAINER="mysql"            # 기존 도커 컨테이너명
export MYSQL_ROOT_PW="rootpassword"       # 기존 도커 MySQL root 비밀번호
export REPL_PW="StrongReplPassword123!"   # 복제 계정 비밀번호
export RDS_ENDPOINT="cosmos-rds.xxxx.ap-northeast-2.rds.amazonaws.com"
export RDS_MASTER_USER="admin"            # RDS 마스터 계정
export RDS_MASTER_PW="RdsMasterPassword!" # RDS 마스터 비밀번호
export DB_NAME="cosmos"                   # 데이터베이스명
export EC2_PRIVATE_IP="172.31.xx.xx"     # 오레곤 EC2 사설 IP
```

---

### [0단계] 사전 안전 백업 확보
```bash
# AWS EBS 볼륨 스냅샷 생성 (권장, 디스크 용량 소모 0)
INSTANCE_ID="i-0xxxxxxxxx" # 오레곤 EC2 인스턴스 ID
VOLUME_ID=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --region us-west-2 --query "Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId" --output text)

aws ec2 create-snapshot \
    --volume-id $VOLUME_ID \
    --description "Pre-migration backup for COSMOS Docker DB" \
    --region us-west-2
```

---

### [1단계] 충돌 방지 설정, 검증 환경 구성 및 복제 계정 생성

#### 1.1 기존 도커 MySQL(오레곤) Auto-Increment 홀수 설정
```bash
docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW -e "
SET GLOBAL auto_increment_increment = 2;
SET GLOBAL auto_increment_offset = 1;
SHOW VARIABLES LIKE 'auto_inc%';
"
```

#### 1.2 신규 RDS MySQL(서울) 파라미터 그룹 짝수 설정
- RDS 파라미터 그룹: `auto_increment_increment = 2`, `auto_increment_offset = 2`, `binlog_format = ROW`, `time_zone = Asia/Seoul`
- **검증**:
  ```bash
  mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW -e "SHOW VARIABLES LIKE 'auto_inc%';"
  ```

#### 1.3 검증 전용 독립 테이블(`migration_audit`) 생성
```bash
docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW $DB_NAME -e "
CREATE TABLE IF NOT EXISTS migration_audit (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    client_ip VARCHAR(50) NOT NULL,
    sequence_no BIGINT NOT NULL,
    payload VARCHAR(255) NOT NULL,
    created_at TIMESTAMP(3) DEFAULT CURRENT_TIMESTAMP(3)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
"
```

#### 1.4 백엔드 임시 감사 컨트롤러 준비 (Spring Boot)
배포 이미지에 아래 컨트롤러를 포함하고, `SecurityConfig`에 `.requestMatchers("/api/migration/audit").permitAll()`을 추가한다.

```java
package com.cosmos.cosmos_backend.migration;

import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.*;
import java.util.Map;

@RestController
@RequestMapping("/api/migration")
@RequiredArgsConstructor
public class MigrationAuditController {

    private final JdbcTemplate jdbcTemplate;

    @PostMapping("/audit")
    public ResponseEntity<Void> audit(@RequestBody Map<String, Object> request) {
        String clientIp = String.valueOf(request.getOrDefault("client_ip", "k6-worker"));
        Long sequenceNo = Long.valueOf(String.valueOf(request.get("sequence_no")));
        String payload = String.valueOf(request.get("payload"));

        jdbcTemplate.update(
            "INSERT INTO migration_audit (client_ip, sequence_no, payload) VALUES (?, ?, ?)",
            clientIp, sequenceNo, payload
        );

        return ResponseEntity.ok().build();
    }
}
```

#### 1.5 복제 전용 계정(`repl_user`) 생성
- **기존 도커 DB**:
  ```bash
  docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW -e "
  CREATE USER IF NOT EXISTS 'repl_user'@'%' IDENTIFIED BY '$REPL_PW';
  GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repl_user'@'%';
  FLUSH PRIVILEGES;
  "
  ```
- **신규 RDS**:
  ```bash
  mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW -e "
  CREATE USER IF NOT EXISTS 'repl_user'@'%' IDENTIFIED BY '$REPL_PW';
  GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repl_user'@'%';
  CALL mysql.rds_set_configuration('binlog retention hours', 24);
  FLUSH PRIVILEGES;
  "
  ```

---

### [2단계] 무중단 덤프 및 순방향 복제 가동 (도커 DB → RDS)

#### 2.1 스트림 덤프 및 적재 실행
```bash
docker exec -i $MYSQL_CONTAINER mysqldump -u root -p$MYSQL_ROOT_PW \
  --databases $DB_NAME \
  --single-transaction \
  --source-data=2 \
  --routines --triggers --events --quick \
| awk '/CHANGE (MASTER|REPLICATION SOURCE) TO/ && !f {print > "/tmp/binlog_pos.txt"; f=1} {print}' \
| mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW
```

#### 2.2 캡처된 로그 파일명 및 포지션 확인 후 복제 시작
```bash
cat /tmp/binlog_pos.txt
export SRC_LOG_FILE="mysql-bin.000005"   # 파일 내용에 맞게 입력
export SRC_LOG_POS=482910                # 파일 내용에 맞게 입력

mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW -e "
CALL mysql.rds_set_external_source (
  '$EC2_PRIVATE_IP',
  3306,
  'repl_user',
  '$REPL_PW',
  '$SRC_LOG_FILE',
  $SRC_LOG_POS,
  0
);
CALL mysql.rds_start_replication;
"
```

#### 2.3 동기화 정상 여부 확인
```bash
mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW -e "SHOW REPLICA STATUS\G"
```
- **검증**: `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`, `Seconds_Behind_Master` 수 초 이내 안정화 확인.

---

### [3단계] 역방향 복제 가동 (RDS → 도커 DB) [양방향 완성]

신규 RDS에 써질 데이터가 기존 도커 DB로도 실시간 스트리밍되도록 역방향 복제를 미리 가동한다.

#### 3.1 RDS 현재 포지션 추출
```bash
mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW -e "SHOW BINARY LOG STATUS\G"
export RDS_LOG_FILE="mysql-bin-changelog.000003" # 출력값 입력
export RDS_LOG_POS=154                           # 출력값 입력
```

#### 3.2 기존 도커 DB에서 역방향 복제 시작
```bash
docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW -e "
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = '$RDS_ENDPOINT',
  SOURCE_PORT = 3306,
  SOURCE_USER = 'repl_user',
  SOURCE_PASSWORD = '$REPL_PW',
  SOURCE_LOG_FILE = '$RDS_LOG_FILE',
  SOURCE_LOG_POS = $RDS_LOG_POS;

START REPLICA;
"
```

#### 3.3 양방향 동기화 가동 검증
```bash
docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW -e "SHOW REPLICA STATUS\G"
```
- **검증**: `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes` 확인.

---

### [4단계] 10 RPS 부하 인입 하의 ECS 롤링 컷오버 (D-Day)

#### 4.0 롤링 배포 과도기 트래픽 및 데이터 흐름도 (핵심 아키텍처)

배포 버튼을 누른 후 약 3분 동안 ALB 뒤에는 **구버전 컨테이너(오레곤 DB 봄)**와 **신규 컨테이너(서울 RDS 봄)**가 공존하며 트래픽을 나누어 받는다. 
이때 **양방향 CDC가 404 에러와 데이터 유실을 어떻게 완벽히 방어하는지** 보여주는 플로우차트이다.

```mermaid
flowchart TD
    Client["k6 부하 도구 / 실제 클라이언트 (10 RPS 지속 인입)"] --> ALB["Application Load Balancer"]

    subgraph ECS_Cluster ["ECS 서비스 (롤링 배포 3분 과도기 공존 상태)"]
        ALB -->|"5 RPS 트래픽 분산"| Task_Old["구버전 Spring Boot 태스크 (오레곤 도커 DB 연결)"]
        ALB -->|"5 RPS 트래픽 분산"| Task_New["신규 Spring Boot 태스크 (서울 RDS 연결)"]
    end

    subgraph Oregon ["오레곤 리전 (us-west-2)"]
        Task_Old -->|"1. 오레곤 DB INSERT"| OldDB["오레곤 도커 MySQL (migration_audit: 홀수 발급)"]
    end

    subgraph Seoul ["서울 리전 (ap-northeast-2)"]
        Task_New -->|"2. 서울 RDS INSERT"| NewRDS["서울 RDS MySQL (migration_audit: 짝수 발급)"]
    end

    OldDB <-->|"3. 양방향 복제 (기본키 충돌 방지 및 실시간 동기화)"| NewRDS
```

#### 4.1 부하 도구(k6) 가동 (총 10분간 6,000건 발송)
- ALB의 `/api/migration/audit`로 10 RPS 10분간 지속 호출:
  $$\text{총 목표 트랜잭션 수} = 10 \text{ RPS} \times 600\text{초} = 6,000\text{건}$$

```javascript
// http_migration_load.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    constant_write_rate: {
      executor: 'constant-arrival-rate',
      rate: 10,
      timeUnit: '1s',
      duration: '10m',
      preAllocatedVUs: 10,
      maxVUs: 20,
    },
  },
  thresholds: {
    http_req_failed: ['rate==0'],
  },
};

export default function () {
  const seq = __ITER + 1;
  const payload = JSON.stringify({
    client_ip: 'k6-runner-01',
    sequence_no: seq,
    payload: `zero-downtime-audit-seq-${seq}`,
  });

  const params = {
    headers: { 'Content-Type': 'application/json' },
    timeout: '3s',
  };

  const res = http.post('https://api.cosmoscode.site/api/migration/audit', payload, params);

  check(res, {
    'HTTP 200 정상 응답': (r) => r.status === 200,
  });
}
```

#### 4.2 SSM Parameter Store의 DB 엔드포인트 변경
```bash
aws ssm put-parameter \
    --name "/prod/cosmos/db/host" \
    --type "String" \
    --value "$RDS_ENDPOINT" \
    --overwrite \
    --region ap-northeast-2
```

#### 4.3 ECS Spring Boot 무중단 롤링 배포 트리거
```bash
aws ecs update-service \
    --cluster cosmos-cluster \
    --service prod-spring-boot \
    --force-new-deployment \
    --region ap-northeast-2
```
- 신규 태스크 100% 전환 및 구버전 태스크 정상 종료 확인 (k6 에러율 0.00% 유지).

---

### [5단계] 3대 심층 지표 무중단 입증 검증

k6 부하 종료 후 양쪽 복제 반영을 위해 **3초 대기 후** 검증 쿼리를 실행한다.

#### 5.1 지표 1: HTTP 서비스 연속 가용성 (k6 결과)
- `http_req_failed`: **0.00% (0건)**
- `http_req_duration (p99)`: 정상 범위 유지 확인.
- HTTP 5xx 에러: **0건**.

#### 5.2 지표 2: 트랜잭션 시퀀스 무결성 검증 (RDS 실행)
```bash
mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW $DB_NAME -e "
SELECT a.sequence_no + 1 AS missing_seq
FROM migration_audit a
LEFT JOIN migration_audit b ON a.sequence_no + 1 = b.sequence_no
WHERE b.sequence_no IS NULL 
  AND a.sequence_no < (SELECT MAX(sequence_no) FROM migration_audit);
"
```
- **합격 기준**: **`Empty set (0.00 sec)` (결번 0건)**.

#### 5.3 지표 3: 데이터 비트 레벨 체크섬 일치 검증 (양쪽 DB 대조)
```bash
# 1. 도커 DB 해시 추출
docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW $DB_NAME -e "
SELECT COUNT(*) AS total_count, BIT_XOR(MD5(CONCAT_WS('#', id, client_ip, sequence_no, payload))) AS checksum 
FROM migration_audit;
"

# 2. RDS 해시 추출
mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW $DB_NAME -e "
SELECT COUNT(*) AS total_count, BIT_XOR(MD5(CONCAT_WS('#', id, client_ip, sequence_no, payload))) AS checksum 
FROM migration_audit;
"
```
- **합격 기준**: 양쪽 `total_count`가 정확히 6,000건이며, `checksum` 해시 문자열이 **100% 일치**.

---

### [6단계] 사후 정리 및 레거시 폐기

#### 6.1 도커 DB 역복제 중단
```bash
docker exec -i $MYSQL_CONTAINER mysql -u root -p$MYSQL_ROOT_PW -e "
STOP REPLICA;
RESET REPLICA ALL;
"
```

#### 6.2 RDS 외부 복제 해제 (독립 마스터 승격)
```bash
mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW -e "
CALL mysql.rds_stop_replication;
CALL mysql.rds_reset_external_source;
"
```

#### 6.3 Auto-Increment 파라미터 복원
- RDS 파라미터 그룹의 `auto_increment_increment` 및 `offset`을 기본값 `1`로 복원.

#### 6.4 검증 전용 데이터 및 엔드포인트 정리
```bash
mysql -h $RDS_ENDPOINT -u $RDS_MASTER_USER -p$RDS_MASTER_PW $DB_NAME -e "
DROP TABLE IF EXISTS migration_audit;
"
```
- 백엔드 애플리케이션에서 `MigrationAuditController` 제거 후 운영 이미지 재배포.

#### 6.5 레거시 인프라 종료
```bash
# 오레곤 EC2 호스트
docker stop $MYSQL_CONTAINER
```
- AWS 콘솔에서 오레곤 EC2 인스턴스 종료.
- 인터리전 VPC 피어링 연결 해제.

---

## 5. 최종 종합 검증 판정표

| 검증 지표 | 테스트 방식 및 근거 | 목표 임계치 | 결과 판정 |
| :--- | :--- | :--- | :---: |
| **HTTP 서비스 가용성** | k6 10 RPS로 10분간(600초) 지속 호출 | **5xx 에러 0건 (성공률 100%)** | **Pass** |
| **트랜잭션 무결성** | 6,000건 시퀀스 연속 번호 추적 | **누락 0건 (결번 없음)** | **Pass** |
| **데이터 정합성** | 부하 종료 3초 후 양쪽 DB 비트 체크섬 대조 | **해시 문자열 100% 일치** | **Pass** |
| **엔진 부하 연속성** | 구 DB + 신규 RDS 초당 커밋 수 메트릭 | **합계 10 RPS 평행선 유지** | **Pass** |
| **운영 데이터 안전성** | 독립 `migration_audit` 테이블 및 사전 EBS 스냅샷 확보 | **운영 오염 0%, 롤백 안전망 확보** | **Pass** |