# ERD 다이어그램

```mermaid
erDiagram
    User ||--o{ Event : creates
    User ||--o{ Reservation : makes
    User ||--o{ AuthAccount : has
    User ||--o{ CamperOrganization : belongs_to
    User ||--o{ CamperPreRegistration : claims
    User ||--o{ EventNotification : receives
    User ||--o{ AdminInvitation : receives
    User ||--o{ AdminInvitation : sends

    Organization ||--o{ Event : hosts
    Organization ||--o{ CamperOrganization : has_members
    Organization ||--o{ CamperPreRegistration : manages

    Event ||--o{ EventSlot : contains
    Event ||--o{ EventNotification : triggers

    EventSlot ||--o{ Reservation : has

    Reservation ||--o| ReservationOutbox : has

    User {
        uuid id PK
        string username "UNIQUE"
        string name
        string avatarUrl
        Role role
        datetime createdAt
        datetime updatedAt
    }

    AuthAccount {
        uuid id PK
        AuthProvider provider
        string providerId
        string passwordHash
        uuid userId FK
    }

    Organization {
        uuid id PK
        string name
        string slackBotToken
        string slackWorkspaceId
        datetime createdAt
        datetime updatedAt
    }

    CamperOrganization {
        uuid id PK
        uuid userId FK
        uuid organizationId FK
        string camperId
        string slackMemberId
        int groupNumber
        datetime createdAt
        datetime updatedAt
    }

    CamperPreRegistration {
        uuid id PK
        uuid claimedUserId FK
        uuid organizationId FK
        string camperId
        string username
        string name
        Track track
        int groupNumber
        PreRegStatus status
        datetime createdAt
        datetime updatedAt
    }

    Event {
        int id PK
        string title
        string description
        Track track
        ApplicationUnit applicationUnit
        json slotSchema
        uuid creatorId FK
        uuid organizationId FK
        datetime startTime
        datetime endTime
        datetime createdAt
        datetime updatedAt
    }

    EventSlot {
        int id PK
        int eventId FK
        int maxCapacity
        int currentCount
        json extraInfo
        int version
    }

    Reservation {
        int id PK
        uuid userId FK
        int slotId FK
        int groupNumber
        ReservationStatus status
        datetime reservedAt
    }

    ReservationOutbox {
        int id PK
        int reservationId FK "UNIQUE"
        json payload
        string status
        datetime createdAt
    }

    Template {
        int id PK
        string title
        string description
        json slotSchema
        datetime createdAt
        datetime updatedAt
    }

    EventNotification {
        int id PK
        uuid userId FK
        int eventId FK
        string scheduledMessageId
        int notificationTime
        datetime createdAt
        datetime updatedAt
    }

    AdminInvitation {
        uuid id PK
        string githubUsername
        AdminInviteStatus status
        uuid invitedById FK
        datetime invitedAt
        datetime acceptedAt
        uuid acceptedUserId FK "UNIQUE"
        uuid userId FK
    }
```


## 설계 의도 및 주요 관계

### User - AuthAccount (인증 분리)

User와 인증 수단을 분리하여 관리합니다.

- 하나의 사용자가 여러 인증 수단을 가질 수 있음
  - GitHub OAuth
  - 내부 인증 (관리자용)
- 인증 방식이 늘어나더라도 User 구조는 변경되지 않음

**User : AuthAccount = 1 : N**

---

### Organization (조직 중심 구조)

하나의 **부스트캠프 기수**를 의미합니다.

- 이벤트, 캠퍼, 사전 등록, 슬랙 연동은 모두 Organization 기준
- 동일한 User가 여러 기수에 참여할 수 있는 구조를 전제로 설계됨

---

### 캠퍼 관리 흐름 (핵심)

#### CamperPreRegistration (사전 등록)

아직 가입하지 않은 캠퍼를 관리하기 위한 테이블입니다.

운영 흐름상, 관리자는 캠퍼가 가입하기 전에 이미 다음 정보를 알고 있습니다:
- `camperId` (예: J283)
- GitHub username
- 트랙 / 그룹 정보
- 어떤 기수에 속하는지

이를 미리 등록해두고, 캠퍼가 실제로 가입하면 사전 등록 정보와 연결합니다.

| 상태 | 설명 |
|---|---|
| `INVITED` | 가입 전 (초대됨) |
| `CLAIMED` | 가입 후 연결됨 |
| `REVOKED` | 필요 시 철회 |

이 구조 덕분에:
- 캠퍼가 가입 이전부터 예약 자격을 제어할 수 있음
- 잘못된 사용자 가입을 방지할 수 있음

#### CamperOrganization (실제 소속)

가입이 완료된 캠퍼의 조직 소속 정보입니다.

- User ↔ Organization 간의 **실제 소속 관계**
- 사전 등록이 완료된 이후 생성됨
- `camperId`, `groupNumber`, `slackMemberId` 등이 확정됨

| 테이블 | 의미 |
|---|---|
| CamperPreRegistration | "초대 상태" |
| CamperOrganization | "확정된 소속" |

상태가 다른 개념을 분리한 설계입니다.

---

### 이벤트 & 예약 구조

#### Event (이벤트)

조직 내에서 생성되는 하나의 예약 단위입니다.

- 트랙 제한, 신청 단위(개인/팀), 기간을 가짐
- `slotSchema`(JSON)를 통해 이벤트별로 다른 슬롯 구조를 허용
- 이벤트 구조의 **유연성**을 확보하기 위한 설계

#### EventSlot (이벤트 슬롯)

실제 예약이 이루어지는 단위입니다.

- 시간, 장소 등은 `extraInfo`(JSON)로 관리
- 정원(`maxCapacity`)과 현재 인원(`currentCount`) 관리
- `version` 필드를 통한 **낙관적 락 기반 동시성 제어**

슬롯 단위 예약으로 확장성과 안정성 확보:
- 시간대 선택
- 장소 선택
- 세션 선택

#### Reservation (예약)

User가 특정 EventSlot을 예약한 기록입니다.

- 예약 상태 기반 관리 (`PENDING` / `CONFIRMED` / `CANCELLED`)
- 슬롯 기준으로 예약을 관리

---

### 알림 및 비동기 처리

#### EventNotification (이벤트 알림)

사용자가 특정 이벤트에 대해 알림을 받고 싶은 설정을 저장합니다.

- 몇 분 전에 알림을 받을지 설정
- Slack 예약 메시지 ID 관리 가능
- 동일 이벤트에 대한 중복 알림 방지 (`userId`, `eventId` 복합 유니크)

---

### 관리자 초대 구조

#### AdminInvitation

아직 관리자가 아닌 사용자를 초대하기 위한 테이블입니다.

초대 시점에는 User가 존재하지 않을 수 있기 때문에, **GitHub username 기준**으로 초대를 관리합니다.

**초대 흐름:**
1. 기존 관리자가 GitHub username으로 초대 → `PENDING` 상태
2. 상대가 가입 및 수락 → `ACCEPTED` + User 연결

초대 이력과 실제 권한 부여를 분리하여 관리합니다.
