# 트러블슈팅: 인프라 / Terraform

> - 이 문서는 BookstCamp 프로젝트의 인프라 및 Terraform 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-21 | [NIC 이름 변경 시 서버 재생성](#인프라-terraform-nic-이름-변경-시-서버-재생성-문제) |
| 2026-01-22 | [모니터링 서버 분리](#인프라-모니터링-서버-분리-및-구성) |
| 2026-01-22 | [ACG 규칙 설정](#인프라-acg-규칙-설정) |
| 2026-01-22 | [앱 서버 → DB 서버 연결 문제](#인프라-앱-서버--db-서버-연결-문제) |
| 2026-01-22 | [SSH 인증 실패](#인프라-모니터링-서버-ssh-인증-실패) |
| 2026-01-22 | [Docker Compose 미설치](#인프라-모니터링-서버-docker-compose-미설치) |
| 2026-01-22 | [모니터링 서버 설정 체크리스트](#인프라-모니터링-서버-설정-체크리스트) |
| 2026-01-27 | [스테이징 환경 구축](#인프라-스테이징-환경-구축) |
| 2026-01-27 | [Terraform 스테이징 서버 Import](#인프라-terraform-스테이징-서버-import) |

<br>

---

### [인프라] Terraform NIC 이름 변경 시 서버 재생성 문제

> 2026-01-21

**증상**

`terraform plan` 실행 시 `# forces replacement` 표시되며 서버가 삭제/재생성 예정으로 나타남

**원인**

NCP(Naver Cloud Platform)에서 Network Interface 이름이 변경되면 NIC가 재생성되고, 이에 따라 연결된 서버도 함께 재생성됨

**해결**

NIC 이름을 절대 변경하지 않도록 주의. 현재 NIC 이름은 다음과 같이 고정:

```hcl
ncloud_network_interface.app  → "nic-xxxxxxx"
ncloud_network_interface.db   → "nic-xxxxxxx"
```

<br>

---

### [인프라] 모니터링 서버 분리 및 구성

> 2026-01-22

**이전 구성**

앱 서버에 Prometheus + Grafana를 함께 배치하여 리소스 경쟁 우려가 있었음

**변경된 구성**

- 별도 모니터링 서버 생성
- Prometheus가 VPC 내부 IP로 앱/DB 서버 메트릭 수집
- ACG 규칙: Grafana(3000)만 외부 허용, 나머지는 VPC 내부만

**파일 구조**

| 파일 | 용도 |
|------|------|
| `docker-compose.monitoring.yml` | 모니터링 서버 전용 (Prometheus, Grafana) |
| `prometheus.monitoring.yml` | VPC 내부 IP로 스크래핑 설정 |
| `docker-compose.yml` | 앱 서버 (node-exporter, redis-exporter 포함) |

<br>

---

### [인프라] ACG 규칙 설정

> 2026-01-22

**app-acg**

| 포트 | 소스 | 용도 |
|------|------|------|
| 22 | 관리자 IP | SSH |
| 80, 443 | 0.0.0.0/0 | HTTP/HTTPS |
| 9100 | VPC CIDR | Node Exporter (VPC) |
| 9121 | VPC CIDR | Redis Exporter (VPC) |
| 3001 | VPC CIDR | Backend (VPC) |

**monitoring-acg**

| 포트 | 소스 | 용도 |
|------|------|------|
| 22 | 관리자 IP | SSH |
| 3000 | 0.0.0.0/0 | Grafana |
| 9090 | VPC CIDR | Prometheus (VPC) |

<br>

---

### [인프라] 앱 서버 → DB 서버 연결 문제

> 2026-01-22

**증상**

앱 서버에서 DB 서버로 연결 불가 (PostgreSQL 5432 포트)

**원인**

Terraform ACG 규칙에 아웃바운드 규칙 누락

**해결**

`terraform/main.tf`에 아웃바운드 규칙 추가:

```hcl
resource "ncloud_access_control_group_rule" "app_outbound_db" {
  access_control_group_no = ncloud_access_control_group.app.id
  outbound {
    protocol    = "TCP"
    ip_block    = "<DB_SERVER_IP>/32"  # DB 서버 내부 IP
    port_range  = "5432"
  }
}
```

<br>

---

### [인프라] 모니터링 서버 SSH 인증 실패

> 2026-01-22

**증상**

```
Permission denied (publickey,password)
```

GitHub Actions에서 모니터링 서버로 SSH 접속 실패

**원인**

- 앱 서버의 SSH 공개키가 모니터링 서버의 `~/.ssh/authorized_keys`에 등록되지 않음
- NCP에서 새 서버 생성 시 SSH 키가 자동으로 복사되지 않음

**해결**

1. 앱 서버에서 공개키 확인: `cat ~/.ssh/authorized_keys`
2. 모니터링 서버에서 키 추가:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo "ssh-rsa AAAA...전체키..." >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**검증**

```bash
# 앱 서버에서 모니터링 서버로 비밀번호 없이 접속 확인
ssh root@<MONITORING_SERVER_IP>
```

<br>

---

### [인프라] 모니터링 서버 Docker Compose 미설치

> 2026-01-22

**증상**

```
unknown shorthand flag: 'f' in -f
docker: unknown command: docker compose
```

**원인**

- 모니터링 서버에 Docker는 설치되어 있으나 Docker Compose V2 플러그인 미설치
- NCP Ubuntu 이미지에 Docker Compose가 기본 포함되지 않음

**해결**

Docker 공식 문서 방법으로 수동 설치:

```bash
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker} && \
mkdir -p $DOCKER_CONFIG/cli-plugins && \
curl -SL https://github.com/docker/compose/releases/download/v5.0.1/docker-compose-linux-x86_64 \
  -o $DOCKER_CONFIG/cli-plugins/docker-compose && \
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose && \
docker compose version
```

**참고:** Docker 공식 apt 저장소가 추가되어 있으면 `sudo apt install docker-compose-plugin`으로 설치 가능

<br>

---

### [인프라] 모니터링 서버 설정 체크리스트

> 2026-01-22

새 모니터링 서버 설정 시 확인사항:

**1. SSH 키 설정**
- 앱 서버 공개키를 `~/.ssh/authorized_keys`에 추가
- 권한: `~/.ssh/` (700), `authorized_keys` (600)

**2. Docker Compose 설치**
- `docker compose version`으로 확인
- 없으면 공식 문서 방법으로 설치

**3. ACG 규칙 확인**
- SSH(22): 앱 서버 또는 관리자 IP 허용
- Grafana(3000): 외부 허용
- Prometheus(9090): VPC 내부만

**4. 필요 파일**
- `docker-compose.monitoring.yml`
- `prometheus.monitoring.yml`
- `.env.monitoring` (Grafana 인증정보)
- `grafana/provisioning/` (대시보드, 데이터소스)

<br>

---

### [인프라] 스테이징 환경 구축

> 2026-01-27

**목적**

k6 부하 테스트를 위한 스테이징 서버 구축. 비용 절감을 위해 테스트 시에만 서버 실행.

**왜 스테이징 환경이 필요한가?**

프로덕션 서버에서 부하 테스트를 하면:
- 실제 사용자에게 영향
- 더미 데이터로 운영 DB 오염
- 장애 발생 시 서비스 중단

**방법 검토**

| 방법 | 설명 | 장점 | 단점 |
|------|------|------|------|
| 같은 서버 포트 분리 | 포트만 다르게 | 비용 절감 | 리소스 경쟁, 프로덕션 영향 |
| 별도 서버 | 완전 분리 | 안전 | 비용 발생 |
| 임시 서버 (스케줄링) | 테스트 시에만 실행 | 비용 최소화 | 설정 복잡 |

**선택한 방법**

**별도 서버 + 스케줄링**으로 비용 최소화

- staging-server: 앱 서버 (평일 주간만 실행)
- staging-db: DB 서버 (같이 스케줄링)
- Cloud Functions로 자동 시작/정지

**서버 이미지 생성 및 삭제**

1. **이미지 생성**: NCP 콘솔에서 bookstcamp-server 기반 이미지 생성
2. **스테이징 서버 생성**: 해당 이미지로 staging-server, staging-db 생성
3. **이미지 삭제**: 서버 생성 후 더 이상 필요 없어 삭제 (비용 절감)

**서버 정지 방법 (비용 절감)**

NCP 콘솔에서 서버 정지 가능. Standard 타입은 **정지 시 디스크 요금만** 부과.

| 정지 가능 조건 | 설명 |
|---------------|------|
| Standard, High Memory, High CPU, GPU, VDS | 정지 가능 |
| Compact, Micro | 정지 불가 (반납만 가능) |

**비용:**
- 정지 상태: 디스크 비용만 발생
- 공인 IP 할당 안 한 상태: 추가 IP 비용 없음

**스테이징 환경 주의사항**

1. **운영 환경과의 유사성**: 하드웨어 스펙, OS, DB 버전 일치
2. **데이터 관리**: 테스트 데이터 주기적 갱신, 민감 데이터 마스킹
3. **보안**: 불필요한 포트 차단, 접근 제어
4. **성능 모니터링**: Grafana + Prometheus 설정
5. **DB 분리 중요**: 운영 DB 사용 시 무결성 손상 위험
6. **버전 관리**: 롤백 및 복구 절차 마련
7. **문서화**: 서버 구성, 테스트 절차 기록

<br>

---

### [인프라] Terraform 스테이징 서버 Import

> 2026-01-27

**배경**

NCP 콘솔에서 기존 bookstcamp-server 이미지로 생성한 스테이징 서버들을 Terraform으로 관리하도록 import

**Import된 리소스**

```bash
# staging-server
terraform import ncloud_network_interface.staging_server 6096481
terraform import ncloud_server.staging_server 123142508

# staging-db
terraform import ncloud_network_interface.staging_db 6096577
terraform import ncloud_server.staging_db 123143191
```

**서버 정보**

| 서버 | Instance ID | NIC ID | 내부 IP |
|------|-------------|--------|---------|
| staging-server | 123142508 | 6096481 | 10.0.0.15 |
| staging-db | 123143191 | 6096577 | 10.0.0.16 |

**Terraform 코드 (terraform/main.tf)**

```hcl
resource "ncloud_network_interface" "staging_server" {
  name                  = "bookstcamp-staging-server-eth0"
  subnet_no             = ncloud_subnet.public.id
  access_control_groups = [ncloud_access_control_group.default.id]
}

resource "ncloud_server" "staging_server" {
  subnet_no                 = ncloud_subnet.public.id
  name                      = "bookstcamp-staging-server"
  server_image_product_code = "SW.VSVR.OS.LNX64.UBNTU.SVR24.G003"
  server_product_code       = "SVR.VSVR.AMD.STAND.C002.M008.G003"
  login_key_name            = "ncloud-bookstcamp-authkey"

  network_interface {
    network_interface_no = ncloud_network_interface.staging_server.id
    order                = 0
  }

  lifecycle {
    ignore_changes = [server_image_product_code, server_image_number]
  }
}
```

**staging-server 환경변수**

`.env.staging` 파일에서 staging-db 연결 정보 설정:

```
DATABASE_URL=postgresql://postgres:PASSWORD@10.0.0.16:5432/bookstcamp_staging
```

<br>

---

[← 트러블슈팅 목차로 돌아가기](./트러블슈팅)
