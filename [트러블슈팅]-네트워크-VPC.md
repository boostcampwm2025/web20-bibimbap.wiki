# 트러블슈팅: 네트워크 / VPC

> - 이 문서는 BookstCamp 프로젝트의 네트워크 및 VPC 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-27 | [Public vs Private Subnet 개념 정리](#네트워크-public-vs-private-subnet-개념-정리) |
| 2026-01-27 | [Internet Gateway vs NAT Gateway](#네트워크-internet-gateway-vs-nat-gateway) |
| 2026-01-27 | [NCP VPC 특징 및 제약사항](#네트워크-ncp-vpc-특징-및-제약사항) |
| 2026-01-27 | [Cloud Functions VPC 연결 제약](#네트워크-cloud-functions-vpc-연결-제약) |
| 2026-01-27 | [VPC 베스트 프랙티스](#네트워크-vpc-베스트-프랙티스) |

<br>

---

### [네트워크] Public vs Private Subnet 개념 정리

> 2026-01-27

**정의**

| Subnet 타입 | 정의 | 특징 |
|------------|------|------|
| **Public** | Internet Gateway로 직접 라우팅되는 서브넷 | 공인 IP 할당 가능, 외부 접근 가능 |
| **Private** | Internet Gateway 경로가 없는 서브넷 | 공인 IP 할당 불가, 외부 직접 접근 불가 |

**비유**

```
┌─────────────────────────────────────┐
│           인터넷 (바깥 세상)           │
└─────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────┐
│  1층 로비 (Public Subnet)            │
│  • 안내데스크 (Nginx)                │
│  • 누구나 들어올 수 있음              │
└─────────────────────────────────────┘
                 │
            출입카드 필요
                 │
                 ▼
┌─────────────────────────────────────┐
│  지하 금고 (Private Subnet)          │
│  • 금고 (Database)                  │
│  • 직원만 접근 가능                  │
└─────────────────────────────────────┘
```

**왜 Subnet을 분리하는가?**

| 이유 | 설명 |
|------|------|
| **보안** | 외부 노출 최소화, 공격 표면 감소 |
| **네트워크 격리** | 장애 전파 방지, 서비스별 트래픽 분리 |
| **접근 제어** | Subnet 단위로 ACL/ACG 적용 가능 |
| **비용 최적화** | Private 서버는 공인 IP 불필요 → IP 비용 절감 |
| **규정 준수** | 민감 데이터는 Private Subnet 필수 (금융, 의료 등) |
| **확장성** | 용도별 분리 → 서버 추가 시 명확한 구조 |

**"공인 IP 안 주면 Public이어도 괜찮지 않나?"**

| 방법 | 인바운드 차단 | 아웃바운드 통제 | 실수 방지 |
|------|--------------|----------------|----------|
| Public + 공인IP 없음 | O | X (직접 나갈 수 있음) | X |
| **Private Subnet** | O | O (NAT 통해서만) | O |

**핵심 차이:**
- Public Subnet은 Internet Gateway 경로가 **있음** (라우팅 테이블에 존재)
- Private Subnet은 Internet Gateway 경로가 **없음**
- 단순히 공인 IP 유무가 아니라 **라우팅 설정**이 차이

**라우팅 테이블**

서브넷마다 "어디로 갈지" 정해주는 이정표.

| Public Subnet | Private Subnet |
|---------------|----------------|
| 10.0.0.0/16 → local | 10.0.0.0/16 → local |
| **0.0.0.0/0 → Internet Gateway** | **0.0.0.0/0 → NAT Gateway** |

**핵심**: `0.0.0.0/0` (모든 외부 트래픽)이 어디로 가는지가 Public/Private 차이

<br>

---

### [네트워크] Internet Gateway vs NAT Gateway

> 2026-01-27

**Internet Gateway**

| 항목 | 설명 |
|------|------|
| 위치 | VPC 레벨 (서브넷 안이 아님) |
| 역할 | VPC와 인터넷 연결 |
| 특징 | VPC에 1개만 존재, 모든 서브넷이 공유 |

**NAT Gateway**

| 항목 | 설명 |
|------|------|
| 위치 | Public Subnet 안에 생성 (NCP는 전용 서브넷) |
| 역할 | Private Subnet → 인터넷 아웃바운드 통신 중개 |
| 특징 | 사설IP ↔ 공인IP 변환 |

**NAT Gateway가 Public Subnet에 있어야 하는 이유**

NAT Gateway도 인터넷에 나가야 하므로 Internet Gateway 경로가 있는 곳(Public)에 있어야 함.

```
Private 서버 (10.0.2.5)
    │
    │ "apt update" 요청
    ▼
NAT Gateway (Public Subnet)
    │
    │ 출발지 IP를 10.0.2.5 → 공인IP로 변환
    ▼
Internet Gateway
    │
    ▼
인터넷
```

**비유**

- **Private 서버** = 집 밖으로 못 나가는 사람
- **NAT Gateway** = 심부름꾼
- **심부름꾼은 밖에 나갈 수 있어야 함** → Public Subnet에 있어야 함

**VPC 내부 통신**

같은 VPC 안이면 서브넷 간 통신은 기본으로 가능.

```
┌───────────────────────────────────────────┐
│  VPC (10.0.0.0/16)                        │
│                                           │
│  ┌─────────────────────┐                  │
│  │ Public Subnet       │                  │
│  │ [App 서버 10.0.1.5] │                  │
│  └─────────┬───────────┘                  │
│            │                              │
│            │  VPC 내부 통신 (자동)         │
│            │  10.0.0.0/16 → local         │
│            │                              │
│  ┌─────────▼───────────┐                  │
│  │ Private Subnet      │                  │
│  │ [DB 서버 10.0.2.10] │                  │
│  └─────────────────────┘                  │
│                                           │
└───────────────────────────────────────────┘
```

- **Public ↔ Private** 통신: 가능 (내부 IP로)
- **NAT Gateway 필요?**: 인터넷 나갈 때만. VPC 내부 통신은 불필요
- **필요한 것**: ACG(보안그룹)만 열어주면 됨

<br>

---

### [네트워크] NCP VPC 특징 및 제약사항

> 2026-01-27

**NCP vs AWS 차이점**

NCP(네이버 클라우드)는 AWS와 다른 점이 있음.

**전용 서브넷 정책**

NCP는 용도별로 **전용 서브넷**을 요구함.

| 서브넷 용도 | 배치 가능 | 서버 배치 |
|------------|----------|----------|
| **일반** | 서버, DB 등 | O |
| **NATGW** | NAT Gateway만 | X |
| **LOADBALANCER** | Load Balancer만 | X |

**AWS는 같은 서브넷에 섞어서 배치 가능하지만, NCP는 불가.**

**NCP 구조 예시**

```
┌─────────────────────────────────┐
│ Public Subnet (일반)            │  ← 서버용
│   [웹서버] [모니터링서버]        │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│ NAT Gateway Subnet (NATGW)      │  ← NAT Gateway 전용
│   [NAT Gateway]                 │
│   (서버 배치 불가)               │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│ Private Subnet (일반)           │  ← 서버용
│   [DB서버]                      │
└─────────────────────────────────┘
```

**클라우드 vs 전통 네트워크**

기본 개념은 동일 (IP 주소, 서브넷/CIDR, 라우팅, NAT, 방화벽 규칙)

| 항목 | 전통 네트워크 | 클라우드 |
|------|--------------|---------|
| 장비 | 물리 장비 구매 | 클릭으로 생성 |
| 연결 | 케이블 | 설정만 하면 됨 |
| 확장 | 장비 추가 구매 | 바로 추가 가능 |
| 위치 | 물리적 위치 중요 | 논리적 분리 |
| 비용 | 초기 비용 높음 | 사용량 기반 |

**홉(Hop) 개념**

- **전통 네트워크**: 라우터마다 홉 증가, 홉 수 = 지연시간/장애지점
- **클라우드 VPC 내부**: 홉 개념 거의 의미 없음 (SDN으로 추상화)

**클라우드에서 중요한 것**: 홉 수보다 **리전/가용영역**, **서브넷 구조**, **라우팅 테이블**, **보안그룹**

<br>

---

### [네트워크] Cloud Functions VPC 연결 제약

> 2026-01-27

**NCP Cloud Functions**

서버리스 서비스. AWS Lambda와 유사.

**VPC 연결 여부**

| 용도 | VPC 연결 필요 |
|------|--------------|
| NCP API 호출 (서버 시작/종료) | **선택** (인터넷 통신) |
| VPC 내부 리소스 접근 (DB, 서버 등) | **필요** |

**VPC 연결 시 제약**

- **KR-2 Zone Private Subnet만** 연결 가능
- KR-1 Subnet 지원은 준비 중
- KR-2에 연결해도 KR-1 리소스 접근은 가능

**서버 시작/종료 스케줄링**

```
Cloud Functions
      │
      ▼
  NCP API 호출 (https://ncloud.apigw.ntruss.com)
      │
      ▼
  서버 시작/종료 명령
```

NCP API는 공인 URL이므로 **이론상 VPC 연결 없이도 가능**. 단, 콘솔에서 VPC 설정이 필수인지 선택인지 직접 확인 필요.

**VPC 연결 설정 화면 (콘솔)**

```
VPC 연결 정보
VPC를 선택하면 하위의 Subnet 목록을 확인할 수 있습니다.
액션 당 하나의 VPC만 선택할 수 있으며, VPC에 속한 Subnet 중
Private Subnet만 선택 가능합니다.

VPC 액션에서 인터넷 연결을 위해 Subnet의 NAT Gateway를 설정해야 합니다.
```

**Cloud Functions 액션 타입**

| 타입 | 설명 |
|------|------|
| **일반 액션** | 기본 함수, API 호출 등 |
| **웹 액션** | HTTP 엔드포인트로 노출 (외부 호출 가능) |
| **시퀀스 액션** | 여러 액션을 순차 실행 |
| **시퀀스 웹 액션** | 시퀀스를 웹으로 노출 |

**서버 스케줄링 용도**

- **일반 액션** 사용
- Trigger에 cron 표현식 설정
- NCP API 호출로 서버 시작/정지

<br>

---

### [네트워크] VPC 베스트 프랙티스

> 2026-01-27

**Defense in Depth (심층 방어) 전략**

> "Public은 통제된 진입점, Private은 워크로드와 데이터용"
> — AWS Security Maturity Model

AWS 베스트 프랙티스에서 가장 중요한 설계 패턴 중 하나는 **서브넷을 Private과 Public으로 분리**하는 것.

**NAT Gateway 위치 (AWS 공식 문서)**

> "The NAT gateway must be in a public subnet with a route table that routes internet traffic to an internet gateway."

NAT Gateway는 **반드시 Public Subnet**에 있어야 하며, Internet Gateway로 라우팅되는 경로가 있어야 함.

**멀티티어 애플리케이션 설계**

| 티어 | 위치 | 예시 |
|------|------|------|
| 프론트엔드 | Public Subnet | Load Balancer, Nginx |
| 백엔드 | Private Subnet | API 서버, 애플리케이션 |
| 데이터 | Private Subnet | DB, Redis, 캐시 |

**Blast Radius 최소화**

워크로드 분리 안 하면 → 하나 뚫리면 전체 위험
워크로드 분리하면 → 피해 범위 제한

**Zero Trust 적용**

- Subnet만 믿지 말고 Security Group/ACL 함께 사용
- 모든 접근 요청 검증
- 내부 위협도 방어

**가용영역(AZ) 분산**

고가용성을 위해:
- 서브넷은 하나의 AZ에만 존재
- 여러 AZ에 서브넷 분산 배치 권장
- NAT Gateway도 AZ별로 하나씩 (단일 장애점 방지)

**DB는 무조건 Private**

DB 보안 원칙:
1. Private Subnet에 배치
2. Security Group으로 웹서버 SG에서만 접근 허용
3. 인터넷 직접 노출 금지

**Public Subnet에 두는 것**
- Load Balancer
- NAT Gateway
- Bastion Host (점프 서버)
- 외부 접근이 필요한 서비스

**Private Subnet에 두는 것**
- Database
- Redis / Cache
- Backend API 서버
- 내부 서비스

**우리 프로젝트 현재 구조**

- Public Subnet 1개 (10.0.0.0/16, KR-1)
- 모든 서버가 같은 서브넷에 있음
- ACG로 방화벽 설정

**베스트 프랙티스 구조**

```
Public Subnet (KR-1)
├── bookstcamp-server (Nginx + Backend + Frontend)
├── staging-server
└── bookstcamp-monitoring (Grafana)

NAT Gateway Subnet (KR-1, NATGW 전용)
└── NAT Gateway

Private Subnet (KR-1)
├── bookstcamp-db (PostgreSQL)
└── staging-db (PostgreSQL)

Private Subnet (KR-2, Cloud Functions용)
└── Cloud Functions VPC 연결용
```

**현실적 판단**

- **보안만 고려하면**: 현재 구조로도 충분 (공인 IP 없는 서버는 외부 접근 불가)
- **Cloud Functions 사용하려면**: KR-2에 Private Subnet 필요 (VPC 연결 시)
- **학습 목적**: Public/Private 분리 경험해보는 것도 좋음

**핵심 요약**

1. **Public/Private 차이는 라우팅 테이블** (공인 IP 유무가 아님)
2. **NAT Gateway는 Public Subnet에** (인터넷 나가야 하니까)
3. **같은 VPC 안이면 서브넷 간 통신 가능** (ACG만 열어주면 됨)
4. **NCP는 전용 서브넷 필요** (NATGW, LB 용도 분리)
5. **전통 네트워크 개념은 동일, 구현만 다름**

**참고 자료**

- [AWS VPC - Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [AWS VPC - NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [AWS Security Maturity Model - VPCs](https://maturitymodel.security.aws.dev/en/2.-foundational/vpcs/)
- [NCP NAT Gateway](https://www.ncloud.com/v2/product/networking/natGateway)
- [NCP Cloud Functions](https://www.ncloud.com/v2/product/compute/cloudFunctions)
- [NCP Subnet Management](https://guide.ncloud-docs.com/docs/vpc-subnetmanage-vpc)

<br>

---

[← 트러블슈팅 목차로 돌아가기](./트러블슈팅)
