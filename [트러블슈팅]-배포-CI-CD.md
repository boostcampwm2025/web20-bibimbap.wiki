# 트러블슈팅: 배포 / CI/CD

> - 이 문서는 BookstCamp 프로젝트의 배포 및 CI/CD 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-13 | [Docker Prisma DB 연결 실패](#배포-docker-prisma-db-연결-실패) |
| 2026-01-13 | [nginx healthcheck IPv6 이슈](#배포-nginx-healthcheck-ipv6-이슈) |
| 2026-01-13 | [vite 포트 불일치 (502 Bad Gateway)](#배포-vite-포트-불일치-502-bad-gateway) |
| 2026-01-14 | [환경변수 복호화 오류 (한 줄 누락)](#배포-환경변수-복호화-오류-한-줄-누락) |
| 2026-01-14 | [Let's Encrypt DNS 검증 실패 → ZeroSSL 전환](#배포-lets-encrypt-dns-검증-실패--zerossl-전환) |
| 2026-01-14 | [SWAG SSL 인증서 경로 불일치](#배포-swag-ssl-인증서-경로-불일치) |
| 2026-01-14 | [Prisma 7 Docker ESM Config 오류](#배포-prisma-7-docker-esm-config-오류) |
| 2026-01-15 | [lint-staged에서 ESLint 실행 실패](#배포-lint-staged에서-eslint-실행-실패) |
| 2026-01-22 | [피쳐 브랜치에서 프로덕션 배포](#배포-피쳐-브랜치에서-프로덕션-배포) |
| 2026-01-22 | [/api/metrics 인증 우회](#배포-apimetrics-인증-우회) |
| 2026-01-22 | [dotenvx 환경변수 복호화 실패](#배포-dotenvx-환경변수-복호화-실패) |
| 2026-01-22 | [Prisma 마이그레이션 실패](#배포-prisma-마이그레이션-실패-null-organizationid) |
| 2026-01-22 | [실패한 마이그레이션 기록](#배포-실패한-마이그레이션-기록) |
| 2026-01-22 | [GitHub Actions Re-run vs New Run](#배포-github-actions-re-run-vs-new-run) |
| 2026-01-28 | [무중단 배포 (Zero-Downtime Deployment)](#배포-무중단-배포-zero-downtime-deployment) |
| 2026-01-28 | [배포 전 코드 리뷰 - 주요 이슈 수정](#배포-배포-전-코드-리뷰---주요-이슈-수정) |
| 2026-01-30 | [Redis 환경변수 전달 실패로 컨테이너 재시작 루프](#배포-redis-환경변수-전달-실패로-컨테이너-재시작-루프) |
| 2026-02-03 | [Staging 환경 구축 - SSH 접속 문제](#배포-staging-환경-구축---ssh-접속-문제) |
| 2026-02-03 | [Staging 환경 구축 - Terraform NIC 중복](#배포-staging-환경-구축---terraform-nic-중복) |
| 2026-02-03 | [Staging 환경 구축 - SWAG SSL IPv6 오류](#배포-staging-환경-구축---swag-ssl-ipv6-오류) |
| 2026-02-03 | [Staging 환경 구축 - deploy.sh local 키워드 오류](#배포-staging-환경-구축---deploysh-local-키워드-오류) |
| 2026-02-03 | [Staging 환경 구축 - .env.staging 파일 손상](#배포-staging-환경-구축---envstaging-파일-손상) |
| 2026-02-03 | [Staging 환경 구축 - dotenvx 키 이름 불일치](#배포-staging-환경-구축---dotenvx-키-이름-불일치) |
| 2026-02-03 | [Staging 환경 구축 - PostgreSQL 스키마 권한](#배포-staging-환경-구축---postgresql-스키마-권한) |
| 2026-02-03 | [K6 Staging 테스트 - JWT/Redis 인증 실패](#배포-k6-staging-테스트---jwtredis-인증-실패) |

<br>

---

### [배포] Docker Prisma DB 연결 실패

> 2026-01-13

**증상**

Docker 환경에서 Prisma DB 연결 실패. 환경 변수 설정을 변경해도 반영되지 않음.

**원인**

- `DATABASE_URL`이 `localhost` 기준으로 설정되어 있어 Docker 컨테이너 간 네트워크 연결 불가
- Docker Compose 서비스 이름(`postgres`)을 호스트로 사용해야 함
- Prisma CLI는 로컬 머신에서 실행되므로 `localhost` 필요

```
┌─────────────────────────────────────────────────────────┐
│  Docker 환경에서의 네트워크 구조                         │
│                                                         │
│  backend 컨테이너 → postgres:5432 (Docker 네트워크)     │
│  로컬 Prisma CLI → localhost:5432 (호스트 머신)        │
└─────────────────────────────────────────────────────────┘
```

**해결**

1. Docker 런타임용과 로컬 CLI 실행용 환경 변수 분리
2. Prisma DB 연결을 `ConfigModule` / `ConfigService` 기반으로 전환
3. `.env.local` 파일 추가 (로컬 Prisma CLI용)

**환경 변수 분리**

| 파일 | DATABASE_URL | 용도 |
|------|--------------|------|
| `.env.development` | `postgresql://...@postgres:5432/...` | Docker 컨테이너 런타임 |
| `.env.local` | `postgresql://...@localhost:5432/...` | 로컬 Prisma CLI |

**로컬 Prisma 명령어**

```bash
pnpm db:migrate:local   # .env.local 사용
pnpm db:generate:local
pnpm db:studio:local
```

**수정 파일**

- `.env.development`
- `backend/prisma/schema.prisma`
- `backend/src/prisma/` (src 디렉터리로 이동)
- `package.json` (Prisma 스크립트 정리)

**관련 PR**

- #99 fix: Docker 환경에서 Prisma DB 연결 실패 문제 해결

<br>

---

### [배포] nginx healthcheck IPv6 이슈

> 2026-01-13

**증상**

`docker compose up` 실행 시 nginx 컨테이너가 `unhealthy` 상태로 표시됨

```
nginx   Restarting (1) Less than a second ago (unhealthy)
```

**원인**

Docker v26+ 이후 `localhost`가 IPv6(`::1`)로 해석되어 연결 실패:

```yaml
# 기존 healthcheck (문제)
healthcheck:
  test: ["CMD-SHELL", "wget --spider http://localhost/health || exit 1"]
```

Alpine의 BusyBox wget에서 `--spider` 옵션도 호환 문제 있음.

**해결**

1. `localhost` → `127.0.0.1`로 변경 (명시적 IPv4)
2. `--spider` → `-O /dev/null`로 변경 (Alpine 호환)

```yaml
# 수정된 healthcheck
healthcheck:
  test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1/health || exit 1"]
```

**수정 파일**

- `docker-compose.yml`
- `docker-compose.dev.yml`

**관련 PR**

- #107 fix: nginx 설정 및 도커 파일 내용 수정

<br>

---

### [배포] vite 포트 불일치 (502 Bad Gateway)

> 2026-01-13

**증상**

`pnpm docker:local:up` 실행 시 502 Bad Gateway 에러

**원인**

nginx.conf는 `frontend:8080`을 기대하는데, 개발 환경에서 vite가 기본 포트 `5173`에서 실행됨:

```nginx
# nginx.conf
upstream frontend {
    server frontend:8080;  # 8080 포트 기대
}
```

```yaml
# docker-compose.dev.yml (기존)
frontend:
  command: pnpm --filter frontend dev -- --port 8080
  # vite가 -- 뒤 옵션을 무시함
```

**해결**

`pnpm exec`를 사용하여 vite CLI에 옵션 직접 전달:

```yaml
# docker-compose.dev.yml (수정)
frontend:
  command: pnpm --filter frontend exec vite --host 0.0.0.0 --port 8080
```

**결과**

nginx.conf 하나로 개발/프로덕션 환경 모두 동작

**수정 파일**

- `docker-compose.dev.yml`

**관련 PR**

- #107 fix: nginx 설정 및 도커 파일 내용 수정

<br>

---

### [배포] 환경변수 복호화 오류 (한 줄 누락)

> 2026-01-14

**증상**

dotenvx로 `.env.development` 파일 복호화 실패

**원인**

`.env.development` 파일에서 한 줄이 누락되어 dotenvx가 파일을 올바르게 파싱하지 못함

**해결**

1. `.env.development` 파일 누락 줄 추가
2. 배포 URL 확정에 따른 `.env.production` 환경변수 값 수정
3. production 환경에서 cookie에 `secure` 옵션 적용 (HTTPS 환경에서만 쿠키 전송)

**수정 파일**

- `.env.development`
- `.env.production`
- `backend/src/auth/auth.controller.ts`

**관련 PR**

- #124 chore: 환경변수 복호화 오류 수정 및 배포 URL/쿠키 설정 정리

<br>

---

### [배포] Let's Encrypt DNS 검증 실패 → ZeroSSL 전환

> 2026-01-14

**증상**

DuckDNS 도메인으로 Let's Encrypt 인증서 발급 시도 시 DNS 타임아웃 발생

**원인**

- DuckDNS는 동적 DNS 서비스로, Let's Encrypt의 DNS-01 챌린지에서 전파 지연 문제 발생
- Let's Encrypt가 DNS TXT 레코드를 확인하기 전에 타임아웃
- SWAG 컨테이너의 기본 설정이 Let's Encrypt를 사용

**해결**

SWAG 컨테이너에서 인증서 제공자를 ZeroSSL로 변경:

```yaml
# docker-compose.yml
swag:
  image: lscr.io/linuxserver/swag
  environment:
    - CERTPROVIDER=zerossl  # Let's Encrypt → ZeroSSL
    - URL=bookstcamp.duckdns.org
    - VALIDATION=duckdns
    - DUCKDNSTOKEN=${DUCKDNS_TOKEN}
```

**ZeroSSL vs Let's Encrypt**

| 항목 | Let's Encrypt | ZeroSSL |
|------|--------------|---------|
| DNS 검증 | 엄격한 타임아웃 | 더 유연한 전파 대기 |
| DuckDNS 호환성 | 문제 발생 가능 | 호환성 좋음 |
| 인증서 유효기간 | 90일 | 90일 |

**관련 PR**

- #117 deploy: DuckDNS + zeroSSL 사용해서 도메인 적용

<br>

---

### [배포] SWAG SSL 인증서 경로 불일치

> 2026-01-14

**증상**

SWAG 컨테이너로 SSL 인증서 발급 후 Nginx에서 인증서를 찾지 못함

**원인**

SWAG 컨테이너가 인증서를 `/config/etc/letsencrypt/` 하위에 저장하여 호스트 경로가 중첩됨:

```
호스트: /data/swag/etc/letsencrypt/
컨테이너 내부: /config/etc/letsencrypt/
실제 저장 위치: /data/swag/etc/letsencrypt/etc/letsencrypt/live/...
```

**해결**

Docker Compose 볼륨 마운트 경로를 SWAG의 실제 저장 경로에 맞게 수정:

```yaml
# docker-compose.yml
nginx:
  volumes:
    # 중첩된 경로를 그대로 마운트
    - /data/swag/etc/letsencrypt/etc/letsencrypt:/etc/nginx/ssl:ro
```

**관련 PR**

- #117 deploy: DuckDNS + zeroSSL 사용해서 도메인 적용

<br>

---

### [배포] Prisma 7 Docker ESM Config 오류

> 2026-01-14

**증상**

Docker 이미지 빌드 후 컨테이너에서 Prisma CLI 실행 시 오류:

```
Error: Cannot find module 'prisma/config'
```

**원인**

- Prisma 7+ 버전은 ESM 기반 설정 파일(`prisma.config.mjs`) 필요
- TypeScript 설정 파일(`prisma.config.ts`)은 Docker 이미지의 프로덕션 환경에서 직접 실행 불가
- `ts-node`가 프로덕션 이미지에 포함되지 않음

**해결**

Dockerfile에서 ESM 설정 파일을 자동 생성:

```dockerfile
# backend/Dockerfile
RUN printf '%s\n' \
    "import { defineConfig } from 'prisma/config';" \
    "export default defineConfig({" \
    "  earlyAccess: true," \
    "  schema: './prisma/schema.prisma'" \
    "});" > prisma.config.mjs
```

**추가 변경**

`prisma` 패키지를 devDependencies에서 dependencies로 이동 (프로덕션 런타임에서도 필요):

```json
// backend/package.json
{
  "dependencies": {
    "prisma": "^7.0.0",  // devDependencies에서 이동
    "@prisma/client": "^7.0.0"
  }
}
```

**관련 PR**

- #117 deploy: DuckDNS + zeroSSL 사용해서 도메인 적용

<br>

---

### [배포] lint-staged에서 ESLint 실행 실패

> 2026-01-15

**증상**

`git commit` 실행 시 husky pre-commit 훅에서 ESLint 실행 실패:

```
✖ pnpm --filter backend lint
ELIFECYCLE Command "lint" not found.
```

**원인**

루트 `package.json`의 lint-staged 설정에서 `pnpm --filter` 명령어가 모노레포 구조에서 제대로 동작하지 않음:

```json
// package.json (기존)
{
  "lint-staged": {
    "backend/**/*.{ts,tsx}": ["pnpm --filter backend lint --fix"],
    "frontend/**/*.{ts,tsx}": ["pnpm --filter frontend lint --fix"]
  }
}
```

lint-staged가 변경된 파일 경로를 명령어에 전달할 때, `pnpm --filter`와 충돌 발생.

**해결**

lint-staged 설정을 각 패키지별로 분리:

```json
// backend/.lintstagedrc.json
{
  "*.{ts,tsx}": ["eslint --fix"]
}
```

```json
// frontend/.lintstagedrc.json
{
  "*.{ts,tsx}": ["eslint --fix"]
}
```

```json
// package.json (루트에서 lint-staged 설정 제거)
{
  "lint-staged": {}  // 제거됨
}
```

**결과**

- 각 패키지 디렉토리에서 lint-staged가 해당 패키지의 설정 파일을 자동으로 찾음
- `pnpm --filter` 없이 직접 `eslint --fix` 실행
- 변경된 파일만 대상으로 ESLint 실행

**수정 파일**

- `package.json` (lint-staged 설정 제거)
- `backend/.lintstagedrc.json` (신규)
- `frontend/.lintstagedrc.json` (신규)

**관련 커밋**

- `a9b7a0e` chore: lint-staged에서 pnpm filter로 eslint 실행하도록 수정
- `8fe3770` fix: lint-staged 설정을 각 패키지 .lintstagedrc.json으로 분리

**관련 PR**

- #141 이벤트 생성 seed 구조 및 lint-staged eslint 실행 오류 수정

<br>

---

### [배포] 피쳐 브랜치에서 프로덕션 배포

> 2026-01-22

**상황**

피쳐 브랜치를 main에 머지하지 않고 바로 프로덕션 배포 테스트 필요

**방법**

1. GitHub Actions → Deploy to Production 워크플로우
2. "Run workflow" 버튼 클릭
3. 피쳐 브랜치 선택 후 실행

**주의사항**

- 워크플로우에 `workflow_dispatch` 트리거 필요
- main 브랜치와 다른 코드가 배포되므로 주의

<br>

---

### [배포] /api/metrics 인증 우회

> 2026-01-22

**배경**

Prometheus가 백엔드의 `/api/metrics` 엔드포인트를 스크래핑하려면 JWT 인증 없이 접근 가능해야 함

**해결**

`backend/src/auth/guards/jwt-auth.guard.ts`에 `/api/metrics` 경로 예외 추가:

```typescript
// /api/metrics 경로는 Prometheus 스크래핑을 위해 인증 제외
const request = context.switchToHttp().getRequest<Request>();
if (request.path === "/api/metrics") {
  return true;
}
```

<br>

---

### [배포] dotenvx 환경변수 복호화 실패

> 2026-01-22

**증상**

```
'services[frontend].deploy.resources.limits.cpus' strconv.ParseFloat: parsing "": invalid syntax
```

Docker Compose가 환경변수를 빈 문자열로 인식하여 리소스 제한 파싱 실패

**원인**

- `deploy.sh`에서 `docker compose` 명령어를 `run_with_env` 없이 실행
- dotenvx가 `.env.production` 파일을 복호화하지 못함
- `DOTENV_PRIVATE_KEY_PRODUCTION` 환경변수가 배포 스크립트에 전달되지 않음

**해결**

1. `scripts/deploy.sh`의 모든 `docker compose` 명령어에 `run_with_env` 래퍼 적용
2. `.github/workflows/deploy-production.yml`에서 `.deploy.env` 파일 source 후 `deploy.sh` 실행

**수정 파일**

- `scripts/deploy.sh`: `run_with_env docker compose ...` 형태로 변경
- `.github/workflows/deploy-production.yml`: `.deploy.env` source 순서 복원

<br>

---

### [배포] Prisma 마이그레이션 실패 (NULL organizationId)

> 2026-01-22

**증상**

```
Error: P3018 - column "organizationId" of relation "Event" contains null values
```

**원인**

- 마이그레이션이 Event 테이블에 NOT NULL organizationId 컬럼 추가
- 프로덕션 DB에 팀원들이 로컬 개발 중 생성한 테스트 데이터 존재
- 기존 Event 레코드들의 organizationId가 NULL

**해결**

DB 서버에서 테스트 데이터 전체 삭제:

```bash
sudo -u postgres psql -d <DATABASE_NAME> -c 'TRUNCATE TABLE "Reservation", "EventSlot", "Event", "ReservationOutbox", "CamperPreRegistration", "Template", "AuthAccount", "User", "Organization" CASCADE;'
```

<br>

---

### [배포] 실패한 마이그레이션 기록

> 2026-01-22

**증상**

```
Error: P3009 - migrate found failed migrations in the target database
```

**원인**

- 이전 마이그레이션 시도가 실패하여 `_prisma_migrations` 테이블에 실패 기록 남음
- Prisma는 실패한 마이그레이션 기록이 있으면 새 마이그레이션 실행 거부

**해결**

실패한 마이그레이션 기록 삭제:

```bash
sudo -u postgres psql -d <DATABASE_NAME> -c "DELETE FROM \"_prisma_migrations\" WHERE migration_name = '<MIGRATION_NAME>' AND finished_at IS NULL;"
```

<br>

---

### [배포] GitHub Actions Re-run vs New Run

> 2026-01-22

**주의사항**

| 동작 | 설명 |
|------|------|
| Re-run | 기존 커밋 기준으로 재실행 (코드 변경 반영 안 됨) |
| Run workflow | 최신 커밋 기준으로 새로 실행 |

코드 수정 후에는 반드시 "Run workflow" 버튼으로 새 워크플로우 실행해야 함

<br>

---

### [배포] Redis 환경변수 전달 실패로 컨테이너 재시작 루프

> 2026-01-30

**증상**

프로덕션 환경에서 `/api/queue/1/enter` 엔드포인트 호출 시 500 Internal Server Error 발생. Redis 컨테이너가 지속적으로 재시작됨.

```bash
$ docker ps
bookstcamp-redis   Restarting (1) 5 seconds ago

$ docker logs bookstcamp-redis
Bad directive or wrong number of arguments
>>> 'maxmemory '--maxmemory-policy''
```

**원인**

`docker-compose.yml`에서 Redis 명령어에 환경변수 사용:

```yaml
command: >
  redis-server
  --maxmemory ${REDIS_MAX_MEMORY}
  --maxmemory-policy ${REDIS_EVICTION_POLICY}
```

`REDIS_MAX_MEMORY`가 빈 값이면 명령어가 잘못 구성됨:

```
redis-server --maxmemory --maxmemory-policy allkeys-lru
```

Redis가 `--maxmemory-policy`를 maxmemory 값으로 해석하려다 파싱 에러 발생.

**근본 원인 분석 (5 Whys)**

| 단계 | 질문 | 원인 |
|------|------|------|
| 1 | 왜 Redis가 재시작을 반복? | `REDIS_MAX_MEMORY`가 빈 값으로 전달 |
| 2 | 왜 환경변수가 빈 값? | dotenvx 복호화 실패 |
| 3 | 왜 복호화 실패? | `ENVIRONMENT` 변수 누락으로 네트워크 이름 불일치 |
| 4 | 왜 `ENVIRONMENT` 누락? | `.env.production`에 추가하지 않음 |
| 5 | 왜 배포 시 발견 안 됨? | 환경변수 검증 로직 없음 |

**해결**

1. `.env.production`에 누락된 변수 추가:

```bash
ENVIRONMENT=production
```

2. Redis 컨테이너 재생성:

```bash
docker stop bookstcamp-redis && docker rm bookstcamp-redis
dotenvx run -f .env.production -- docker compose up -d redis
```

3. Nginx 재시작 (502 Bad Gateway 해결):

```bash
docker restart bookstcamp-nginx
```

4. `deploy.sh`에 환경변수 검증 로직 추가:

```bash
# Redis 환경변수 검증 (dotenvx 복호화 확인)
log_info "Redis 환경변수 검증 중..."
REDIS_MAX_MEMORY_CHECK=$(dotenvx get REDIS_MAX_MEMORY -f "$ENV_FILE" 2>/dev/null || echo "")
if [ -z "$REDIS_MAX_MEMORY_CHECK" ]; then
    log_error "REDIS_MAX_MEMORY 환경변수를 복호화할 수 없습니다."
    exit 1
fi
```

**환경변수 검증 방법**

```bash
# 복호화 성공 여부 확인
$ dotenvx get REDIS_MAX_MEMORY -f .env.production
256mb  # 정상

# 복호화 실패 시
$ dotenvx get REDIS_MAX_MEMORY -f .env.production
# (빈 출력)
```

**수정 파일**

- `.env.production`
- `scripts/deploy.sh`

**관련 커밋**

- `2cef976` fix: 배포 환경변수 누락 및 운영진 초대 응답 수정

<br>

---

### [배포] 무중단 배포 (Zero-Downtime Deployment)

> 2026-01-28

**증상**

기존 배포 방식에서 약 20-30초의 서비스 다운타임이 발생

```bash
# 기존 방식
docker compose down    # 모든 컨테이너 중지
docker compose up -d   # 새 컨테이너 시작
```

컨테이너가 완전히 중지된 후 새 컨테이너가 시작되기 때문에 그 사이 요청이 유실됨

**원인**

- Docker Compose 기본 배포 방식 사용
- 롤링 업데이트 미구현
- 초기 개발 시 무중단 배포 요구사항 미고려

**해결**

##### 1. Docker Compose 설정 변경

```yaml
# container_name 제거 - 여러 인스턴스 동시 실행 허용
backend:
  expose:
    - "3001"
  healthcheck:
    test: ["CMD-SHELL", "test ! -f /tmp/drain && wget -q -O /dev/null http://127.0.0.1:3001/api/metrics || exit 1"]
    interval: 5s
    timeout: 3s
    retries: 3
    start_period: 10s
```

##### 2. Nginx DNS Resolver 추가

```nginx
# Docker 내부 DNS resolver 설정
resolver 127.0.0.11 valid=10s ipv6=off;
```

##### 3. 롤링 업데이트 함수 구현 (lib.sh)

```bash
rolling_update() {
    local service="$1"
    old_containers=$(docker compose ps -q "$service")

    # 새 컨테이너 추가 (scale=2)
    docker compose up -d --scale "$service=2" --no-recreate
    wait_for_healthy "$new_container"

    # 기존 컨테이너 drain
    docker exec "$old" touch /tmp/drain
    sleep 10  # 트래픽 드레이닝

    # 기존 컨테이너 종료 및 scale 복원
    docker stop "$old" && docker rm "$old"
    docker compose up -d --scale "$service=1" --no-recreate
}
```

##### 4. 롤링 업데이트 흐름

```
[1] 초기: Nginx → backend-1 (v1, healthy) ← 100%
[2] scale=2: backend-2 (v2) 시작, 아직 트래픽 0%
[3] healthy 후: 두 컨테이너가 50%씩 트래픽 분배
[4] drain 파일 생성 → healthcheck 실패 유도
[5] unhealthy: backend-1이 DNS에서 제외, backend-2가 100%
[6] sleep 10: 처리 중인 요청 완료 대기
[7] docker stop: 안전하게 backend-1 종료
[8] scale=1: backend-2 (v2, healthy) ← 100%
```

| 용어 | 설명 |
|------|------|
| drain 파일 | 빈 파일 생성으로 healthcheck 강제 실패 유도 |
| unhealthy | 컨테이너는 실행 중이지만 트래픽만 차단된 상태 |
| Docker DNS | 서비스명 → healthy 컨테이너 IP만 반환 |

**결과**

- 배포 시 다운타임: 20-30초 → **0초**
- 롤링 업데이트 방식으로 무중단 배포 달성
- 헬스체크 실패 시 자동 롤백 지원

**관련 파일**

- `docker-compose.yml`
- `nginx/nginx.conf`
- `scripts/lib.sh`
- `scripts/deploy.sh`

<br>

---

### [배포] 배포 전 코드 리뷰 - 주요 이슈 수정

> 2026-01-28

**증상**

프로덕션 배포 전 전체 코드베이스 점검 과정에서 12개의 문제점 발견

**발견된 이슈 목록**

| 분류 | 이슈 |
|------|------|
| 버그 | TemplatesModule 중복 등록, localhost 하드코딩, 토큰 발급 무한 재귀, console.log 남음, pnpm 버전 불일치, HTML title이 "frontend" |
| 보안 | 파일 업로드 검증 없음, IDOR 취약점 (캠퍼 관리), IDOR 취약점 (예약 조회), Grafana CVE-2025-4123 |
| 에러 처리 | Redis 재연결 전략 없음, BullMQ 재시도 없음 |

**해결**

##### 버그 수정

**1. TemplatesModule 중복 제거**

```typescript
// backend/src/app.module.ts - 중복된 TemplatesModule import 제거
```

**2. ConfigService.getOrThrow 사용**

```typescript
// backend/src/notifications/notifications.service.ts
// Before: process.env.FRONTEND_URL || 'http://localhost:8080'
// After:
const frontendUrl = this.configService.getOrThrow<string>('FRONTEND_URL');
```

**3. 토큰 발급 재귀 제한**

```typescript
// backend/src/queue/queue.service.ts
private readonly MAX_TOKEN_RETRY = 3;

async issueToken(eventId: number, userId: string, retryCount = 0) {
  if (retryCount >= this.MAX_TOKEN_RETRY) {
    throw new Error(`토큰 발급 실패: 최대 재시도 횟수 초과`);
  }
  return this.issueToken(eventId, userId, retryCount + 1);
}
```

##### 보안 취약점 수정

**4. 파일 업로드 검증 추가**

```typescript
// backend/src/organizations/organizations.controller.ts
@UploadedFile(
  new ParseFilePipe({
    validators: [
      new MaxFileSizeValidator({ maxSize: 5 * 1024 * 1024 }), // 5MB
      new FileTypeValidator({ fileType: /application\/vnd\.(openxmlformats|ms-excel)/ }),
    ],
  }),
)
```

**5. IDOR 취약점 수정 - 캠퍼 관리**

```typescript
// 모든 캠퍼 CRUD 엔드포인트에 @Auth(Role.ADMIN) 추가
@Post(':id/campers')
@Auth(Role.ADMIN)
createCamper(...) { ... }
```

**6. IDOR 취약점 수정 - 예약 조회**

```typescript
// backend/src/reservations/reservations.controller.ts
if (reservation.userId !== userId) {
  throw new ForbiddenException('이 예약을 조회할 권한이 없습니다.');
}
```

**7. Grafana CSP 활성화**

```yaml
# docker-compose.monitoring.yml
grafana:
  environment:
    GF_SECURITY_CONTENT_SECURITY_POLICY: "true"
```

##### 에러 복구 전략 추가

**8. Redis 재연결 전략**

```typescript
// backend/src/redis/redis.service.ts
retryStrategy: (times) => {
  if (times > 10) return null;
  return Math.min(times * 100, 3000);
},
maxRetriesPerRequest: 3,
```

**9. BullMQ 재시도 전략**

```typescript
// backend/src/queue/queue.module.ts
defaultJobOptions: {
  attempts: 3,
  backoff: { type: 'exponential', delay: 1000 },
  removeOnComplete: true,
  removeOnFail: false,
}
```

**근본 원인 분석**

| 이슈 | 원인 |
|------|------|
| 토큰 발급 무한 재귀 | async/await에서는 스택 오버플로우 없이 무한 실행 가능, depth 제한 누락 |
| IDOR 취약점 | 인증(Authentication)과 인가(Authorization) 혼동, JWT Guard가 있으면 안전하다고 가정 |
| 에러 복구 부재 | ioredis/BullMQ 기본 설정에 의존, 개발 환경에서는 문제 미인식 |

**재발 방지**

- [ ] ESLint `no-console` 규칙 error로 변경
- [ ] 재귀 함수 depth 제한 필수화 가이드라인
- [ ] OWASP API Top 10 기반 보안 리뷰 체크리스트
- [ ] Redis/DB 연결 설정 템플릿화 (retryStrategy 포함)

**관련 파일**

- `backend/src/app.module.ts`
- `backend/src/notifications/notifications.service.ts`
- `backend/src/queue/queue.service.ts`
- `backend/src/queue/queue.module.ts`
- `backend/src/organizations/organizations.controller.ts`
- `backend/src/reservations/reservations.controller.ts`
- `backend/src/redis/redis.service.ts`
- `docker-compose.monitoring.yml`

**참고**

- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [ioredis retry strategy](https://github.com/redis/ioredis#auto-reconnect)
- [BullMQ retry backoff](https://docs.bullmq.io/guide/retrying-failing-jobs)

<br>

---


---

## Staging 환경 구축 (2026-02-03)

> 프로덕션과 동일한 구조의 Staging 환경 구축 과정에서 발생한 이슈들

### [배포] Staging 환경 구축 - SSH 접속 문제

> 2026-02-03

**증상**

NCP 서버 이미지로 생성한 Staging 서버에 SSH 접속 시 비밀번호를 요구함.

**원인**

- 기존 프로덕션 서버에 브루트포스 방지를 위해 비밀번호 인증이 비활성화되어 있음
- 서버 이미지 생성 시 SSH 키 쌍의 암호화/복호화 키가 새 서버에서 유효하지 않음
- NCP 서버 이미지는 보안상 기존 SSH 키를 그대로 복사하지 않는 설계

**해결**

1. 기존 서버에서 비밀번호 인증 임시 허용:

```bash
sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

2. NCP 콘솔에서 서버 이미지 생성
3. 새 서버에서 SSH 키 재설정 후 비밀번호 인증 다시 비활성화

<br>

---

### [배포] Staging 환경 구축 - Terraform NIC 중복

> 2026-02-03

**증상**

```
Error: Status: 400 Bad Request, Body: {
    "returnCode": "1002017",
    "returnMessage": "Duplicate network interface name found."
}
```

**원인**

NCP 콘솔에서 이미 동일한 이름의 Network Interface가 생성되어 있음

**해결**

기존 리소스를 Terraform state로 import:

```bash
terraform import ncloud_network_interface.staging_app 5211535
terraform import ncloud_network_interface.staging_db 5211544
```

<br>

---

### [배포] Staging 환경 구축 - SWAG SSL IPv6 오류

> 2026-02-03

**증상**

SWAG 컨테이너 시작 시 nginx 오류:

```
nginx: [emerg] socket() [::]:80 failed (97: Address family not supported by protocol)
```

**원인**

NCP 서버에서 IPv6가 비활성화되어 있는데 nginx가 IPv6 리스닝 시도

**해결**

IPv6 리스닝 비활성화:

```bash
sed -i 's/listen \[::\]:80/# listen [::]:80/g' /data/swag/nginx/site-confs/default.conf
sed -i 's/listen \[::\]:443/# listen [::]:443/g' /data/swag/nginx/site-confs/default.conf
docker restart swag
```

<br>

---

### [배포] Staging 환경 구축 - deploy.sh local 키워드 오류

> 2026-02-03

**증상**

GitHub Actions에서 deploy.sh 실행 시:

```
scripts/deploy.sh: line 135: local: can only be used in a function
```

**원인**

Bash에서 `local` 키워드는 함수 내부에서만 사용 가능한데, 함수 외부에서 사용함

**해결**

`local` 키워드 제거:

```bash
# Before
local key_name="DOTENV_PRIVATE_KEY_${ENVIRONMENT^^}"

# After
key_name="DOTENV_PRIVATE_KEY_${ENVIRONMENT^^}"
```

**관련 커밋**

- `3b24a96` fix: deploy.sh에서 local 키워드를 함수 외부에서 사용한 문법 오류 수정

<br>

---

### [배포] Staging 환경 구축 - .env.staging 파일 손상

> 2026-02-03

**증상**

Docker Compose에서 환경 변수 파싱 실패. 리소스 제한 값(CPU_LIMIT, MEMORY_LIMIT)이 비어 있음.

**원인**

.env.staging 파일 시작 부분에 garbage 데이터(비정상적인 바이너리 데이터)가 포함되어 있어 파서가 올바르게 읽지 못함

**해결**

파일 시작 부분의 garbage 데이터 수동 제거 후 정상 구조로 복원:

```
#/-------------------[DOTENV_PUBLIC_KEY]--------------------/
#/            public-key encryption for .env files          /
#/       [how it works](https://dotenvx.com/encryption)     /
#/----------------------------------------------------------/
DOTENV_PUBLIC_KEY_STAGING="032ccfc5..."
```

**관련 커밋**

- `0a758c1` fix: .env.staging 파일 구조 정리

<br>

---

### [배포] Staging 환경 구축 - dotenvx 키 이름 불일치

> 2026-02-03

**증상**

dotenvx가 .env.staging 파일을 복호화하지 못함

**원인**

.env.keys 파일에서 staging 키의 이름이 잘못 설정됨:

```bash
# 잘못된 설정
DOTENV_PRIVATE_KEY_PRODUCTION=d2b73c6be24...

# 올바른 설정
DOTENV_PRIVATE_KEY_STAGING=d2b73c6be24...
```

production 설정을 복사하여 staging을 만들 때, 키 이름 변경을 누락함

**해결**

.env.keys 파일에서 키 이름을 `DOTENV_PRIVATE_KEY_STAGING`으로 수정

**관련 커밋**

- `9be96f3` fix: staging 환경에서 DOTENV 키 참조 오류 수정

<br>

---

### [배포] Staging 환경 구축 - PostgreSQL 스키마 권한

> 2026-02-03

**증상**

Prisma 마이그레이션 실행 시:

```
ERROR: permission denied for schema public
```

**원인**

- PostgreSQL 15부터 public 스키마의 기본 CREATE 권한이 revoke됨
- Production DB는 이전에 설정되어 있었지만, staging DB는 새로 생성되어 기본 설정 적용됨

**해결**

DB 서버에서 권한 부여:

```bash
sudo -u postgres psql -d bookstcamp_staging -c "GRANT ALL ON SCHEMA public TO bookstcamp;"
```

<br>

---

### [배포] K6 Staging 테스트 - JWT/Redis 인증 실패

> 2026-02-03

**증상**

Staging 환경에서 k6 부하 테스트 실행 시 100% 실패:

```
http_req_failed................: 100.00% ✗ 200      ✓ 0
status: 403 "예약 권한이 없습니다"
status: 401 "Unauthorized"
```

**원인**

`k6/scripts/setup-load-test.ts`가 환경변수에 대해 fallback 값을 제공하는 설계:

```typescript
const JWT_SECRET = process.env.JWT_SECRET || "development-secret-key-not-for-production";
const REDIS_PASSWORD = process.env.REDIS_PASSWORD || "redis123";
const REDIS_CONTAINER = process.env.REDIS_CONTAINER || "bookstcamp-redis-1";
```

SSH로 staging 서버에서 스크립트 실행 시 환경변수가 미설정되어 기본값 사용 → 실제 서버 설정과 불일치

**3가지 인증 레이어 불일치**:

| 환경변수 | 문제 | 결과 |
|---------|------|------|
| JWT_SECRET | 기본값으로 토큰 서명 | 401 Unauthorized |
| REDIS_PASSWORD | Redis 접속 실패, 대기열 토큰 미저장 | 403 예약 권한 없음 |
| REDIS_CONTAINER | 컨테이너 이름 불일치 | 연결 실패 |

**해결**

`k6/scripts/staging-reset.sh` 스크립트 생성하여 Docker 컨테이너에서 환경변수 추출:

```bash
ssh -i "$SSH_KEY" root@"$HOST" << EOF
# Docker 컨테이너에서 환경변수 가져오기
export DATABASE_URL=\$(docker exec bookstcamp-staging-backend-1 printenv DATABASE_URL)
export JWT_SECRET=\$(docker exec bookstcamp-staging-backend-1 printenv JWT_SECRET)
export REDIS_PASSWORD=\$(docker exec bookstcamp-staging-backend-1 printenv REDIS_PASSWORD)
export REDIS_CONTAINER=bookstcamp-redis

npx tsx setup-load-test.ts
EOF

# 토큰 파일 동기화
scp root@"$HOST":~/bookstcamp/k6/test-tokens.json ./k6/test-tokens.json
```

**추가 이슈: 이벤트 날짜 만료**

setup-load-test.ts가 생성하는 이벤트의 reservationCloseTime이 1시간 범위로 설정되어, 시간이 지나면 "예약 기간이 아닙니다" 오류 발생

```bash
# DB에서 날짜 수정
sudo -u postgres psql -d bookstcamp_staging -c "
  UPDATE \"Event\"
  SET \"reservationOpenTime\" = NOW(),
      \"reservationCloseTime\" = NOW() + INTERVAL '30 days'
  WHERE id IN (100, 102);
"
```

**결과**

```
checks.........................: 100.00% ✓ 5        ✗ 0
http_req_failed................: 0.00%   ✓ 0        ✗ 5
```

**관련 PR**

- #224 k6 staging 환경 부하 테스트 인프라 구축

<br>

---

