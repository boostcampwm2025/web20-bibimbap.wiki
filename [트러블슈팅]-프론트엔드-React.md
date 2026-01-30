# 트러블슈팅: 프론트엔드 / React

> - 이 문서는 BookstCamp 프로젝트의 프론트엔드 및 React 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-23 | [D-day가 "-"로 표시됨](#프론트엔드-마이페이지-d-day가--로-표시됨) |
| 2026-01-23 | [세부정보 표시 안 됨](#프론트엔드-마이페이지-세부정보내용-시간-장소-등가-표시-안-됨) |
| 2026-01-23 | [템플릿 생성 시 필드 ID 누락](#프론트엔드-템플릿-생성-시-slotschemaffields0id-should-not-be-empty-에러) |
| 2026-01-23 | [템플릿 목록 하드코딩](#프론트엔드-이벤트-생성-페이지에서-생성한-템플릿이-안-보임) |
| 2026-01-23 | [useOptimistic 상태 업데이트 에러](#프론트엔드-useoptimistic-상태-업데이트-에러) |
| 2026-01-23 | [SlotList 필드 순서 문제](#프론트엔드-slotlist-필드-순서-문제) |
| 2026-01-23 | [avatarUrl null 처리](#프론트엔드-avatarurl-null-처리) |
| 2026-01-23 | [eventId 유효성 검사](#프론트엔드-eventid-유효성-검사) |
| 2026-01-23 | [RegistrationStatus 타입 오타](#프론트엔드-registrationstatus-타입-오타) |
| 2026-01-29 | [로그인 화면 불필요한 API 호출](#프론트엔드-로그인-화면-불필요한-api-호출) |

<br>

---

### [프론트엔드] 마이페이지 D-day가 "-"로 표시됨

> 2026-01-23

**증상**

캠퍼 마이페이지에서 예약한 이벤트의 D-day가 표시되지 않고 "-"로 나옴

**원인**

1. `getEventDateFromSchema()` 함수가 `slotSchema.fields`에서 `type === 'date'`인 필드를 찾음
2. 하지만 seed 데이터의 `defaultSlotSchema`에서 모든 필드가 `type: 'text'`로 정의됨
3. 날짜 필드(`f2: '행사 날짜'`)도 `type: 'text'`라서 찾지 못함

**데이터 구조**

```typescript
// seed.ts의 defaultSlotSchema
const defaultSlotSchema = {
  fields: [
    { id: 'f1', name: '내용', type: 'text' },
    { id: 'f2', name: '날짜', type: 'text' },  // 'date'가 아님!
    { id: 'f3', name: '시작 시간', type: 'text' },
    // ...
  ],
};

// extraInfo 데이터 (EventSlot)
extraInfo: {
  f1: 'A팀 멘토링',
  f2: '2026-02-15',  // 값은 날짜 형식이지만 타입 정보 없음
  // ...
}
```

**해결**

`CamperMyPage.tsx`의 `getEventDateFromSchema()`에 fallback 로직 추가:

```typescript
function getEventDateFromSchema(reservation: MyReservation): string | undefined {
  const { slotSchema, extraInfo } = reservation;
  if (!slotSchema?.fields || !extraInfo) return undefined;

  // 1. type === 'date'인 필드 찾기 (새로 생성되는 이벤트용)
  const dateField = slotSchema.fields.find((f) => f.type === 'date');
  if (dateField) {
    const value = extraInfo[dateField.id];
    if (typeof value === 'string') return value;
  }

  // 2. fallback: 필드 이름에 '날짜'가 포함된 필드 찾기 (기존 seed 데이터용)
  const dateNameField = slotSchema.fields.find((f) => f.name.includes('날짜'));
  if (dateNameField) {
    const value = extraInfo[dateNameField.id];
    if (typeof value === 'string') return value;
  }

  return undefined;
}
```

**수정 파일**

- `frontend/src/pages/camper-mypage/CamperMyPage.tsx`

<br>

---

### [프론트엔드] 마이페이지 세부정보(내용, 시간, 장소 등)가 표시 안 됨

> 2026-01-23

**증상**

마이페이지 예약 카드에서 내용, 시작 시간, 종료 시간, 장소, 멘토명 등의 세부정보가 빈 칸으로 표시됨

**원인**

1. 기존 `getOrderedExtraInfo()` 함수가 하드코딩된 키(`content`, `eventDate`, `startTime` 등)를 기대
2. 실제 데이터는 `f1`, `f2`, `f3` 같은 field ID를 키로 사용
3. `EXTRA_INFO_LABELS`도 하드코딩된 키-레이블 매핑 사용

**기존 코드**

```typescript
const EXTRA_INFO_LABELS: Record<string, string> = {
  content: '내용',
  eventDate: '날짜',
  startTime: '시작',
  // ...
};

const EXTRA_INFO_ORDER = ['content', 'eventDate', 'startTime', ...];

function getOrderedExtraInfo(extraInfo?: SlotExtraInfo): [string, unknown][] {
  if (!extraInfo) return [];
  return EXTRA_INFO_ORDER.filter((key) => key in extraInfo).map((key) => [key, extraInfo[key]]);
}
```

**해결**

`slotSchema`를 활용하여 동적으로 필드 이름과 값을 매핑:

```typescript
function getOrderedExtraInfo(
  extraInfo?: SlotExtraInfo,
  slotSchema?: { fields: SlotSchemaField[] },
): { label: string; value: unknown }[] {
  if (!extraInfo || !slotSchema?.fields) return [];

  return slotSchema.fields
    .filter((field) => extraInfo[field.id] !== undefined)
    .map((field) => ({
      label: field.name,  // slotSchema의 필드 이름 사용
      value: extraInfo[field.id],  // field.id로 값 조회
    }));
}
```

**호출부 수정**

```typescript
// Before
const extraInfoEntries = getOrderedExtraInfo(extraInfo);
{extraInfoEntries.map(([key, value]) => (
  <span>{EXTRA_INFO_LABELS[key] ?? key}</span>
))}

// After
const extraInfoEntries = getOrderedExtraInfo(extraInfo, reservation.slotSchema);
{extraInfoEntries.map(({ label, value }) => (
  <span>{label}</span>
))}
```

**수정 파일**

- `frontend/src/pages/camper-mypage/CamperMyPage.tsx`

**핵심 개념**

- `Event.slotSchema.fields`: 필드 정의 (id, name, type)
- `EventSlot.extraInfo`: 실제 값 (field.id를 키로 사용)
- 표시할 때: `slotSchema`에서 필드 이름 가져오고, `extraInfo[field.id]`로 값 조회

<br>

---

### [프론트엔드] 템플릿 생성 시 "slotSchema.fields.0.id should not be empty" 에러

> 2026-01-23

**증상**

- 템플릿 관리 페이지에서 새 템플릿 생성 시도
- 400 에러: `slotSchema.fields.0.id should not be empty`

**원인**

1. 백엔드 DTO (`CreateTemplateDto`)에서 `field.id`가 필수 (@IsNotEmpty)
2. 프론트엔드 폼에서 `id` 필드를 생성하지 않음
3. Zod 스키마에도 `id` 없이 `name`, `type`만 정의

**백엔드 DTO**

```typescript
class FieldDto {
  @IsString()
  @IsNotEmpty()
  id: string;  // 필수!

  @IsString()
  @IsNotEmpty()
  name: string;

  @IsIn(['text', 'number', 'date', 'time'])
  type: string;
}
```

**해결**

`TemplateFormModal.tsx`의 `onSubmit`에서 ID 자동 생성:

```typescript
const onSubmit = async (data: TemplateFormValues) => {
  // 각 필드에 고유 ID 생성 (f1, f2, f3, ...)
  const fieldsWithIds = data.slotSchema.fields.map((field, index) => ({
    ...field,
    id: `f${index + 1}`,
  }));

  await onSave({
    title: data.title,
    description: data.description || undefined,
    slotSchema: { fields: fieldsWithIds },
  });
};
```

**수정 파일**

- `frontend/src/pages/manage-template/components/TemplateFormModal.tsx`

<br>

---

### [프론트엔드] 이벤트 생성 페이지에서 생성한 템플릿이 안 보임

> 2026-01-23

**증상**

- 템플릿 관리에서 새 템플릿 생성 성공
- 이벤트 생성 → 템플릿 선택 모달에서 생성한 템플릿이 안 보임
- 기본 템플릿 1개만 표시됨

**원인**

`SlotOptionsSection.tsx`에서 템플릿이 **하드코딩**되어 있었음:

```typescript
const templates: Template[] = useMemo(
  () => [
    {
      id: 'tpl_1',
      title: '시니어 리뷰어 피드백',
      // ... 하드코딩된 데이터
    },
  ],
  [],
);
```

**해결**

API에서 템플릿 목록을 가져오도록 수정:

```typescript
const [templates, setTemplates] = useState<Template[]>([]);

useEffect(() => {
  getTemplates().then((data) => {
    const mapped = data.map((t) => ({
      id: String(t.id),
      title: t.title,
      description: t.description || '',
      tags: t.slotSchema.fields.map((f) => f.name),
      fields: t.slotSchema.fields.map((f) => ({
        id: f.id,
        name: f.name,
        type: f.type as SlotFieldType,
      })),
    }));
    setTemplates(mapped);
  });
}, []);
```

**수정 파일**

- `frontend/src/pages/events/create/components/slot-options/SlotOptionsSection.tsx`

<br>

---

### [프론트엔드] useOptimistic 상태 업데이트 에러

> 2026-01-23

**증상**

템플릿 생성/수정/삭제 시 React 에러 발생:

```
Warning: An optimistic state update occurred outside a transition or action.
```

**원인**

`useOptimistic` Hook의 상태 업데이트를 `startTransition` 없이 호출

React 19의 `useOptimistic`은 상태 업데이트가 transition 또는 action 내에서 발생해야 함:

```typescript
// Before (잘못된 사용)
const [optimisticTemplates, addOptimistic] = useOptimistic(templates);

const handleCreate = async () => {
  addOptimistic(newTemplate);  // transition 없이 호출 → 경고
  await createTemplate(newTemplate);
};
```

**해결**

`startTransition`으로 optimistic 상태 업데이트 감싸기:

```typescript
// After (올바른 사용)
import { startTransition } from 'react';

const handleCreate = async () => {
  startTransition(() => {
    addOptimistic(newTemplate);
  });
  await createTemplate(newTemplate);
};
```

**수정 파일**

- `frontend/src/pages/manage-template/ManageTemplatePage.tsx`

**관련 PR**

- #174 fix: 템플릿 생성 실패 및 useOptimistic 오류 수정

<br>

---

### [프론트엔드] SlotList 필드 순서 문제

> 2026-01-23

**증상**

이벤트 상세 페이지의 슬롯 목록에서 필드 컬럼 순서가 잘못 표시됨:

- 기존 표시: 내용 → 시작 시간 → 종료 시간 → 장소 → 멘토명 → **행사 날짜**
- 기대 표시: 내용 → **행사 날짜** → 시작 시간 → 종료 시간 → 장소 → 멘토명

**원인**

SlotList 컴포넌트의 `FIELD_ORDER` 배열에 날짜 필드 ID로 `date`만 정의되어 있었음. 하지만 배포 DB의 slotSchema에서 실제 날짜 필드 ID는 `eventDate`였음:

```typescript
// SlotList.tsx
const FIELD_ORDER = [
  'content',
  'date',      // ← 배포 DB에는 없음
  'startTime',
  'endTime',
  // ...
];
```

`eventDate`가 FIELD_ORDER에 없어서 정렬 시 맨 뒤로 배치됨.

**해결**

`FIELD_ORDER` 배열에 `eventDate` 추가:

```typescript
const FIELD_ORDER = [
  'content',
  'date',
  'eventDate',  // 추가
  'startTime',
  'endTime',
  'location',
  'place',
  'mentor',
  'mentorName',
];
```

**수정 파일**

- `frontend/src/pages/event-detail/components/SlotList.tsx`

**관련 PR**

- #183 hotfix: SlotList 필드 순서에 eventDate 추가

<br>

---

### [프론트엔드] avatarUrl null 처리

> 2026-01-23

**증상**

예약자 프로필 이미지가 null일 때 렌더링 오류

**수정 파일**

- `Slot.tsx`
- `ReserverListModal.tsx`
- `event.ts`
- `BEapi.ts`

**해결**

`avatarUrl: string | null` 타입으로 변경, `src={avatarUrl ?? undefined}` + `onError` 핸들러 추가

<br>

---

### [프론트엔드] eventId 유효성 검사

> 2026-01-23

**증상**

`Number(id) || 0`이 id가 "0"일 때 잘못 처리됨

**수정 파일**

- `EventDetail.tsx`

**해결**

`id ? Number(id) : NaN` + `Number.isNaN(eventId)` 체크

<br>

---

### [프론트엔드] RegistrationStatus 타입 오타

> 2026-01-23

**증상**

`RegistrationStaus` 오타

**수정 파일**

- `camper.ts`
- `RegistrationLabel.tsx`

**해결**

`RegistrationStatus`로 수정, `REVOKED` 상태 추가

<br>

---

### [프론트엔드] 로그인 화면 불필요한 API 호출

> 2026-01-29

**증상**

로그인 화면 진입 시 불필요한 `/api/auth/me` API 호출 발생

**원인**

`AuthContext`나 `ProtectedRoute`에서 현재 사용자 정보를 확인하기 위해 `/api/auth/me`를 호출하는데, 로그인 화면에서는 이 호출이 불필요함:

- 로그인 전이므로 당연히 인증 정보 없음
- 401 에러 응답만 받게 됨
- 불필요한 네트워크 요청 발생

**해결**

로그인 화면에서는 `/api/auth/me` 호출을 건너뛰도록 조건 추가:

```typescript
// 로그인 페이지에서는 me API 호출하지 않음
const isLoginPage = location.pathname === '/login';

useEffect(() => {
  if (isLoginPage) return;  // 로그인 페이지면 호출 스킵

  fetchCurrentUser();
}, [isLoginPage]);
```

**수정 파일**

- `frontend/src/contexts/AuthContext.tsx`
- `frontend/src/pages/auth/login/LoginPage.tsx`

**관련 PR**

- #202 fix: 로그인 화면에서 api/auth/me 호출하지 않도록 수정

<br>

---

