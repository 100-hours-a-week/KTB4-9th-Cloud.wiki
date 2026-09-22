## 1. IaC(Infrastructure as Code)

코드를 사용하여 컴퓨팅 인프라를 프로비저닝하고 관리하는 기술이다.

### 콘솔 GUI 대신 IaC를 사용하는 이유
수동으로 AWS 콘솔에서 클릭하며 인프라를 구축하면 작업자의 휴먼 에러가 발생하기 쉽고, 어떤 설정이 언제 변경되었는지 히스토리를 파악하기 어렵다. 특히 관리하는 인프라 규모가 커질수록 유지보수 비용과 장애 위험이 급격히 증가한다. 따라서 인프라를 소프트웨어 소스 코드처럼 형상 관리하고 자동화하기 위해 IaC를 도입한다.

### IaC의 핵심 특징
- **코드 기반 정의**: 인프라 스펙(네트워크, 서버, 스토리지 등)을 선언적 텍스트 코드로 명시한다.
- **자동화된 프로비저닝**: 명령어 실행 또는 Git 이벤트만으로 인프라를 신속하게 생성, 수정, 삭제한다.
- **Git과의 연동**: 일반 소스 코드처럼 커밋 이력을 추적하고 브랜치 전략(PR, 코드 리뷰) 및 롤백을 안전하게 적용할 수 있다.
- **멱등성(Idempotency)**: 동일한 코드를 여러 번 실행해도 시스템은 항상 선언된 동일한 최종 상태를 유지한다.
- **선언적(Declarative) 접근**: '어떤 절차로 만들지(How)'가 아니라 '최종적으로 어떤 상태여야 하는지(What)'만 정의하면 도구가 알아서 프로비저닝을 수행한다.

---

### 주요 IaC 도구 비교

| 비교 항목 | Terraform | OpenTofu | Pulumi | AWS CDK | Crossplane | Ansible |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **주요 언어** | HCL | HCL | TS, Python, Go, C# | TS, Python, Go 등 | YAML (K8s CRD) | YAML |
| **패러다임** | 선언형 DSL | 선언형 DSL | 명령형 언어로 선언 모델링 | 프로그래밍 언어 -> CFN 변환 | 선언형 (K8s API) | 절차적/멱등적 선언 |
| **클라우드 범위** | 멀티클라우드 | 멀티클라우드 | 멀티클라우드 | AWS 중심 | 멀티클라우드 | 멀티 환경 (OS/Cloud) |
| **주요 목적** | 인프라 프로비저닝 | 인프라 프로비저닝 | 인프라 프로비저닝 | AWS 인프라 프로비저닝 | 클라우드 제어 플레인화 | 서버/OS 구성 관리 |
| **상태(State) 관리** | **Terraform Cloud** / `.tfstate` (S3) | `.tfstate` 파일 (암호화 지원) | SaaS (기본) or 수동 S3 | AWS 내부 관리 (State 파일 없음) | K8s `etcd` (CRD 상태) | 상태 파일 없음 (멱등성 의존) |
| **Drift 감지/복구** | SaaS 자동 감지 / `plan` | 수동/배포 시점 (`plan`) | 수동/배포 시점 | CloudFormation Drift 감지 | 지속적 자동 감지 및 자동 복원 | 실행 시점에 확인 |

#### Terraform을 채택한 이유
- 단일 클라우드(AWS) 환경에서는 CloudFormation이나 AWS CDK도 좋은 선택지이지만, 서비스 확장 과정에서의 멀티 클라우드(GCP, 온프레미스 등) 연계 유연성을 확보할 수 있다.
- 업계 사실상의 표준(De facto standard)으로서 가장 방대한 레퍼런스와 커뮤니티 생태계를 갖추고 있다.

---

## 2. Terraform 기본 문법

### 2.1 기본 골격: 블록(Block)의 구조
테라폼의 모든 코드는 블록 형태로 정의된다.

```hcl
블록타입 "블록라벨1" "블록라벨2" {
  속성키 = 속성값
}
```

- **블록 타입**: `resource`, `variable`, `provider`, `terraform` 등 어떤 종류의 선언인지 지정한다.
- **블록 라벨1**: 테라폼이 식별하는 리소스 타입 (예: `aws_vpc`).
- **블록 라벨2**: 사용자가 임의로 부여하는 식별 별칭 (예: `main`).
- **속성(Argument)**: 리소스의 세부 설정값.

---

### 2.2 테라폼 핵심 블록 타입

| 블록 타입 | 역할 | 예시 코드 |
| :--- | :--- | :--- |
| **`terraform`** | 테라폼 버전 및 백엔드(Terraform Cloud / S3) 설정 | `terraform { required_version = ">= 1.5.0" }` |
| **`provider`** | 대상 클라우드 지정 (AWS, GCP 등) | `provider "aws" { region = "us-west-2" }` |
| **`resource`** | 실제 클라우드 인프라 생성 | `resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16" }` |
| **`data`** | 이미 클라우드에 존재하는 리소스 조회 | `data "aws_ami" "ubuntu" { most_recent = true ... }` |
| **`variable`** | 외부에서 입력받는 변수 (Input) | `variable "instance_type" { default = "t3.small" }` |
| **`output`** | 배포 후 화면/CI에 노출할 결과값 (Output) | `output "ip" { value = aws_instance.web.public_ip }` |
| **`locals`** | 코드 내부에서 재사용하는 상수 및 표현식 | `locals { service_name = "my-api" }` |

---

### 2.3 참조 문법 및 유용한 표현식
- **변수 참조**: `var.변수이름`
- **리소스 속성 참조**: `리소스타입.리소스이름.속성` (예: `aws_subnet.public.id`)
- **데이터소스 참조**: `data.데이터타입.데이터이름.속성` (예: `data.aws_ami.ubuntu.id`)
- **문자열 보간**: `"${var.project_name}-vpc"`
- **삼항 연산자**: `instance_type = var.env == "prod" ? "t3.medium" : "t3.small"`
- **코드 검증 필수 명령어**:
  - `terraform fmt`: 코드 들여쓰기 및 서식을 테라폼 표준 스타일로 자동 정렬
  - `terraform validate`: 실제 배포 없이 문법 오류 및 리소스 참조 무결성 검증

---

## 3. 상태 관리(State)와 원격 백엔드: S3 vs Terraform Cloud

테라폼은 선언된 코드와 실제 배포된 인프라 간의 매핑 정보를 `terraform.tfstate`라는 상태 파일에 기록한다.

### 3.1 로컬 State의 위험성
- **동시성 충돌 (Race Condition)**: 여러 팀원이 동시에 `apply`를 실행하면 파일이 덮어씌워져 인프라 형상이 파괴될 수 있다.
- **보안 유출**: `tfstate`에는 DB 패스워드, 인스턴스 사설 IP 등 민감 데이터가 평문으로 저장되므로 Git에 커밋하면 절대 안 된다.

---

### 3.2 원격 백엔드 방식 비교

```text
[AWS S3 + DynamoDB]
  개발자 PC ──(AWS IAM 키)──> 로컬에서 plan/apply 계산 ──> S3 버킷 저장 (.tfstate)
                                                         └── DynamoDB 잠금 처리

[Terraform Cloud]
  GitHub PR/Push ──(Webhook)──> Terraform Cloud 원격 가상머신 ──> 자동 plan/apply 실행
  개발자 PC ──────(API 토큰)──┘ (AWS 키는 클라우드 콘솔에 안전하게 암호화 보관)
```

| 비교 항목 | AWS S3 + DynamoDB | Terraform Cloud (HCP Terraform) |
| :--- | :--- | :--- |
| **관리 오버헤드** | 상태용 S3 버킷, DynamoDB 테이블을 AWS에 직접 프로비저닝 필요 | **별도 인프라 구축 불필요 (클라우드 SaaS 제공)** |
| **상태 잠금 (Lock)** | DynamoDB 테이블 연동 설정 필수 | **플랫폼 자체 내장 (동시 실행 자동 대기/차단)** |
| **실행 위치** | 작업자 로컬 PC (로컬 네트워크/OS 환경 영향) | **원격 가상 환경(Remote Execution)에서 일관된 실행** |
| **보안 (AWS 키 관리)** | 모든 팀원 로컬 PC에 AWS IAM Access Key 설정 필요 | **Terraform Cloud 콘솔에만 등록하여 안전하게 은닉** |
| **Git 협업 연동** | 별도의 GitHub Actions 파이프라인 구축 필요 | **VCS(GitHub) 연동 내장 (PR 생성 시 Plan 자동 코멘트)** |
| **State 이력 및 GUI** | S3 콘솔에서 json 파일 직접 확인 | **웹 대시보드에서 배포 이력, State Diff, 롤백 지원** |

---

### 3.3 백엔드 코드 설정 비교

#### 전통적인 AWS S3 + DynamoDB 방식
```hcl
terraform {
  backend "s3" {
    bucket         = "my-service-tfstate-bucket"
    key            = "prod/terraform.tfstate"
    region         = "us-west-2"
    dynamodb_table = "my-service-tf-lock" # 동시 실행 방지 Lock
    encrypt        = true                 # KMS 암호화
  }
}
```

#### 현대적인 Terraform Cloud 방식
```hcl
terraform {
  cloud {
    organization = "my-team-org" # Terraform Cloud 조직명

    workspaces {
      name = "my-service-infra"  # 연결할 워크스페이스명
    }
  }
}
```
* 팀원은 복잡한 AWS 자격증명 없이 `terraform login` 토큰만 발급받으면 즉시 인프라 협업에 참여할 수 있다.

---

## 4. 실무 권장 디렉터리 구조 및 보안 수칙

테라폼은 디렉터리 내의 모든 `.tf` 파일을 하나로 병합 인식하므로, 가시성과 유지보수를 위해 역할별 파일 분리가 표준이다.

```text
my-service-infra/
├── provider.tf        # Terraform Cloud 백엔드 선언 및 AWS 프로바이더
├── variables.tf       # 입력 변수 선언 (기본값 설정)
├── outputs.tf         # 배포 결과물 정의 (EC2 공인 IP, CDN URL 등)
├── vpc.tf             # VPC, 서브넷(2b), 인터넷 게이트웨이, 라우팅 테이블
├── security.tf        # 보안 그룹 (main_sg, judger_sg 망 분리)
├── ec2_main.tf        # 메인 웹/API 서버 (Docker 환경 자동 부팅)
├── ec2_worker.tf      # 백그라운드 연산/작업 서버 (고성능 컴퓨팅 인스턴스)
└── frontend.tf        # S3 정적 버킷 + CloudFront CDN + OAC 보안 통신
```

### 보안 관리 수칙
1. **AWS Access Key의 로컬 제거**: AWS 키는 팀원 개인 PC가 아니라, **Terraform Cloud Workspace의 `Variables (Environment Variables)`**에 `sensitive=true`로 안전하게 등록한다.
2. **필수 `.gitignore` 등록**:
   ```gitignore
   *.tfstate
   *.tfstate.*
   *.tfvars
   .terraform/
   .terraform.lock.hcl
   ```

---

## 5. 테라폼 프로비저닝 명령어 및 협업 워크플로우

### 5.1 프로비저닝 기본 4단계 명령어
1. **`terraform init`**: 프로바이더 플러그인 다운로드 및 원격 백엔드 워크스페이스 연결.
2. **`terraform plan`**: 실제 인프라 변경 없이 코드와 클라우드 상태의 차이(Diff)를 사전 시뮬레이션.
3. **`terraform apply`**: 계획된 변경 사항을 실제 AWS API로 호출하여 프로비저닝 수행.
4. **`terraform destroy`**: 생성된 모든 인프라를 역순으로 안전하게 전체 삭제.

---

### 5.2 Terraform Cloud VCS-Driven 협업 워크플로우 (PR 기반)

GitHub 저장소와 Terraform Cloud를 연동하면 **코드 리뷰 기반의 안전한 GitOps 배포 파이프라인**을 운영할 수 있다.

```text
[개발자] ──(1. Feature 브랜치 수정 후 PR 생성)──> [GitHub 저장소]
                                                       │
                                             (2. Webhook 트리거)
                                                       │
                                                       ▼
[GitHub PR 코멘트] <──(3. Speculative Plan 리포트)── [Terraform Cloud]
        │
(4. 팀원 코드 리뷰 및 PR Merge)
        │
        ▼
[GitHub main 브랜치] ──(5. Merge Webhook 전송)───> [Terraform Cloud]
                                                       │
                                             (6. 원격 apply 자동 실행)
                                                       │
                                                       ▼
                                               [AWS 클라우드 인프라]
```

1. **PR 생성 (Speculative Plan)**:
   - 인프라 코드를 수정하고 PR을 생성하면, Terraform Cloud가 자동으로 `plan`을 수행하고 그 결과를 GitHub PR 코멘트로 달아준다.
   - 실제로 인프라가 배포되기 전에 어떤 리소스가 생성/삭제되는지 팀원 전체가 검토할 수 있다.
2. **PR 머지 (자동 Apply)**:
   - PR이 승인되어 `main`에 머지되면, Terraform Cloud가 원격 러너에서 자동으로 `terraform apply`를 실행하여 AWS에 실시간 반영한다.
   - 로컬 작업자의 실수나 네트워크 단절로 인한 배포 실패 위험이 원천 차단된다.

---

## 6. 실전 AWS 클라우드 인프라 테라폼 코드 분석

### 6.1 전체 인프라 아키텍처 다이어그램

```text
[ 외부 사용자 브라우저 ]                    [ 인프라 관리자 ]
         │ (HTTPS 443)                           │ (SSH 22)
         ▼                                       │
┌────────────────────────────────────────────────┼────────────────────────────────────────┐
│ AWS Cloud (오레곤 리전: us-west-2)             │                                        │
│                                                │                                        │
│  [프론트엔드 호스팅 계층]                      │                                        │
│   CloudFront CDN                               │                                        │
│         │ (OAC SigV4 보안 통신)                 │                                        │
│         ▼                                      │                                        │
│   S3 정적 웹 버킷 (Private)                     │                                        │
│                                                │                                        │
│  [VPC 네트워크 계층: 10.0.0.0/16]              │                                        │
│   인터넷 게이트웨이 (IGW) ─────────────────────┼────────────────────────┐               │
│         │                                      ▼                        ▼               │
│   ┌─────┴───────────────────────────────────────────────────────────────────┐   │
│   │ Public Subnet (10.0.1.0/24, us-west-2b)                                 │   │
│   │                                                                         │   │
│   │   ┌───────────────────────────┐          ┌──────────────────────────┐   │   │
│   │   │ 메인 서버 (t3.small)      │          │ 작업/연산 서버           │   │   │
│   │   │ - Web API / Backend       │ ───────> │ (c7i-flex.large / c6i)   │   │   │
│   │   │ - Docker 컨테이너 구동    │ 내부3000 │ - 백그라운드 연산 처리   │   │   │
│   │   │ - Public IP 부여          │ (망분리) │ - 메인 서버 트래픽만 인가│   │   │
│   │   └───────────────────────────┘          └──────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

### 6.2 `provider.tf`
Terraform Cloud 백엔드 연동 설정과 AWS 프로바이더를 정의한다.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  # Terraform Cloud 원격 백엔드
  cloud {
    organization = "my-team-org"

    workspaces {
      name = "my-service-infra"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

---

### 6.3 `variables.tf`
인프라 전반에서 재사용할 기본 변수들을 선언한다.

```hcl
variable "aws_region" {
  description = "AWS region to deploy resources"
  type        = string
  default     = "us-west-2"
}

variable "project_name" {
  description = "Project name for resource naming"
  type        = string
  default     = "my-service"
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidr" {
  description = "CIDR block for the public subnet"
  type        = string
  default     = "10.0.1.0/24"
}

variable "key_name" {
  description = "Name of the existing key pair to use for EC2 instances"
  type        = string
  default     = "my-service-key-pair"
}
```

---

### 6.4 `vpc.tf`
가상 사설망(VPC), 인터넷 게이트웨이, 서브넷(us-west-2b), 라우팅 테이블을 프로비저닝한다.

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "${var.project_name}-vpc"
  }
}

resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project_name}-igw"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = "${var.aws_region}b"
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-public-subnet-2b"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gw.id
  }

  tags = {
    Name = "${var.project_name}-public-route-table"
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

---

### 6.5 `security.tf`
보안 그룹(Security Group)을 통해 방화벽 규칙을 적용한다. 작업 서버는 오직 메인 서버의 내부 트래픽만 인가하여 안전하게 격리한다.

```hcl
# 1. 메인 웹 서버 보안 그룹
resource "aws_security_group" "main_sg" {
  name        = "${var.project_name}-main-sg"
  description = "Security group for main server"
  vpc_id      = aws_vpc.main.id

  # HTTP (80)
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # HTTPS (443)
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # SSH (22)
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project_name}-main-sg"
  }
}

# 2. 백그라운드 작업/연산 서버 보안 그룹 (내부 격리)
resource "aws_security_group" "worker_sg" {
  name        = "${var.project_name}-worker-sg"
  description = "Security group for worker server"
  vpc_id      = aws_vpc.main.id

  # Main 서버(main_sg)로부터의 내부 3000번 포트 요청만 허용
  ingress {
    description     = "Allow API request from main server"
    from_port       = 3000
    to_port         = 3000
    protocol        = "tcp"
    security_groups = [aws_security_group.main_sg.id]
  }

  # 관리자 SSH 접속 (22)
  ingress {
    description = "Allow SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project_name}-worker-sg"
  }
}
```

---

### 6.6 `ec2_main.tf`
웹 애플리케이션 백엔드가 구동될 메인 서버 인스턴스이다. 부팅 시 `user_data`를 통해 Docker 런타임을 무인 설치한다.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical 공식 계정

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "main_server" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.small"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.main_sg.id]
  key_name               = var.key_name

  root_block_device {
    volume_size           = 30
    volume_type           = "gp3"
    delete_on_termination = true
  }

  tags = {
    Name = "${var.project_name}-main-server"
  }

  # 인스턴스 최초 기동 시 Docker 원클릭 무인 설치
  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y curl git
              curl -fsSL https://get.docker.com -o get-docker.sh
              sh get-docker.sh
              usermod -aG docker ubuntu
              systemctl enable docker
              systemctl start docker
              EOF
}
```

---

### 6.7 `ec2_worker.tf`
독립적인 대규모 연산 작업을 전담하는 고성능 컴퓨팅 인스턴스이다.

```hcl
resource "aws_instance" "worker_server" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "c7i-flex.large" # 필요에 따라 c6i.large 등으로 유연하게 교체 가능
  subnet_id              = aws_subnet.public.id
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.worker_sg.id]

  root_block_device {
    volume_size           = 30
    volume_type           = "gp3"
    delete_on_termination = true
  }

  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y curl git
              curl -fsSL https://get.docker.com -o get-docker.sh
              sh get-docker.sh
              usermod -aG docker ubuntu
              systemctl enable docker
              systemctl start docker
              EOF

  tags = {
    Name = "${var.project_name}-worker-instance"
  }
}
```

---

### 6.8 `frontend.tf`
React/Vue 등 SPA 빌드 결과물을 전 세계 엣지에 안전하고 빠르게 배포하기 위한 서버리스 호스팅 구성이다.
- **CloudFront OAC (Origin Access Control)**: S3 버킷을 Public으로 열지 않고 오직 CloudFront 배포망만을 통과하도록 SigV4 보안 접근 권한을 적용한다.
- **SPA 새로고침 에러 방지**: 서브 경로에서 새로고침 시 발생하는 403/404 에러를 `/index.html`로 리다이렉션하여 200 정상 응답을 반환한다.

```hcl
# 1. 프론트엔드 정적 파일 저장용 Private S3 버킷
resource "aws_s3_bucket" "frontend_bucket" {
  bucket_prefix = "${lower(var.project_name)}-frontend-"
  force_destroy = true

  tags = {
    Name = "${var.project_name}-frontend-bucket"
  }
}

# 2. CloudFront Origin Access Control (OAC)
resource "aws_cloudfront_origin_access_control" "oac" {
  name                              = "${var.project_name}-oac"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

# 3. CloudFront CDN 배포
resource "aws_cloudfront_distribution" "frontend_cdn" {
  enabled             = true
  default_root_object = "index.html"

  origin {
    domain_name              = aws_s3_bucket.frontend_bucket.bucket_regional_domain_name
    origin_id                = "S3Origin"
    origin_access_control_id = aws_cloudfront_origin_access_control.oac.id
  }

  default_cache_behavior {
    allowed_methods  = ["GET", "HEAD"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "S3Origin"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    viewer_protocol_policy = "redirect-to-https"
    min_ttl                = 0
    default_ttl            = 3600
    max_ttl                = 86400
  }

  # React SPA 라우팅 지원 (새로고침 시 404/403 방지)
  custom_error_response {
    error_code         = 403
    response_code      = 200
    response_page_path = "/index.html"
  }
  custom_error_response {
    error_code         = 404
    response_code      = 200
    response_page_path = "/index.html"
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }

  tags = {
    Name = "${var.project_name}-frontend-cdn"
  }
}

# 4. S3 버킷 정책 (CloudFront OAC 전용 읽기 허용)
resource "aws_s3_bucket_policy" "frontend_policy" {
  bucket = aws_s3_bucket.frontend_bucket.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "AllowCloudFrontServicePrincipalReadOnly"
        Effect    = "Allow"
        Principal = {
          Service = "cloudfront.amazonaws.com"
        }
        Action   = "s3:GetObject"
        Resource = "${aws_s3_bucket.frontend_bucket.arn}/*"
        Condition = {
          StringEquals = {
            "AWS:SourceArn" = aws_cloudfront_distribution.frontend_cdn.arn
          }
        }
      }
    ]
  })
}
```

---

### 6.9 `outputs.tf`
배포 직후 CI/CD 파이프라인이나 개발자가 확인해야 할 핵심 결과값들을 정의한다.

```hcl
output "main_server_public_ip" {
  description = "메인 서버 공인 IP (SSH 접속 및 웹 접속용)"
  value       = aws_instance.main_server.public_ip
}

output "worker_server_private_ip" {
  description = "작업 서버 사설 IP (메인 서버에서 호출할 내부 주소)"
  value       = aws_instance.worker_server.private_ip
}

output "frontend_s3_bucket" {
  description = "정적 빌드 파일을 업로드할 S3 버킷 이름"
  value       = aws_s3_bucket.frontend_bucket.id
}

output "frontend_cdn_url" {
  description = "사용자가 접속할 CloudFront CDN 배포 주소"
  value       = "https://${aws_cloudfront_distribution.frontend_cdn.domain_name}"
}
```

---

### 6.10 실제 운영 명령어 가이드

#### 1. 초기 인증 및 워크스페이스 연결
```bash
# 1. Terraform Cloud API 토큰 발급 및 로컬 등록
terraform login

# 2. 클라우드 워크스페이스 상태 초기화
terraform init
```

#### 2. 코드 검증
```bash
# 코드 포맷 자동 정렬 및 유효성 검사
terraform fmt
terraform validate
```

#### 3. 일상적인 협업 배포 (VCS-Driven GitOps)
1. Git Feature 브랜치에서 인프라 코드 작성
2. GitHub 저장소에 푸시 후 Pull Request(PR) 생성
3. **Terraform Cloud가 자동으로 PR 코멘트에 인프라 변경 계획(`plan`) 리포트 등록**
4. 팀원 코드 리뷰 및 승인 후 `main` 브랜치로 PR Merge
5. **Terraform Cloud가 원격 러너에서 자동으로 AWS 프로비저닝(`apply`) 완료**