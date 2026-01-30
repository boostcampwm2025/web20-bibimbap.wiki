# 배포: CI/CD 파이프라인

> GitHub Actions를 사용한 자동화된 테스트와 배포

## 파이프라인 개요

<p align="center">
  <img src="./diagrams/cicd-overview.svg" width="800">
</p>

| 단계 | 트리거 | 목적 |
|------|--------|------|
| **CI** | PR → develop | 코드 품질 검증, 빌드 테스트 |
| **CD** | push → main | 프로덕션 배포 |

<br>

---

## CI 파이프라인

### 트리거

```yaml
on:
  pull_request:
    branches: [develop]
```

- 동일 브랜치에서 새 푸시 시 이전 워크플로우 자동 취소

### Job 구성

<p align="center">
  <img src="./diagrams/cicd-ci-jobs.svg" height="600">
</p>

| Job | 설명 |
|-----|------|
| **lint-and-test** | ESLint, TypeScript 체크, 테스트 (Backend/Frontend 병렬) |
| **build-docker-images** | Docker 이미지 빌드 검증 (lint-and-test와 병렬) |
| **ci-success** | 모든 Job 완료 게이트 (PR 머지 조건) |

<br>

---

## Production 배포

### 트리거

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:  # 수동 실행
```

### 동시성 제어

```yaml
concurrency:
  group: deploy-production
  cancel-in-progress: false
```

- 프로덕션 배포는 **한 번에 하나씩만** 실행
- 진행 중인 배포가 있으면 새 배포는 대기

### Job 구성

<p align="center">
  <img src="./diagrams/cicd-cd-jobs.svg" width="445">
</p>

| Job | 설명 |
|-----|------|
| **build-and-push** | NCP Registry에 이미지 푸시 |
| **deploy** | SSH로 서버 배포 |
| **deploy-monitoring** | 모니터링 서버 배포 |
| **rollback** | 배포 실패 시 자동 롤백 |

### 전송 파일

| 파일/폴더 | 용도 |
|-----------|------|
| `scripts/` | 배포 스크립트 |
| `nginx/` | Nginx 설정 |
| `docker-compose.yml` | 컨테이너 구성 |
| `.env.production` | 암호화된 환경변수 |

### 이미지 태그

```
{NCP_REGISTRY}/bookstcamp-backend:production-latest
{NCP_REGISTRY}/bookstcamp-backend:v{version}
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
| `NCP_REGISTRY_URL` | Container Registry URL |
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

