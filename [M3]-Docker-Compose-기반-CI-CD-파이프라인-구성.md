### github actions CI.yml

```yaml
name: Backend CI

on:
  pull_request:
    branches:
      - main
    types:
      - opened
      - synchronize
      - reopened
      - ready_for_review

permissions:
  contents: read

concurrency:
  group: backend-ci-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  test-and-build:
    name: Test and verify Docker image
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "21"
          cache: gradle

      - name: Grant Gradle wrapper permission
        run: chmod +x ./gradlew

      - name: Run tests
        run: ./gradlew test --no-daemon

      - name: Verify Docker image build
        env:
          IMAGE_TAG: ci-${{ github.sha }}
        run: |
          docker build \
            --tag "cosmos-backend:${IMAGE_TAG}" \
            .
```

### github actions CD.yml

```yaml
name: Backend CD

on:
  push:
    branches:
      - main

permissions:
  contents: read

concurrency:
  group: backend-production
  cancel-in-progress: false

jobs:
  deploy:
    name: Build, push and deploy
    runs-on: ubuntu-latest
    timeout-minutes: 30
    environment: production

    env:
      IMAGE_REPOSITORY: ${{ secrets.DOCKERHUB_USERNAME }}/${{ vars.DOCKERHUB_REPOSITORY }}
      IMAGE_TAG: ${{ github.sha }}

    steps:
      - name: Checkout merged commit
        uses: actions/checkout@v4
        with:
          ref: ${{ github.sha }}
          persist-credentials: false

      - name: Validate deployment settings
        env:
          DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
          DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
          EC2_HOST: ${{ secrets.EC2_HOST }}
          EC2_USER: ${{ secrets.EC2_USER }}
          EC2_SSH_PRIVATE_KEY: ${{ secrets.EC2_SSH_PRIVATE_KEY }}
          EC2_KNOWN_HOSTS: ${{ secrets.EC2_KNOWN_HOSTS }}
          DOCKERHUB_REPOSITORY: ${{ vars.DOCKERHUB_REPOSITORY }}
        run: |
          set -euo pipefail

          : "${DOCKERHUB_USERNAME:?DOCKERHUB_USERNAME is required}"
          : "${DOCKERHUB_TOKEN:?DOCKERHUB_TOKEN is required}"
          : "${DOCKERHUB_REPOSITORY:?DOCKERHUB_REPOSITORY is required}"
          : "${EC2_HOST:?EC2_HOST is required}"
          : "${EC2_USER:?EC2_USER is required}"
          : "${EC2_SSH_PRIVATE_KEY:?EC2_SSH_PRIVATE_KEY is required}"
          : "${EC2_KNOWN_HOSTS:?EC2_KNOWN_HOSTS is required}"

          if [[ ! "${IMAGE_TAG}" =~ ^[0-9a-f]{40}$ ]]; then
            echo "IMAGE_TAG must be a 40-character Git SHA."
            exit 1
          fi

      - name: Log in to Docker Hub
        env:
          DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
        run: |
          set -euo pipefail

          printf '%s' "${DOCKERHUB_TOKEN}" |
            docker login \
              --username "${{ secrets.DOCKERHUB_USERNAME }}" \
              --password-stdin

      - name: Build backend image
        run: |
          set -euo pipefail

          docker build \
            --pull \
            --tag "${IMAGE_REPOSITORY}:${IMAGE_TAG}" \
            .

      - name: Push SHA image
        run: |
          set -euo pipefail

          docker push "${IMAGE_REPOSITORY}:${IMAGE_TAG}"

      - name: Configure SSH
        env:
          EC2_SSH_PRIVATE_KEY: ${{ secrets.EC2_SSH_PRIVATE_KEY }}
          EC2_KNOWN_HOSTS: ${{ secrets.EC2_KNOWN_HOSTS }}
        run: |
          set -euo pipefail

          install -d -m 700 "${HOME}/.ssh"

          printf '%s\n' "${EC2_SSH_PRIVATE_KEY}" \
            > "${RUNNER_TEMP}/ec2_key"

          printf '%s\n' "${EC2_KNOWN_HOSTS}" \
            > "${HOME}/.ssh/known_hosts"

          chmod 600 "${RUNNER_TEMP}/ec2_key"
          chmod 600 "${HOME}/.ssh/known_hosts"

      - name: Deploy to EC2
        env:
          EC2_HOST: ${{ secrets.EC2_HOST }}
          EC2_USER: ${{ secrets.EC2_USER }}
        run: |
          set -euo pipefail

          ssh \
            -i "${RUNNER_TEMP}/ec2_key" \
            -o BatchMode=yes \
            -o StrictHostKeyChecking=yes \
            -o ConnectTimeout=10 \
            -o ServerAliveInterval=30 \
            -o ServerAliveCountMax=3 \
            "${EC2_USER}@${EC2_HOST}" \
            "/opt/cosmos/[deploy.sh](http://deploy.sh/) '${IMAGE_REPOSITORY}:${IMAGE_TAG}'"

      - name: Log out from Docker Hub
        if: always()
        run: |
          docker logout >/dev/null 2>&1 || true
```

### deploy.sh

<aside>
💡

1. 입력값과 서버 환경 검증
2. 중복 배포 방지
3. 현재 활성 색상(blue/green) 확인
4. 임시 swap 활성화
5. 반대 색상으로 컨테이너 실행
6. Actuator 확인 후 Nginx 전환
7. 이전 컨테이너 제거 후 swap 해제
</aside>

blue → 8080

green → 8081

- 코드
    
    ```bash
    #!/usr/bin/env bash
    
    set -Eeuo pipefail
    
    readonly DEPLOY_DIR="/opt/cosmos"
    readonly ENV_FILE="${DEPLOY_DIR}/.env"
    
    readonly STATE_DIR="/var/lib/cosmos-deploy"
    readonly STATE_FILE="${STATE_DIR}/active-color"
    readonly LOCK_FILE="${STATE_DIR}/deploy.lock"
    
    readonly UPSTREAM_FILE="${DEPLOY_DIR}/nginx/conf.d/backend-upstream.conf"
    readonly UPSTREAM_BACKUP="${STATE_DIR}/backend-upstream.backup"
    
    readonly SWAP_FILE="${STATE_DIR}/deploy.swap"
    readonly SWAP_SIZE="${SWAP_SIZE:-2G}"
    readonly SWAP_MARGIN_KB="${SWAP_MARGIN_KB:-262144}"
    
    readonly HEALTH_RETRIES="${HEALTH_RETRIES:-30}"
    readonly HEALTH_INTERVAL="${HEALTH_INTERVAL:-5}"
    readonly STABILIZATION_SECONDS="${STABILIZATION_SECONDS:-10}"
    readonly STOP_TIMEOUT="${STOP_TIMEOUT:-30}"
    
    NEW_IMAGE="${1:-}"
    
    ACTIVE_COLOR=""
    TARGET_COLOR=""
    ACTIVE_PORT=""
    TARGET_PORT=""
    
    TARGET_STARTED=0
    NGINX_SWITCHED=0
    DEPLOY_SUCCEEDED=0
    MANAGE_DEPLOY_SWAP=0
    
    log() {
        printf '[%s] %s\n' \
            "$(date '+%Y-%m-%d %H:%M:%S')" \
            "$*"
    }
    
    fail() {
        log "ERROR: $*"
        exit 1
    }
    
    port_for_color() {
        case "$1" in
            blue) printf '8080\n' ;;
            green) printf '8081\n' ;;
            *) return 1 ;;
        esac
    }
    
    container_for_color() {
        printf 'cosmos-backend-%s\n' "$1"
    }
    
    project_for_color() {
        printf 'cosmos-%s\n' "$1"
    }
    
    compose_for_color() {
        local color="$1"
        local image="$2"
    
        shift 2
    
        DEPLOY_COLOR="${color}" \
        BACKEND_PORT="$(port_for_color "${color}")" \
        BACKEND_IMAGE="${image}" \
            docker compose \
                --project-directory "${DEPLOY_DIR}" \
                --project-name "$(project_for_color "${color}")" \
                --env-file "${ENV_FILE}" \
                "$@"
    }
    
    container_is_running() {
        local container_name
    
        container_name="$(container_for_color "$1")"
    
        [[ "$(
            docker inspect \
                --format '{{.State.Running}}' \
                "${container_name}" 2>/dev/null || true
        )" == "true" ]]
    }
    
    current_container_image() {
        local container_name
    
        container_name="$(container_for_color "$1")"
    
        docker inspect \
            --format '{{.Config.Image}}' \
            "${container_name}" 2>/dev/null || true
    }
    
    swap_is_active() {
        sudo -n swapon --show=NAME --noheadings 2>/dev/null |
            awk '{$1=$1};1' |
            grep -Fxq "${SWAP_FILE}"
    }
    
    prepare_swap() {
        if swap_is_active; then
            log "기존 배포용 swap을 재사용합니다."
            MANAGE_DEPLOY_SWAP=1
            return
        fi
    
        log "임시 swap을 생성합니다: ${SWAP_SIZE}"
    
        if [[ ! -f "${SWAP_FILE}" ]]; then
            sudo -n fallocate \
                --length "${SWAP_SIZE}" \
                "${SWAP_FILE}"
        fi
    
        sudo -n chmod 600 "${SWAP_FILE}"
        sudo -n mkswap "${SWAP_FILE}" >/dev/null
        sudo -n swapon "${SWAP_FILE}"
    
        MANAGE_DEPLOY_SWAP=1
    
        log "임시 swap이 활성화되었습니다."
        free -h
    }
    
    swap_used_kb() {
        local used_bytes
    
        used_bytes="$(
            sudo -n swapon \
                --show=NAME,USED \
                --bytes \
                --noheadings 2>/dev/null |
            awk -v target="${SWAP_FILE}" \
                '$1 == target {print $2}'
        )"
    
        used_bytes="${used_bytes:-0}"
    
        printf '%s\n' "$((used_bytes / 1024))"
    }
    
    memory_available_kb() {
        awk '/^MemAvailable:/ {print $2}' /proc/meminfo
    }
    
    cleanup_swap() {
        local attempt
        local available_kb
        local used_kb
        local required_kb
    
        if [[ "${MANAGE_DEPLOY_SWAP}" -ne 1 ]]; then
            return
        fi
    
        if ! swap_is_active; then
            return
        fi
    
        for attempt in $(seq 1 12); do
            available_kb="$(memory_available_kb)"
            used_kb="$(swap_used_kb)"
            required_kb="$((used_kb + SWAP_MARGIN_KB))"
    
            if (( available_kb >= required_kb )); then
                log "임시 swap을 해제합니다."
    
                if sudo -n swapoff "${SWAP_FILE}"; then
                    sudo -n rm -f "${SWAP_FILE}"
                    log "임시 swap이 제거되었습니다."
                    return
                fi
            fi
    
            log "메모리 회수 대기 중: ${attempt}/12"
            sleep 5
        done
    
        log "WARNING: 메모리 부족으로 배포용 swap을 유지합니다."
        log "경로: ${SWAP_FILE}"
    }
    
    detect_active_color() {
        local saved_color
    
        if [[ -f "${STATE_FILE}" ]]; then
            saved_color="$(
                tr -d '[:space:]' < "${STATE_FILE}"
            )"
    
            case "${saved_color}" in
                blue|green)
                    if container_is_running "${saved_color}"; then
                        ACTIVE_COLOR="${saved_color}"
                        ACTIVE_PORT="$(port_for_color "${ACTIVE_COLOR}")"
                        return
                    fi
    
                    fail "상태 파일의 활성 컨테이너가 실행 중이지 않습니다."
                    ;;
                *)
                    fail "활성 색상 상태가 올바르지 않습니다: ${saved_color}"
                    ;;
            esac
        fi
    
        if [[ -f "${UPSTREAM_FILE}" ]]; then
            if grep -q 'cosmos-backend-blue:8080' "${UPSTREAM_FILE}" &&
                container_is_running blue; then
                ACTIVE_COLOR="blue"
                ACTIVE_PORT="8080"
                return
            fi
    
            if grep -q 'cosmos-backend-green:8081' "${UPSTREAM_FILE}" &&
                container_is_running green; then
                ACTIVE_COLOR="green"
                ACTIVE_PORT="8081"
                return
            fi
        fi
    
        if container_is_running blue &&
            ! container_is_running green; then
            ACTIVE_COLOR="blue"
            ACTIVE_PORT="8080"
            return
        fi
    
        if container_is_running green &&
            ! container_is_running blue; then
            ACTIVE_COLOR="green"
            ACTIVE_PORT="8081"
            return
        fi
    
        if ! container_is_running blue &&
            ! container_is_running green; then
            # 최초 배포
            ACTIVE_COLOR=""
            ACTIVE_PORT=""
            return
        fi
    
        fail "Blue와 Green이 모두 실행 중이며 활성 색상을 판단할 수 없습니다."
    }
    
    select_target_color() {
        case "${ACTIVE_COLOR}" in
            blue)
                TARGET_COLOR="green"
                ;;
            green)
                TARGET_COLOR="blue"
                ;;
            "")
                TARGET_COLOR="blue"
                ;;
            *)
                fail "지원하지 않는 활성 색상입니다: ${ACTIVE_COLOR}"
                ;;
        esac
    
        TARGET_PORT="$(port_for_color "${TARGET_COLOR}")"
    
        log "현재 활성 색상: ${ACTIVE_COLOR:-없음}"
        log "신규 배포 색상: ${TARGET_COLOR}"
        log "신규 컨테이너 포트: ${TARGET_PORT}"
    }
    
    start_target_container() {
        log "이미지를 가져옵니다: ${NEW_IMAGE}"
    
        compose_for_color \
            "${TARGET_COLOR}" \
            "${NEW_IMAGE}" \
            pull backend
    
        log "${TARGET_COLOR} 컨테이너를 실행합니다."
    
        compose_for_color \
            "${TARGET_COLOR}" \
            "${NEW_IMAGE}" \
            up \
            --detach \
            --no-deps \
            --force-recreate \
            backend
    
        TARGET_STARTED=1
    }
    
    actuator_response() {
        docker exec cosmos-nginx \
            wget \
            --quiet \
            --timeout=3 \
            --output-document=- \
            "http://cosmos-backend-${TARGET_COLOR}:${TARGET_PORT}/actuator/health/readiness" \
            2>/dev/null || true
    }
    
    wait_for_readiness() {
        local attempt
        local response
    
        for attempt in $(seq 1 "${HEALTH_RETRIES}"); do
            response="$(actuator_response)"
    
            if printf '%s' "${response}" |
                grep -Eq '"status"[[:space:]]*:[[:space:]]*"UP"'; then
                log "Actuator readiness 확인 성공"
                return
            fi
    
            log "readiness 대기 중: ${attempt}/${HEALTH_RETRIES}"
            sleep "${HEALTH_INTERVAL}"
        done
    
        fail "신규 컨테이너가 준비되지 않았습니다."
    }
    
    write_upstream() {
        local color="$1"
        local port
        local temporary_file
    
        port="$(port_for_color "${color}")"
    
        temporary_file="$(
            mktemp \
                "${DEPLOY_DIR}/nginx/conf.d/.backend-upstream.XXXXXX"
        )"
    
        {
            printf 'upstream backend_active {\n'
            printf '    server cosmos-backend-%s:%s;\n' \
                "${color}" \
                "${port}"
            printf '    keepalive 32;\n'
            printf '}\n'
        } > "${temporary_file}"
    
        chmod 644 "${temporary_file}"
    
        # conf.d 디렉터리가 bind mount되어 있으므로
        # 원자적 파일 교체가 Nginx 컨테이너에도 반영된다.
        mv -f "${temporary_file}" "${UPSTREAM_FILE}"
    }
    
    switch_nginx() {
        log "Nginx upstream을 ${TARGET_COLOR}으로 전환합니다."
    
        if [[ -f "${UPSTREAM_FILE}" ]]; then
            cp -f "${UPSTREAM_FILE}" "${UPSTREAM_BACKUP}"
        else
            rm -f "${UPSTREAM_BACKUP}"
        fi
    
        write_upstream "${TARGET_COLOR}"
    
        if ! docker exec cosmos-nginx nginx -t; then
            if [[ -f "${UPSTREAM_BACKUP}" ]]; then
                cp -f "${UPSTREAM_BACKUP}" "${UPSTREAM_FILE}"
            fi
    
            fail "Nginx 설정 검증 실패"
        fi
    
        docker exec cosmos-nginx nginx -s reload
    
        NGINX_SWITCHED=1
    
        log "Nginx reload가 완료되었습니다."
    }
    
    verify_after_switch() {
        log "${STABILIZATION_SECONDS}초 동안 신규 버전을 관찰합니다."
        sleep "${STABILIZATION_SECONDS}"
    
        wait_for_readiness
    }
    
    save_active_color() {
        local temporary_file
    
        temporary_file="$(
            mktemp "${STATE_DIR}/.active-color.XXXXXX"
        )"
    
        printf '%s\n' "${TARGET_COLOR}" > "${temporary_file}"
        chmod 600 "${temporary_file}"
    
        mv -f "${temporary_file}" "${STATE_FILE}"
    }
    
    remove_color() {
        local color="$1"
        local image="$2"
    
        if [[ -z "${color}" ]]; then
            return
        fi
    
        log "${color} 컨테이너를 제거합니다."
    
        compose_for_color \
            "${color}" \
            "${image}" \
            stop \
            --timeout "${STOP_TIMEOUT}" \
            backend || true
    
        compose_for_color \
            "${color}" \
            "${image}" \
            rm \
            --force \
            backend || true
    }
    
    restore_nginx() {
        if [[ "${NGINX_SWITCHED}" -ne 1 ]]; then
            return
        fi
    
        if [[ ! -f "${UPSTREAM_BACKUP}" ]]; then
            log "CRITICAL: 복구할 Nginx 설정이 없습니다."
            return
        fi
    
        log "Nginx를 이전 upstream으로 복구합니다."
    
        cp -f "${UPSTREAM_BACKUP}" "${UPSTREAM_FILE}"
    
        if docker exec cosmos-nginx nginx -t; then
            docker exec cosmos-nginx nginx -s reload
            log "Nginx rollback이 완료되었습니다."
        else
            log "CRITICAL: Nginx rollback 설정 검증 실패"
        fi
    }
    
    rollback_deployment() {
        local target_image
    
        restore_nginx
    
        if [[ "${TARGET_STARTED}" -eq 1 ]]; then
            target_image="$(
                current_container_image "${TARGET_COLOR}"
            )"
    
            remove_color \
                "${TARGET_COLOR}" \
                "${target_image:-${NEW_IMAGE}}"
        fi
    }
    
    on_exit() {
        local exit_code=$?
    
        # cleanup 중 EXIT trap이 다시 실행되는 것을 방지한다.
        trap - EXIT INT TERM
        set +e
    
        if [[ "${exit_code}" -ne 0 ||
              "${DEPLOY_SUCCEEDED}" -ne 1 ]]; then
            log "배포 실패를 감지했습니다."
            rollback_deployment
        fi
    
        # 성공 시에는 이전 컨테이너가 제거된 상태이고,
        # 실패 시에는 신규 컨테이너가 제거된 상태다.
        cleanup_swap
    
        rm -f "${UPSTREAM_BACKUP}"
    
        if [[ "${exit_code}" -eq 0 &&
              "${DEPLOY_SUCCEEDED}" -eq 1 ]]; then
            log "배포 완료: ${NEW_IMAGE}"
            exit 0
        fi
    
        log "배포 실패: 기존 버전을 유지합니다."
        exit "${exit_code}"
    }
    
    validate_environment() {
        [[ -n "${NEW_IMAGE}" ]] ||
            fail "사용법: $0 <docker-image:40자리-sha>"
    
        [[ "${NEW_IMAGE}" =~ :[0-9a-fA-F]{40}$ ]] ||
            fail "이미지 태그는 40자리 Git SHA여야 합니다."
    
        [[ -f "${ENV_FILE}" ]] ||
            fail ".env 파일을 찾을 수 없습니다: ${ENV_FILE}"
    
        [[ -f "${DEPLOY_DIR}/compose.yaml" ]] ||
            fail "compose.yaml을 찾을 수 없습니다."
    
        [[ -d "${DEPLOY_DIR}/nginx/conf.d" ]] ||
            fail "nginx/conf.d 디렉터리를 찾을 수 없습니다."
    
        command -v docker >/dev/null ||
            fail "docker 명령을 찾을 수 없습니다."
    
        command -v flock >/dev/null ||
            fail "flock 명령을 찾을 수 없습니다."
    
        docker compose version >/dev/null ||
            fail "Docker Compose plugin을 사용할 수 없습니다."
    
        docker inspect cosmos-nginx >/dev/null 2>&1 ||
            fail "cosmos-nginx 컨테이너가 없습니다."
    
        sudo -n true ||
            fail "비대화식 sudo 권한이 필요합니다."
    }
    
    main() {
        validate_environment
    
        sudo -n install \
            -d \
            -o "$(id -u)" \
            -g "$(id -g)" \
            -m 700 \
            "${STATE_DIR}"
    
        exec 9>"${LOCK_FILE}"
    
        flock -n 9 ||
            fail "다른 배포가 이미 실행 중입니다."
    
        cd "${DEPLOY_DIR}"
    
        trap on_exit EXIT
        trap 'exit 130' INT TERM
    
        detect_active_color
        select_target_color
        prepare_swap
        start_target_container
        wait_for_readiness
        switch_nginx
        verify_after_switch
        save_active_color
    
        if [[ -n "${ACTIVE_COLOR}" ]]; then
            old_image="$(
                current_container_image "${ACTIVE_COLOR}"
            )"
    
            remove_color \
                "${ACTIVE_COLOR}" \
                "${old_image:-${NEW_IMAGE}}"
        fi
    
        DEPLOY_SUCCEEDED=1
    }
    
    main "$@"
    ```
    

필요한 github 환경변수 설정

```bash
Secrets
├─ DOCKERHUB_USERNAME
├─ DOCKERHUB_TOKEN
├─ EC2_HOST
├─ EC2_USER
├─ EC2_SSH_PRIVATE_KEY
└─ EC2_KNOWN_HOSTS

Variables
└─ DOCKERHUB_REPOSITORY
```

- Fastapi CICD
    
    ### CI.yml
    
    ```yaml
    name: AI Server (FastAPI) CI Pipeline
    
    on:
      pull_request:
        branches: [ develop, dev, main ]
        types: [ opened, synchronize, reopened ]
      push:
        branches: [ main ]
    
    concurrency:
      group: fastapi-ci-${{ github.workflow }}-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    jobs:
      validate-and-build:
        name: FastAPI Lint, Test & Docker Image Build
        runs-on: ubuntu-latest
        timeout-minutes: 10
    
        steps:
          - name: Checkout repository
            uses: actions/checkout@v4
            with:
              fetch-depth: 2
    
          - name: Set up Python 3.11
            uses: actions/setup-python@v5
            with:
              python-version: "3.11"
              cache: "pip"
    
          - name: Install dependencies
            run: |
              python -m pip install --upgrade pip
              if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
              pip install ruff mypy pytest pytest-asyncio httpx
    
          - name: Run Ruff (Linter)
            run: ruff check .
    
          - name: Run mypy (Type Checker)
            run: mypy . --ignore-missing-imports || echo "mypy warning (non-blocking)"
    
          - name: Run Unit Tests
            run: |
              if [ -d tests ]; then
                pytest -v
              else
                echo "테스트 디렉터리가 없어 테스트 단계를 스킵합니다."
              fi
    
          - name: Syntax & App Startup Verification
            run: |
              python -m compileall .
              if [ -f main.py ]; then
                python -c "import main; print('FastAPI instance loaded successfully')"
              fi
    
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v3
    
          # PR 단계: 단순 빌드 검증 (Push 없음)
          - name: Docker Build Verification (PR Only)
            if: github.event_name == 'pull_request' && github.base_ref != 'main'
            run: |
              echo ">> PR 빌드 검증: Push 없이 이미지 빌드만 확인합니다."
              docker build -t fastapi-test:${{ github.sha }} .
    
          # main 머지 시: Docker Hub 로그인 & 원격 Push
          - name: Login to Docker Hub
            if: github.ref == 'refs/heads/main' || (github.event_name == 'pull_request' && github.base_ref == 'main')
            uses: docker/login-action@v3
            with:
              username: ${{ secrets.DOCKERHUB_USERNAME }}
              password: ${{ secrets.DOCKERHUB_TOKEN }}
    
          - name: Build and Push Docker Image (main)
            if: github.ref == 'refs/heads/main' || (github.event_name == 'pull_request' && github.base_ref == 'main')
            uses: docker/build-push-action@v5
            with:
              context: .
              file: ./Dockerfile
              push: true
              tags: |
                ${{ secrets.DOCKERHUB_USERNAME }}/cosmos-ai:${{ github.sha }}
                ${{ secrets.DOCKERHUB_USERNAME }}/cosmos-ai:latest
              cache-from: type=gha
              cache-to: type=gha,mode=max
    ```
    
    ### CD.yml
    
    ```yaml
    name: AI Server (FastAPI) CD Pipeline (Blue/Green)
    
    on:
      workflow_run:
        workflows: ["AI Server (FastAPI) CI Pipeline"]
        branches: [ main ]
        types: [ completed ]
    
    concurrency:
      group: fastapi-cd-production
      cancel-in-progress: false
    
    jobs:
      deploy:
        name: Deploy to EC2 (Zero-Downtime Blue/Green)
        runs-on: ubuntu-latest
        timeout-minutes: 10
        if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
        steps:
          - name: Checkout repository
            uses: actions/checkout@v4
    
          - name: Execute Blue/Green Deploy Script via SSH
            uses: appleboy/ssh-action@v1.0.3
            with:
              host: ${{ secrets.EC2_HOST }}
              username: ${{ secrets.EC2_USERNAME }}
              key: ${{ secrets.EC2_SSH_KEY }}
              script: |
                export IMAGE_TAG="${{ github.event.workflow_run.head_sha }}"
                export DOCKERHUB_USERNAME="${{ secrets.DOCKERHUB_USERNAME }}"
                
                # EC2 내 배포 스크립트 실행
                /home/${{ secrets.EC2_USERNAME }}/scripts/deploy-ai.sh
    ```
    
    ### 쉘 스크립트(블루그린)
    
    ```yaml
    #!/bin/bash
    set -e
    
    # 기본 변수 설정
    APP_NAME="cosmos-ai"
    IMAGE_NAME="${DOCKERHUB_USERNAME}/${APP_NAME}:${IMAGE_TAG}"
    NGINX_INC_PATH="/etc/nginx/conf.d/service-ai-url.inc"
    
    # 1. 현재 활성 포트 확인 (8000이면 Blue, 8001이면 Green)
    CURRENT_PORT=$(grep -oE "800[01]" $NGINX_INC_PATH 2>/dev/null || echo "8000")
    
    if [ "$CURRENT_PORT" = "8000" ]; then
      TARGET_PORT=8001
      TARGET_COLOR="green"
      OLD_COLOR="blue"
    else
      TARGET_PORT=8000
      TARGET_COLOR="blue"
      OLD_COLOR="green"
    fi
    
    echo ">> [배포 시작] 현재 운영 중: $OLD_COLOR(:$CURRENT_PORT) -> 신규 배포: $TARGET_COLOR(:$TARGET_PORT)"
    
    # 2. 최신 이미지 Pull
    echo ">> Docker Hub에서 이미지 다운로드: $IMAGE_NAME"
    docker pull "$IMAGE_NAME"
    
    # 3. 신규 타겟 컨테이너 생성 및 실행
    docker stop "${APP_NAME}-${TARGET_COLOR}" 2>/dev/null || true
    docker rm "${APP_NAME}-${TARGET_COLOR}" 2>/dev/null || true
    
    docker run -d \
      --name "${APP_NAME}-${TARGET_COLOR}" \
      -p ${TARGET_PORT}:8000 \
      --restart unless-stopped \
      "$IMAGE_NAME"
    
    # 4. 헬스체크 검증 (2초 간격 총 5회)
    echo ">> 신규 컨테이너(:$TARGET_PORT) 헬스체크 시작..."
    HEALTH_SUCCESS=false
    
    for i in {1..5}; do
      STATUS_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:${TARGET_PORT}/health || true)
      if [ "$STATUS_CODE" = "200" ]; then
        HEALTH_SUCCESS=true
        echo ">> 헬스체크 성공! (응답 코드: 200)"
        break
      fi
      echo ">> 헬스체크 응답 대기 중... ($i/5)"
      sleep 2
    done
    
    # 헬스체크 실패 시 롤백 (신규 컨테이너 정리 후 배포 중단)
    if [ "$HEALTH_SUCCESS" != "true" ]; then
      echo ">> [배포 실패] 헬스체크 실패로 신규 컨테이너를 삭제하고 배포를 중단합니다."
      docker stop "${APP_NAME}-${TARGET_COLOR}" || true
      docker rm "${APP_NAME}-${TARGET_COLOR}" || true
      exit 1
    fi
    
    # 5. Nginx 트래픽 전환 (reload)
    echo "set \$service_ai_url http://127.0.0.1:${TARGET_PORT};" | sudo tee $NGINX_INC_PATH
    sudo nginx -s reload
    echo ">> Nginx 트래픽 전환 완료 (:8000/8001 -> $TARGET_PORT)"
    
    # 6. 이전 컨테이너 정리 (Graceful Connection Draining 대기)
    sleep 5
    echo ">> 이전 컨테이너(${APP_NAME}-${OLD_COLOR}) 안전 종료"
    docker stop "${APP_NAME}-${OLD_COLOR}" || true
    docker rm "${APP_NAME}-${OLD_COLOR}" || true
    
    # 7. 이전 도커 이미지 정리 (최신 2개 태그 유지)
    docker images --format "{{.Repository}}:{{.Tag}} {{.CreatedAt}}" \
      | grep "${DOCKERHUB_USERNAME}/${APP_NAME}" \
      | sort -k2 -r \
      | awk '{print $1}' \
      | tail -n +3 \
      | xargs -r docker rmi || true
    
    echo ">> AI 서버 배포가 성공적으로 완료되었습니다!"
    ```
    
    ### Nginx 설정
    
    ```yaml
    # AI 서버 프록시 설정
    include /etc/nginx/conf.d/service-ai-url.inc;
    
    location /ai/ {
        rewrite ^/ai/(.*)$ /$1 break;
        proxy_pass $service_ai_url;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    ```