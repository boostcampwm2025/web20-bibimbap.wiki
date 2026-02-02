# Slack 연동

> 캠퍼에게 예약 알림을 Slack DM으로 전달하는 시스템

## 개요

캠퍼가 이벤트 예약 시작 전에 Slack DM으로 알림을 받을 수 있는 기능입니다.

| 항목 | 내용 |
|------|------|
| **알림 채널** | Slack DM (개인 메시지) |
| **알림 시점** | 사용자가 설정한 시간 (예: 10분 전, 30분 전) |
| **필수 조건** | Slack Member ID 등록 |

<br>

---

## 아키텍처

### 전체 흐름

```
1. 캠퍼가 마이페이지에서 Slack Member ID 등록
2. 이벤트 상세에서 알림 설정 (N분 전)
3. 서버가 Slack scheduleMessage API로 예약
4. 설정 시간에 Slack이 DM 자동 발송
```

### 주요 컴포넌트

| 컴포넌트 | 파일 | 역할 |
|---------|------|------|
| **SlackService** | `slack/slack.service.ts` | Slack API 호출, 클라이언트 관리 |
| **EncryptionService** | `slack/encryption.service.ts` | Bot Token 암호화/복호화 |
| **NotificationsService** | `notifications/notifications.service.ts` | 알림 CRUD, Cron 정리 |

### 조직별 클라이언트

각 조직(Organization)은 별도의 Slack Bot Token을 가집니다:

```typescript
// 조직별 Slack 클라이언트 캐싱
private clients = new Map<string, WebClient>();

private async getClient(organizationId: string): Promise<WebClient | null> {
  // 1. 캐시 확인
  if (this.clients.has(organizationId)) {
    return this.clients.get(organizationId);
  }

  // 2. DB에서 암호화된 토큰 조회 → 복호화 → 클라이언트 생성
  const org = await this.prisma.organization.findUnique({
    where: { id: organizationId },
    select: { slackBotToken: true },
  });

  const decryptedToken = this.encryptionService.decrypt(org.slackBotToken);
  const client = new WebClient(decryptedToken);
  this.clients.set(organizationId, client);
  return client;
}
```

<br>

---

## 토큰 암호화

Slack Bot Token은 민감 정보이므로 AES-256-GCM으로 암호화하여 저장합니다.

### 암호화 스펙

| 항목 | 값 |
|------|-----|
| **알고리즘** | AES-256-GCM |
| **키 길이** | 32 bytes |
| **키 유도** | `crypto.scryptSync(key, 'slack-salt', 32)` |
| **IV** | 16 bytes (랜덤 생성) |
| **인증 태그** | GCM 모드 자동 생성 |

### 저장 형식

```
{iv}:{encrypted}:{authTag}

예: a1b2c3...:x9y8z7...:m4n5o6...
```

### 환경변수

| 변수 | 설명 |
|------|------|
| `SLACK_TOKEN_ENCRYPTION_KEY` | 암호화 키 (프로덕션 필수) |

> ⚠️ 개발 환경에서 키가 없으면 임시 키 사용 (프로덕션 금지)

<br>

---

## 알림 스케줄링

### 알림 설정 흐름

```
1. 사용자가 알림 시간 설정 (예: 10분 전)
2. 이벤트 시작 시간 - 알림 시간 = alertTime 계산
3. Slack Member ID로 DM 채널 ID 조회 (conversations.open)
4. chat.scheduleMessage API로 예약
5. 반환된 scheduled_message_id를 DB에 저장
```

### Slack API 사용

| API | 용도 |
|-----|------|
| `auth.test` | 토큰 유효성 검증, 워크스페이스 ID 확인 |
| `conversations.open` | 사용자 DM 채널 ID 조회 |
| `chat.scheduleMessage` | 메시지 예약 |
| `chat.deleteScheduledMessage` | 예약 취소 |
| `users.info` | 사용자 프로필 조회 |

### 알림 메시지 형식

```
[알림] '이벤트 제목' 예약이 10분 뒤에 시작됩니다! ⏳
```

- 이벤트 제목에 예약 페이지 링크 포함

### 알림 수정/삭제

```typescript
// 기존 예약 삭제 후 새로 생성
if (existing?.scheduledMessageId) {
  await this.slackService.deleteScheduledMessage(
    organizationId,
    dmChannelId,
    existing.scheduledMessageId,
  );
}

// 새 예약 생성
const scheduledMessageId = await this.slackService.scheduleReminder(...);
```

<br>

---

## 알림 정리 Cron

종료된 이벤트의 알림 데이터를 자동으로 정리합니다.

### 실행 주기

| 항목 | 값 |
|------|-----|
| **주기** | 매일 자정 (00:00) |
| **데코레이터** | `@Cron(CronExpression.EVERY_DAY_AT_MIDNIGHT)` |

### 정리 기준

```typescript
// 종료 후 24시간 경과한 이벤트의 알림 삭제
const threshold = new Date();
threshold.setHours(threshold.getHours() - 24);

await this.prisma.eventNotification.deleteMany({
  where: {
    event: {
      endTime: { lt: threshold },
    },
  },
});
```

| 조건 | 동작 |
|------|------|
| `event.endTime < 24시간 전` | 알림 레코드 삭제 |

<br>

---

## 데이터 모델

### Organization

```prisma
model Organization {
  slackBotToken    String?   // 암호화된 Bot Token
  slackWorkspaceId String?   // 워크스페이스 ID (검증용)
}
```

### CamperOrganization

```prisma
model CamperOrganization {
  slackMemberId String?   // Slack 사용자 ID (예: U12345678)
}
```

### EventNotification

```prisma
model EventNotification {
  userId              String
  eventId             Int
  notificationTime    Int       // 알림 시간 (분 단위)
  scheduledMessageId  String?   // Slack 예약 메시지 ID

  @@unique([userId, eventId])
}
```

<br>

---

## 에러 처리

| 상황 | 에러 메시지 |
|------|------------|
| Slack ID 미등록 | "Slack 사용자 ID가 없습니다. 마이페이지에서 등록해 주세요." |
| 유효하지 않은 Slack ID | "유효하지 않은 Slack 사용자 ID입니다." |
| 이미 시작된 이벤트 | "이미 시작된 이벤트입니다." |
| 알림 시간이 과거 | "알림 설정 시간이 현재 시간보다 과거입니다." |
| 예약 실패 | "Slack 메시지 예약에 실패했습니다." |

