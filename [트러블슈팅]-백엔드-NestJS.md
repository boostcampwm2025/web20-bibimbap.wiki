# 트러블슈팅: 백엔드 / NestJS

> - 이 문서는 BookstCamp 프로젝트의 백엔드 및 NestJS 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-22 | [슬롯 필드 타입 확장 (date)](#백엔드-슬롯-필드-타입-확장---date-타입-추가) |
| 2026-01-23 | [GitHub OAuth 조직 연결 실패](#백엔드-github-oauth-조직-연결-실패-username-대소문자-문제) |
| 2026-01-23 | [예약 API 응답에 slotSchema 없음](#백엔드-예약-api-응답에-slotschema가-없음) |
| 2026-01-23 | [테스트 mock 보완](#백엔드-테스트-mock-보완) |
| 2026-01-30 | [운영진 초대 API 응답에 inviter 누락](#백엔드-운영진-초대-api-응답에-inviter-누락) |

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

`pnpm test` 실행 시 mock 데이터 누락으로 테스트 실패

**수정 파일**

- `prisma.mock.ts` - `camperOrganization`, `camperPreRegistration` mock 추가
- `reservations.service.spec.ts` - `event.track`, `event.organizationId`, `event.startTime/endTime` 추가
- `event-slots.service.spec.ts` - `reservations: []` 추가
- `events.service.spec.ts` - `reservations` 포함 assertion 수정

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

[← 트러블슈팅 목차로 돌아가기](./트러블슈팅)
