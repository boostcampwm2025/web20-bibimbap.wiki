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

### Job 구성

<p align="center">
  <img src="./diagrams/cicd-ci-jobs.svg" height="600">
</p>

| Job | 설명 |
|-----|------|
| **lint-and-test** | ESLint, TypeScript 체크, 테스트 (Backend/Frontend 병렬) |
| **build-docker-images** | Docker 이미지 빌드 검증 |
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
| `NCP_REGISTRY_*` | Container Registry 인증 |
| `DOTENVX_PRIVATE_KEY_PRODUCTION` | 환경변수 복호화 |
| `PRODUCTION_SERVER_*` | App 서버 SSH |
| `MONITORING_SERVER_*` | 모니터링 서버 SSH |
| `GRAFANA_ADMIN_*` | Grafana 인증 |

