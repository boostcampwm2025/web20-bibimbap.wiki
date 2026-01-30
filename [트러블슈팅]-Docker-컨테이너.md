# 트러블슈팅: Docker / 컨테이너

> - 이 문서는 BookstCamp 프로젝트의 Docker 및 컨테이너 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-22 | [node-exporter 루트 마운트 실패 (macOS)](#docker-node-exporter-루트-마운트-실패-macos) |
| 2026-01-22 | [백엔드 컨테이너 OOM 크래시](#docker-백엔드-컨테이너-oom-크래시) |
| 2026-01-22 | [Docker Compose 환경변수 파싱 실패](#docker-docker-compose-환경변수-파싱-실패-로컬) |
| 2026-01-28 | [Volume과 node_modules 동기화 문제](#docker-volume과-node_modules-동기화-문제) |

<br>

---

### [Docker] node-exporter 루트 마운트 실패 (macOS)

> 2026-01-22

**증상**

```
Error response from daemon: path / is mounted on / but it is not a shared or slave mount
```

`pnpm docker:local:up` 실행 시 컨테이너가 시작되지 않음

**원인**

`docker-compose.yml`의 node-exporter 설정:

```yaml
volumes:
  - "/:/host:ro,rslave"
```

- 호스트의 루트 파일시스템(`/`)을 컨테이너에 마운트하려는 설정
- `rslave` 마운트 옵션은 **Linux 전용** - macOS Docker Desktop에서 지원 안 됨
- node-exporter는 서버 메트릭(CPU, 메모리, 디스크) 수집을 위해 호스트 파일시스템 접근 필요

**해결**

`docker-compose.yml`에서 node-exporter에 `production` 프로파일 추가:

```yaml
node-exporter:
  image: prom/node-exporter:latest
  profiles:
    - production  # 로컬에서는 실행 안 됨
  volumes:
    - "/:/host:ro,rslave"
```

**로컬 vs 프로덕션 비교**

| 환경 | node-exporter | redis-exporter | 백엔드 /api/metrics |
|------|--------------|----------------|-------------------|
| 로컬 (macOS) | ❌ 불가 | ✅ 가능 | ✅ 가능 |
| 프로덕션 (Linux) | ✅ 가능 | ✅ 가능 | ✅ 가능 |

**참고:** 로컬에서도 Redis 메트릭과 백엔드 커스텀 메트릭은 정상 확인 가능

<br>

---

### [Docker] 백엔드 컨테이너 OOM 크래시

> 2026-01-22

**증상**

```
FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory
```

- `docker stats`에서 컨테이너 메모리 사용량은 42% (215MiB / 512MiB)
- 하지만 Node.js가 계속 OOM으로 크래시

**원인 - Docker 메모리와 V8 힙 메모리는 별개**

| 제한 종류 | 설명 | 기본값 |
|----------|------|--------|
| Docker 컨테이너 메모리 | cgroup으로 설정하는 컨테이너 전체 메모리 | `BACKEND_MEMORY_LIMIT` 환경변수 |
| Node.js V8 힙 메모리 | JavaScript 엔진이 사용하는 힙 크기 | 컨테이너 메모리의 **50%** |

**핵심 포인트**

- Node.js 12+ 버전은 **컨테이너 인식(container-aware)** 기능 있음
- 자동으로 V8 힙을 컨테이너 메모리의 **50%**로 제한 (최대 2GB)
- 512MiB 컨테이너 → V8 힙 기본값 약 **256MiB**
- `nest start --watch`는 TypeScript 실시간 컴파일 + 파일 감시 → 메모리 많이 사용

**해결 방법**

**1. 컨테이너 메모리 늘리기 (권장 - 개발 환경)**

```yaml
# docker-compose.dev.yml
backend:
  deploy: !override
    resources:
      limits:
        memory: 1024M
```

**2. NODE_OPTIONS로 V8 힙 제한 늘리기 (대안)**

```yaml
environment:
  - NODE_OPTIONS=--max-old-space-size=450  # 512MiB의 ~90%
```

<br>

---

### [Docker] Docker Compose 환경변수 파싱 실패 (로컬)

> 2026-01-22

**증상**

```
'services[backend].deploy.resources.limits.cpus' strconv.ParseFloat: parsing "": invalid syntax
```

`pnpm docker:local:up` 또는 `docker:local:down` 실행 시 에러

**원인**

- `docker-compose.yml`의 `deploy` 섹션이 환경변수 참조: `${BACKEND_CPU_LIMIT}`, `${BACKEND_MEMORY_LIMIT}` 등
- `docker:local:down` 명령은 `dotenvx`를 사용하지 않음 → 환경변수 미설정
- Docker Compose가 빈 문자열("")을 숫자/메모리로 파싱 시도 → 실패

**해결**

`docker-compose.dev.yml`에서 `!override`로 deploy 섹션 완전 재정의:

```yaml
services:
  backend:
    deploy: !override
      resources:
        limits:
          memory: 1024M

  frontend:
    deploy: !override
      resources:
        limits:
          memory: 512M

  redis:
    deploy: !override
      resources:
        limits:
          memory: 256M
```

**`!override` 설명**

- Docker Compose의 YAML 병합 기능
- 기본 파일(docker-compose.yml)의 해당 섹션을 **완전히 대체**
- 환경변수 의존성 제거 → dotenvx 없이도 로컬 실행 가능

**로컬 개발 메모리 설정**

| 서비스 | 메모리 | 이유 |
|--------|--------|------|
| backend | 1024M | `nest start --watch` TypeScript 컴파일 |
| frontend | 512M | Vite 개발 서버 |
| redis | 256M | 로컬 캐시 용도 |

<br>

---

### [Docker] Volume과 node_modules 동기화 문제

> 2026-01-28

**증상**

`origin/develop` 브랜치 머지 후, 새로 추가된 패키지를 Docker 컨테이너가 인식하지 못함

```
Cannot find module '@slack/web-api' or its corresponding type declarations.
```

**확인된 사항**

| 항목 | 결과 |
|------|------|
| `backend/package.json`에 `@slack/web-api: ^7.13.0` | ✅ 존재 |
| `pnpm-lock.yaml`에 해당 패키지 | ✅ 존재 |
| 로컬 `pnpm install` 실행 | ✅ 정상 설치 |
| Docker 컨테이너에서 모듈 인식 | ❌ 실패 |

**시도했지만 실패한 방법들**

- `docker compose build --no-cache` → 실패
- `docker builder prune -f` → 실패
- 컨테이너 재시작 → 실패

**원인**

`docker-compose.dev.yml`의 Volume 구조가 문제:

```yaml
backend:
  build:
    target: deps  # Dockerfile의 deps 스테이지에서 pnpm install 실행
  command: sh -c "prisma migrate... && start:dev"  # ← pnpm install 없음!
  volumes:
    - backend-node-modules:/app/backend/node_modules  # Volume 마운트
```

**문제의 흐름**

```
1. [빌드 시] deps 스테이지에서 pnpm install 실행
   → 이미지 내 node_modules에 새 패키지 설치됨

2. [컨테이너 시작 시] Volume이 마운트됨
   → /app/backend/node_modules 위치에 기존 볼륨이 마운트
   → 볼륨에는 이전 버전의 node_modules가 캐시되어 있음
   → 빌드한 node_modules가 오래된 볼륨 내용으로 덮어씌워짐

3. [앱 실행] 새 패키지를 찾을 수 없음 → 에러!
```

**핵심 포인트**

- Volume은 Docker 빌드 캐시와 **별개로 관리됨**
- `--no-cache` 옵션은 빌드 레이어 캐시만 삭제하고, Volume은 영향받지 않음
- **컨테이너 시작 시 `pnpm install`이 없어서 볼륨과 lockfile이 동기화되지 않음**

**해결**

컨테이너 시작 시 `pnpm install --frozen-lockfile` 추가:

```yaml
# Before
command: sh -c "prisma migrate... && start:dev"

# After
command: sh -c "pnpm install --frozen-lockfile && prisma migrate... && start:dev"
```

**작동 원리**

```
1. [컨테이너 시작] Volume 마운트 (기존 패키지 있을 수도, 없을 수도)
2. [pnpm install] lockfile과 비교
   - 변경 없으면 → 빠르게 스킵 (1-2초)
   - 새 패키지 있으면 → 설치
3. [앱 실행] 항상 최신 패키지 상태
```

**부가 변경 - Anonymous Volume (선택사항)**

Named Volume을 Anonymous Volume으로 변경:

| 구분 | Named Volume | Anonymous Volume |
|------|--------------|------------------|
| 문법 | `backend-node-modules:/app/backend/node_modules` | `/app/backend/node_modules` |
| 관리 | 이름으로 관리, `docker volume ls`에서 보임 | 랜덤 해시로 저장 |
| volumes 섹션 | 하단에 정의 필요 | 불필요 |

**중요:** Anonymous Volume은 코드 간결화 목적이며, **핵심 해결책은 startup install**이다. Named Volume + startup install도 동일하게 동작한다.

**최종 변경 사항**

```yaml
backend:
  command: sh -c "pnpm install --frozen-lockfile && pnpm --filter backend prisma migrate deploy && pnpm --filter backend prisma generate && pnpm --filter backend start:dev"
  volumes:
    - ./backend:/app/backend
    - /app/backend/node_modules  # Anonymous Volume

frontend:
  command: sh -c "pnpm install --frozen-lockfile && pnpm --filter frontend exec vite --host 0.0.0.0 --port 8080"
  volumes:
    - ./frontend:/app/frontend
    - /app/frontend/node_modules  # Anonymous Volume
```

**수정 파일**

- `docker-compose.dev.yml`

**관련 명령어**

```bash
# 기존 Named Volume 삭제 (마이그레이션 시 필요)
docker volume rm web20-bibimbap_backend-node-modules
docker volume rm web20-bibimbap_frontend-node-modules

# 컨테이너 + 볼륨 함께 삭제
docker compose down -v

# 컨테이너만 삭제 (볼륨 유지)
docker compose down

# 재시작
pnpm docker:local:down && pnpm docker:local:up
```

**요약**

| 구분 | 내용 |
|------|------|
| **문제** | Volume에 캐시된 옛날 node_modules가 새 빌드를 덮어씀 |
| **원인** | 컨테이너 시작 시 lockfile과 동기화하는 과정이 없음 |
| **핵심 해결책** | `pnpm install --frozen-lockfile`을 startup command에 추가 |
| **부가 변경** | Named → Anonymous Volume (선택사항, 코드 간결화) |

**참고 자료**

- [pnpm 공식 Docker 문서](https://pnpm.io/docker)
- [Docker node_modules Management (Medium)](https://medium.com/@duckdevv/docker-node-modules-management-why-anonymous-volume-is-the-right-answer-247fbc14c481)
- [pnpm + Docker 모노레포 이슈](https://github.com/pnpm/pnpm/issues/3114)

<br>

---

[← 트러블슈팅 목차로 돌아가기](./트러블슈팅)
