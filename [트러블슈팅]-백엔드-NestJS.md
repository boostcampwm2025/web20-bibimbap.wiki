# 트러블슈팅: 백엔드 / NestJS

> - 이 문서는 BookstCamp 프로젝트의 백엔드 및 NestJS 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-15 | [Redis-Docker 연동 문제](#백엔드-redis-docker-연동-문제) |
| 2026-01-20 | [QueueCleanupProcessor 순환 참조 에러](#백엔드-queuecleanupprocessor-순환-참조-에러) |
| 2026-01-22 | [슬롯 필드 타입 확장 (date)](#백엔드-슬롯-필드-타입-확장---date-타입-추가) |
| 2026-01-23 | [GitHub OAuth 조직 연결 실패](#백엔드-github-oauth-조직-연결-실패-username-대소문자-문제) |
| 2026-01-23 | [예약 API 응답에 slotSchema 없음](#백엔드-예약-api-응답에-slotschema가-없음) |
| 2026-01-23 | [테스트 mock 보완](#백엔드-테스트-mock-보완) |
| 2026-01-23 | [대기열 유령 유저 문제](#백엔드-대기열-유령-유저-문제) |
| 2026-01-23 | [토큰 발급 race condition](#백엔드-토큰-발급-race-condition) |
| 2026-01-23 | [sessionId 생성 버그](#백엔드-sessionid-생성-버그) |
| 2026-01-27 | [예약 상태 실시간 반영 버그](#백엔드-예약-상태-실시간-반영-버그) |
| 2026-01-29 | [예약 중복 체크 버그](#백엔드-예약-중복-체크-버그) |
| 2026-01-30 | [운영진 초대 API 응답에 inviter 누락](#백엔드-운영진-초대-api-응답에-inviter-누락) |

<br>

---

### [백엔드] Redis-Docker 연동 문제

> 2026-01-15

**증상**

Docker 컨테이너에서 Redis와의 연결이 지속적으로 실패

**원인**

`docker-compose.dev.yml`에 Redis 환경변수가 누락되어 있었음

**해결**

`docker-compose.dev.yml`에 Redis 환경변수 명시:

```yaml
backend:
  environment:
    - REDIS_HOST=redis
    - REDIS_PORT=6379
```

**수정 파일**

- `docker-compose.dev.yml`

**관련 PR**

- #143 feat: 예약 API 동시성 제어 적용

<br>

---

### [백엔드] QueueCleanupProcessor 순환 참조 에러

> 2026-01-20

**증상**

NestJS 앱 기동 시 에러 발생:

```
UndefinedDependencyException: Nest can't resolve dependencies of QueueCleanupProcessor
```

**원인**

`QueueCleanupProcessor`가 `QueueService`를 주입받고, 동시에 `QueueService`가 프로세서 파일에 정의된 상수를 참조하면서 순환 참조 발생

```
QueueService ──imports──> queue.constants (프로세서 파일에 정의)
     ↑                              │
     └── QueueCleanupProcessor ←────┘
              (DI 주입)
```

**해결**

두 클래스가 공통으로 사용하는 상수와 인터페이스를 별도 파일로 분리:

```typescript
// queue.constants.ts (새 파일)
export const RESERVATION_QUEUE = 'reservation-queue';
export const PROCESS_RESERVATION_JOB = 'process-reservation';
export const HEARTBEAT_TTL = 60;
// ... 기타 상수
```

**수정 파일**

- `backend/src/queue/queue.constants.ts` (신규)
- `backend/src/queue/queue.service.ts`
- `backend/src/queue/queue-cleanup.processor.ts`

**관련 PR**

- #163 fix: QueueCleanupProcessor의 순환 참조 에러 해결

<br>

---

### [백엔드] 슬롯 필드 타입 확장 - date 타입 추가

> 2026-01-22

**배경**

- 기존에는 슬롯 필드에 `text`, `number`, `time` 타입만 지원
- 날짜 입력 시 `text` 타입으로 직접 타이핑해야 했음 (예: "2026-02-15")
- `date` 타입 추가로 HTML5 날짜 피커 사용 가능

**수정 파일**

| 영역 | 파일 | 변경 내용 |
|------|------|----------|
| 백엔드 | `backend/src/templates/dto/create-template.dto.ts` | `@IsIn`에 `'date'` 추가 |
| 백엔드 | `backend/src/events/dto/create-event.dto.ts` | `SlotFieldType`에 `'date'` 추가 |
| 프론트엔드 | `frontend/src/types/template.ts` | `FieldType`에 `'date'` 추가 |
| 프론트엔드 | `frontend/src/types/BEapi.ts` | type 정의 업데이트 |
| 프론트엔드 | `frontend/src/pages/manage-template/components/TemplateFormModal.tsx` | Zod 스키마 + `fieldTypeOptions` 추가 |
| 프론트엔드 | `frontend/src/pages/events/create/schema.ts` | Zod enum 업데이트 |
| 프론트엔드 | `frontend/src/pages/events/create/components/slot-options/TemplateSelectModal.tsx` | `SlotFieldType` 업데이트 |
| 프론트엔드 | `frontend/src/pages/events/create/components/slot-options/SlotTable.tsx` | `getPlaceholder()` 업데이트 |

**결과**

- 템플릿 생성 시 필드 타입으로 "날짜 (YYYY-MM-DD)" 선택 가능
- 이벤트 슬롯 입력 시 `<input type="date">` → 브라우저 네이티브 달력 피커 제공
- `time` 타입은 기존과 동일하게 `<input type="time">` → 시간 피커 제공

<br>

---

### [백엔드] GitHub OAuth 조직 연결 실패 (username 대소문자 문제)

> 2026-01-23

**증상**

1. GitHub OAuth로 신규 사용자 로그인 성공
2. `/select-org` 페이지에서 소속(조직) 드롭다운이 비어있음
3. User, AuthAccount는 생성되었지만 CamperOrganization이 없음
4. CamperPreRegistration이 여전히 `INVITED` 상태 (CLAIMED로 변경 안 됨)
5. 헤더에 "안녕하세요, 님"으로 표시되고 사용자 이름이 없음

**원인**

`auth.service.ts`의 `findOrCreateGithubUser()`에서 username 비교가 **대소문자를 구분**함:

```typescript
const preRegistrations = await this.prisma.camperPreRegistration.findMany({
  where: {
    username: data.githubLogin,  // 대소문자 정확히 일치해야 함
    status: PreRegStatus.INVITED,
  },
});
```

- seed 데이터: `username: 'exampleuser'` (소문자)
- GitHub API 반환값: `username: 'ExampleUser'` (대소문자 혼합)
- PostgreSQL은 기본적으로 대소문자 구분 → 매칭 실패
- CamperPreRegistration을 찾지 못해 `preRegistrations[0]?.name`이 undefined → User.name이 null로 저장됨

**해결**

Prisma의 `mode: 'insensitive'` 옵션으로 대소문자 무시 비교:

```typescript
const preRegistrations = await this.prisma.camperPreRegistration.findMany({
  where: {
    username: { equals: data.githubLogin, mode: 'insensitive' },
    status: PreRegStatus.INVITED,
  },
});
```

**수정 파일**

- `backend/src/auth/auth.service.ts`

**기존 사용자 수동 수정 (DB)**

```sql
-- 1. CamperPreRegistration 상태 업데이트
UPDATE "CamperPreRegistration"
SET status = 'CLAIMED', "claimedUserId" = '<USER_ID>', "updatedAt" = NOW()
WHERE LOWER(username) = '<github_username>';

-- 2. CamperOrganization 생성
INSERT INTO "CamperOrganization" (id, "userId", "organizationId", "camperId", "createdAt", "updatedAt")
SELECT gen_random_uuid(), '<USER_ID>', "organizationId", "camperId", NOW(), NOW()
FROM "CamperPreRegistration" WHERE LOWER(username) = '<github_username>';

-- 3. User 이름 복사
UPDATE "User" u
SET name = cpr.name
FROM "CamperPreRegistration" cpr
WHERE cpr."claimedUserId" = u.id AND (u.name IS NULL OR u.name = '');
```

<br>

---

### [백엔드] 예약 API 응답에 slotSchema가 없음

> 2026-01-23

**증상**

프론트엔드에서 slotSchema가 undefined라서 동작 안 함

**원인**

`ReservationResponseDto`에 `slotSchema` 필드가 없었음

**해결**

백엔드 DTO에 `slotSchema` 필드 추가:

```typescript
// backend/src/reservations/dto/reservation-response.dto.ts
@ApiProperty({
  description: '슬롯 스키마 (필드 정의)',
  example: { fields: [{ id: 'f1', name: '날짜', type: 'date' }] },
  required: false,
})
slotSchema?: { fields: Array<{ id: string; name: string; type: string }> };

// constructor에서 설정
if ('slot' in reservation && reservation.slot) {
  // ...기존 코드...
  this.slotSchema = reservation.slot.event.slotSchema as {
    fields: Array<{ id: string; name: string; type: string }>;
  };
}
```

프론트엔드 타입도 업데이트:

```typescript
// frontend/src/types/BEapi.ts
export interface ReservationApiResponse {
  // ...기존 필드...
  slotSchema?: {
    fields: Array<{ id: string; name: string; type: string }>;
  };
}
```

**수정 파일**

- `backend/src/reservations/dto/reservation-response.dto.ts`
- `frontend/src/types/BEapi.ts`

<br>

---

### [백엔드] 테스트 mock 보완

> 2026-01-23

**증상**

`pnpm test` 실행 시 여러 테스트 파일에서 실패:

```
TypeError: Cannot read properties of undefined (reading 'track')
TypeError: Cannot read properties of undefined (reading 'findMany')
```

**원인**

1. Prisma 스키마에 새 모델/필드가 추가되었지만, mock 객체에 반영되지 않음
2. 서비스 로직에서 `event.track`, `event.organizationId` 등 새 필드를 참조하는데, 테스트 mock 데이터에 해당 필드 누락
3. `prisma.mock.ts`의 `createPrismaMock()`에 `camperOrganization`, `camperPreRegistration` 모델 mock 누락

```typescript
// 테스트 코드
const result = await service.findOne(1);
expect(result.track).toBe('WEB');  // mock에 track이 없어서 undefined

// mock 데이터 (문제)
const mockEvent = {
  id: 1,
  title: '테스트 이벤트',
  // track, organizationId 등 누락
};
```

**해결**

1. `prisma.mock.ts`에 누락된 모델 mock 추가:

```typescript
// backend/src/test/mocks/prisma.mock.ts
export function createPrismaMock() {
  return {
    // 기존 모델들...
    camperOrganization: {
      findMany: jest.fn(),
      findFirst: jest.fn(),
      create: jest.fn(),
    },
    camperPreRegistration: {
      findMany: jest.fn(),
      findFirst: jest.fn(),
      update: jest.fn(),
    },
  };
}
```

2. 각 테스트 파일의 mock 데이터에 누락된 필드 추가:

```typescript
// reservations.service.spec.ts
const mockEvent = {
  id: 1,
  title: '테스트 이벤트',
  track: 'WEB',                    // 추가
  organizationId: 'org-uuid',      // 추가
  startTime: new Date(),           // 추가
  endTime: new Date(),             // 추가
};

// event-slots.service.spec.ts
const mockSlot = {
  id: 1,
  eventId: 1,
  reservations: [],                // 추가 (관계 필드)
};
```

**핵심 포인트**

- Prisma 스키마 변경 시 관련 mock도 함께 업데이트 필요
- `createPrismaMock()` 헬퍼는 모든 Prisma 모델의 기본 메서드를 mock해야 함
- 관계 필드(`reservations: []` 등)도 mock 데이터에 포함해야 include 쿼리 테스트 가능

**수정 파일**

- `backend/src/test/mocks/prisma.mock.ts`
- `backend/src/reservations/reservations.service.spec.ts`
- `backend/src/event-slots/event-slots.service.spec.ts`
- `backend/src/events/events.service.spec.ts`

<br>

---

### [백엔드] 대기열 유령 유저 문제

> 2026-01-23

**증상**

시간이 지나도 대기열에서 사용자가 삭제되지 않음 (유령 유저)

**원인**

1. `QueueService`의 `startCleanupJob / stopCleanupJob`이 실제로 호출되지 않아 cleanup 로직 미동작
2. `statusKey (Hash + TTL)`는 TTL 만료로 삭제되지만, `queueKey (ZSET)`에서는 해당 유저가 자동 제거되지 않음
3. 기존 방식은 cleanup 시 대기열 전체를 스캔하며 사용자별 status 존재 여부를 확인해야 해서 비효율적

**해결**

`statusKey` 기준 cleanup 방식을 제거하고, **heartbeat를 ZSET으로 관리**하는 구조로 변경:

```
┌─────────────────────────────────────────────────────────┐
│  변경 전: "살아있는 유저 확인" 방식                      │
│  - 대기열 전체 스캔 → 각 유저 status 확인 → 삭제        │
│  - O(n) 복잡도, 비효율적                                │
│                                                         │
│  변경 후: "만료된 유저만 선별 제거" 방식                 │
│  - heartbeat ZSET에서 timestamp 기준으로 만료자 조회    │
│  - ZRANGEBYSCORE로 O(log n + m) 복잡도                  │
└─────────────────────────────────────────────────────────┘
```

**수정 파일**

- `backend/src/queue/queue.service.ts`
- `backend/src/queue/queue-cleanup.processor.ts`

**관련 PR**

- #181 feat: 대기열 안정화 및 정책 개선

<br>

---

### [백엔드] 토큰 발급 race condition

> 2026-01-23

**증상**

버튼 연속 클릭 등으로 동시 요청 시 나중 요청이 기존 토큰을 덮어씀

**원인**

`issueToken`에서 `SETEX` 명령어 사용. SETEX는 키가 이미 존재해도 덮어씀:

```typescript
// Before
await this.redis.setex(tokenKey, TOKEN_TTL, token);
```

**해결**

`SET NX EX` 방식으로 변경하여 **최초 1회만 토큰 발급**, 이후 중복 발급 요청 차단:

```typescript
// After
const result = await this.redis.set(tokenKey, token, 'EX', TOKEN_TTL, 'NX');
if (!result) {
  // 이미 토큰이 존재하면 기존 토큰 반환
  return this.redis.get(tokenKey);
}
```

| 명령어 | 동작 |
|--------|------|
| `SETEX key ttl value` | 항상 덮어씀 |
| `SET key value EX ttl NX` | 키가 없을 때만 설정 |

**수정 파일**

- `backend/src/queue/queue.service.ts`

**관련 PR**

- #181 feat: 대기열 안정화 및 정책 개선

<br>

---

### [백엔드] sessionId 생성 버그

> 2026-01-23

**증상**

대기열 진입 시 sessionId가 정상적으로 전달되지 않음

**원인**

`randomUUID`를 함수 참조로 넘기고 있어 실제 UUID 값이 생성되지 않음:

```typescript
// Before (잘못된 코드)
const sessionId = randomUUID;  // 함수 참조
const result = await this.queueService.enterQueue(
  eventId,
  userId,
  sessionId(),  // 여기서 호출해도 이미 늦음
);
```

**해결**

함수를 바로 호출하여 UUID 값 생성:

```typescript
// After (수정된 코드)
const sessionId = randomUUID();  // 함수 호출로 값 생성
const result = await this.queueService.enterQueue(
  eventId,
  userId,
  sessionId,
);
```

**수정 파일**

- `backend/src/queue/queue.controller.ts`

**관련 PR**

- #181 feat: 대기열 안정화 및 정책 개선

<br>

---

### [백엔드] 예약 상태 실시간 반영 버그

> 2026-01-27

**증상**

예약 신청 후 버튼이 바로 "예약 취소"로 변경되지 않고, 새로고침해야 반영됨

**원인**

기존 흐름:
1. `apply()`: Redis 재고 차감 → Queue에 Job 추가
2. `process()`: DB에 예약 레코드 생성 (CONFIRMED)

문제점: Queue 처리가 완료되기 전까지 DB에 예약 레코드가 없어서 프론트엔드에서 예약 상태를 확인할 수 없음

**해결**

`apply()`에서 PENDING 레코드를 먼저 DB에 생성하고, `process()`에서 CONFIRMED로 업데이트:

```typescript
// reservations.service.ts - apply 메서드
// PENDING 레코드 먼저 생성
const reservation = await this.prisma.reservation.create({
  data: {
    userId,
    slotId: dto.slotId,
    status: 'PENDING',
    groupNumber: eligibility.groupNumber,
  },
});

// Queue에 Job 추가 (reservationId 포함)
await this.reservationQueue.add(PROCESS_RESERVATION_JOB, {
  reservationId: reservation.id,  // 추가
  userId,
  slotId: dto.slotId,
  // ...
});
```

```typescript
// reservations.processor.ts - process 메서드
// Before: create
await tx.reservation.create({
  data: { userId, slotId, status: 'CONFIRMED' },
});

// After: update
await tx.reservation.update({
  where: { id: reservationId },
  data: { status: 'CONFIRMED' },
});
```

**실패 시 보상 로직**

```typescript
// process 실패 시 PENDING → CANCELLED
await this.prisma.reservation.update({
  where: { id: reservationId },
  data: { status: 'CANCELLED' },
});
```

**수정 파일**

- `backend/src/reservations/dto/reservation-job.dto.ts`
- `backend/src/reservations/reservations.service.ts`
- `backend/src/reservations/reservations.processor.ts`
- `backend/src/reservations/reservations.processor.spec.ts`

**관련 커밋**

- `2a7ffbe` fix: 예약 상태 실시간 반영

**관련 PR**

- #193 fix: 예약 상태 실시간 반영

<br>

---

### [백엔드] 예약 중복 체크 버그

> 2026-01-29

**증상**

예약 처리 시 자기 자신의 예약을 중복으로 판정하여 예약 실패

**원인**

`reservations.processor.ts`에서 중복 예약 확인 시 현재 처리 중인 예약 ID를 제외하지 않음:

```typescript
// Before
const existing = await tx.reservation.findFirst({
  where: {
    userId,
    slotId,
    status: { in: ['PENDING', 'CONFIRMED'] },
    // 현재 예약이 PENDING 상태로 이미 존재 → 자기 자신을 중복으로 판정
  },
});
```

**해결**

현재 처리 중인 예약 ID를 제외 조건에 추가:

```typescript
// After
const existing = await tx.reservation.findFirst({
  where: {
    userId,
    slotId,
    status: { in: ['PENDING', 'CONFIRMED'] },
    id: { not: reservationId },  // 자기 자신 제외
  },
});
```

팀 단위 예약에도 동일하게 적용:

```typescript
const existingTeam = await tx.reservation.findFirst({
  where: {
    slotId,
    groupNumber,
    status: { in: ['PENDING', 'CONFIRMED'] },
    id: { not: reservationId },  // 자기 자신 제외
  },
});
```

**수정 파일**

- `backend/src/reservations/reservations.processor.ts`

**관련 커밋**

- `452e48a` fix: 예약 처리 시 자기 자신을 중복으로 판정하는 버그 수정

**관련 PR**

- #203 fix: 예약 처리 시 자기 자신을 중복으로 판정하는 버그 수정

<br>

---

### [백엔드] 운영진 초대 API 응답에 inviter 누락

> 2026-01-30

**증상**

운영진 관리 페이지에서 새 운영진 초대 후 프론트엔드 에러 발생:

```
Cannot read properties of undefined (reading 'name')
```

초대는 DB에 정상 저장되었으나 화면에 초대 목록이 표시되지 않음.

**원인**

`POST /api/admin/invitations` API 응답에 `inviter` 객체가 포함되지 않음.

```json
// 응답 (수정 전)
{
  "id": "uuid",
  "githubUsername": "username",
  "invitedById": "inviter-uuid",
  "status": "PENDING"
  // inviter 없음
}
```

프론트엔드에서 `invitation.inviter.name`에 접근 시 에러 발생.

**해결**

`backend/src/admin/admin.service.ts`의 `createInvitation` 메서드에 `include` 옵션 추가:

```typescript
// Before
return this.prisma.adminInvitation.create({
  data: {
    githubUsername: githubUsername.toLowerCase(),
    invitedById: inviterId,
  },
});

// After
return this.prisma.adminInvitation.create({
  data: {
    githubUsername: githubUsername.toLowerCase(),
    invitedById: inviterId,
  },
  include: {
    inviter: {
      select: {
        id: true,
        username: true,
        name: true,
      },
    },
  },
});
```

**수정 후 API 응답**

```json
{
  "id": "uuid",
  "githubUsername": "username",
  "invitedById": "inviter-uuid",
  "status": "PENDING",
  "inviter": {
    "id": "inviter-uuid",
    "username": "admin",
    "name": "관리자"
  }
}
```

**수정 파일**

- `backend/src/admin/admin.service.ts`

**관련 커밋**

- `2cef976` fix: 배포 환경변수 누락 및 운영진 초대 응답 수정

<br>

---

