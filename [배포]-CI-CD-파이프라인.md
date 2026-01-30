# 배포: CI/CD 파이프라인

> 이 문서는 BookstCamp 프로젝트의 CI/CD 파이프라인을 설명합니다.
> GitHub Actions를 사용하여 자동화된 테스트와 배포를 수행합니다.

<br>

## 목차

- [파이프라인 개요](#파이프라인-개요)
- [CI 파이프라인](#ci-파이프라인)
- [Production 배포 파이프라인](#production-배포-파이프라인)
- [자동 롤백](#자동-롤백)
- [워크플로우 파일](#워크플로우-파일)

<br>

---

## 파이프라인 개요

```mermaid
graph LR
    subgraph CI["CI (PR → develop)"]
        A[PR 생성] --> B[Lint & Test]
        B --> C[Docker Build]
        C --> D{CI 성공?}
    end

    subgraph CD["CD (push → main)"]
        E[main 머지] --> F[Build & Push]
        F --> G[Deploy to Server]
        G --> H[Deploy Monitoring]
        G --> I{배포 성공?}
        I -->|실패| J[자동 롤백]
    end

    D -->|성공| E
```

| 단계 | 트리거 | 목적 |
|------|--------|------|
| **CI** | PR → develop | 코드 품질 검증, 빌드 테스트 |
| **CD** | push → main | 프로덕션 배포, 모니터링 배포 |

<br>

---

## CI 파이프라인

### 트리거 조건

```yaml
on:
  pull_request:
    branches:
      - develop
```

- `develop` 브랜치로 PR 생성 시 자동 실행
- 동일 브랜치에서 새 푸시 시 이전 워크플로우 자동 취소

### Job 구성

```mermaid
graph TB
    subgraph CI["CI 파이프라인"]
        subgraph Parallel["병렬 실행"]
            A["lint-and-test<br/>(backend)"]
            B["lint-and-test<br/>(frontend)"]
            C["build-docker-images<br/>(backend)"]
            D["build-docker-images<br/>(frontend)"]
        end
        E["ci-success<br/>(게이트)"]
    end

    A --> E
    B --> E
    C --> E
    D --> E
```

### lint-and-test Job

Backend와 Frontend를 매트릭스로 병렬 실행:

| 단계 | Backend | Frontend |
|------|---------|----------|
| 1. 의존성 설치 | ✅ | ✅ |
| 2. Prisma generate | ✅ | - |
| 3. ESLint | ✅ | ✅ |
| 4. TypeScript 체크 | ✅ | ✅ |
| 5. 단위 테스트 | ✅ | ✅ |
| 6. 통합 테스트 | ✅ | - |
| 7. 빌드 | ✅ | ✅ |

### build-docker-images Job

- lint-and-test와 **병렬 실행** (CI 시간 단축)
- Docker 이미지 빌드 검증 (push 없음)
- GitHub Actions 캐시 사용

### ci-success Job

- 모든 Job 완료 후 게이트 역할
- PR 머지 조건으로 사용

<br>

---

## Production 배포 파이프라인

### 트리거 조건

```yaml
on:
  push:
    branches:
      - main
  workflow_dispatch:  # 수동 실행 가능
```

- `main` 브랜치에 푸시 시 자동 실행
- GitHub Actions UI에서 수동 실행 가능

### 동시성 제어

```yaml
concurrency:
  group: deploy-production
  cancel-in-progress: false
```

- 프로덕션 배포는 **한 번에 하나씩만** 실행
- 진행 중인 배포가 있으면 새 배포는 대기

### Job 구성

```mermaid
graph TB
    subgraph CD["Production 배포"]
        A["build-and-push<br/>(backend)"]
        B["build-and-push<br/>(frontend)"]
        C["deploy"]
        D["deploy-monitoring"]
        E["rollback<br/>(실패 시)"]
    end

    A --> C
    B --> C
    C --> D
    C -->|실패| E
```

### build-and-push Job

| 단계 | 설명 |
|------|------|
| 1. NCP Registry 로그인 | `secrets.NCP_REGISTRY_*` 사용 |
| 2. 버전 추출 | `package.json`에서 버전 읽기 |
| 3. Docker 이미지 빌드 | 멀티스테이지 빌드 |
| 4. 이미지 푸시 | 2개 태그로 푸시 |

**생성되는 이미지 태그:**

```
{NCP_REGISTRY_URL}/bookstcamp-backend:production-latest
{NCP_REGISTRY_URL}/bookstcamp-backend:v{version}
{NCP_REGISTRY_URL}/bookstcamp-frontend:production-latest
{NCP_REGISTRY_URL}/bookstcamp-frontend:v{version}
```

### deploy Job

```mermaid
sequenceDiagram
    participant GA as GitHub Actions
    participant S as Production Server

    GA->>GA: dotenvx로 DATABASE_URL 복호화
    GA->>GA: deploy.env 생성
    GA->>S: SCP 파일 전송
    GA->>S: SSH 접속
    S->>S: deploy.sh 실행
    S-->>GA: 배포 결과
    GA->>S: 컨테이너 상태 확인
    GA->>S: 리소스 사용량 확인
```

**전송되는 파일:**

| 파일/폴더 | 용도 |
|-----------|------|
| `scripts/` | 배포 스크립트 |
| `nginx/` | Nginx 설정 |
| `docker-compose.yml` | 컨테이너 구성 |
| `.env.production` | 암호화된 환경변수 |
| `.deploy.env` | 복호화된 임시 환경변수 |

### deploy-monitoring Job

- deploy Job 성공 후 실행
- 모니터링 서버에 Prometheus, Grafana 배포
- `docker-compose.monitoring.yml` 사용

<br>

---

## 자동 롤백

### 트리거 조건

```yaml
rollback:
  needs: deploy
  if: failure()
```

- `deploy` Job이 **실패**하면 자동 실행
- 수동 개입 없이 이전 상태로 복원

### 롤백 프로세스

```mermaid
sequenceDiagram
    participant GA as GitHub Actions
    participant S as Production Server

    Note over GA: deploy Job 실패 감지
    GA->>S: SSH 접속
    S->>S: rollback.sh 실행
    S->>S: 컨테이너 중지
    S->>S: 이전 이미지로 재시작
    S-->>GA: 롤백 완료
    GA->>GA: 로그 확인 안내 메시지
```

### 롤백 후 조치

롤백이 발생하면 GitHub Actions 로그에 다음 메시지가 표시됩니다:

```
Production deployment failed and was rolled back
Please check the logs and fix the issue before redeploying
Investigate: ssh user@host 'cd ~/bookstcamp && docker compose logs'
```

<br>

---

## 워크플로우 파일

| 파일 | 용도 |
|------|------|
| `.github/workflows/ci.yml` | CI 파이프라인 |
| `.github/workflows/deploy-production.yml` | Production 배포 |

### 필요한 GitHub Secrets

| Secret | 용도 |
|--------|------|
| `NCP_REGISTRY_URL` | NCP Container Registry URL |
| `NCP_REGISTRY_USERNAME` | Registry 사용자명 |
| `NCP_REGISTRY_PASSWORD` | Registry 비밀번호 |
| `DOTENVX_PRIVATE_KEY_PRODUCTION` | 환경변수 복호화 키 |
| `PRODUCTION_SERVER_HOST` | App 서버 호스트 |
| `PRODUCTION_SERVER_USER` | App 서버 사용자 |
| `PRODUCTION_SSH_PRIVATE_KEY` | App 서버 SSH 키 |
| `MONITORING_SERVER_HOST` | 모니터링 서버 호스트 |
| `MONITORING_SERVER_USER` | 모니터링 서버 사용자 |
| `MONITORING_SSH_PRIVATE_KEY` | 모니터링 서버 SSH 키 |
| `GRAFANA_ADMIN_USER` | Grafana 관리자 ID |
| `GRAFANA_ADMIN_PASSWORD` | Grafana 관리자 비밀번호 |

<br>

---

## 관련 문서

- [배포 절차]([배포]-배포-절차) - 배포 스크립트 상세
- [롤백 가이드]([배포]-롤백-가이드) - 수동 롤백 방법
- [환경변수 관리]([배포]-환경변수-관리) - Secrets 관리
- [배포 / CI/CD]([트러블슈팅]-배포-CI-CD) - 배포 관련 문제 해결

