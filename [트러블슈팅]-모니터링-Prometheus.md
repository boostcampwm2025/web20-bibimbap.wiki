# 트러블슈팅: 모니터링 / Prometheus

> - 이 문서는 BookstCamp 프로젝트의 모니터링 및 Prometheus 관련 트러블슈팅을 기록합니다.
> - 각 문제는 **증상 → 원인 → 해결** 순서로 정리되어 있습니다.

<br>

## 목차

| 날짜 | 문제 |
|------|------|
| 2026-01-22 | [메트릭 중복 등록 (HMR)](#모니터링-prom-client-메트릭-중복-등록-hmr) |
| 2026-01-22 | [네이밍 컨벤션 위반](#모니터링-prometheus-네이밍-컨벤션-위반) |
| 2026-01-22 | [라벨 카디널리티 폭발](#모니터링-라벨-카디널리티-폭발) |
| 2026-01-22 | [Provider vs 직접 생성 비교](#모니터링-wilsotonestjs-prometheus-vs-직접-생성) |
| 2026-01-22 | [현재 메트릭 구조](#모니터링-현재-메트릭-구조) |
| 2026-01-27 | [Prometheus 스테이징 타겟 추가](#모니터링-prometheus-스테이징-타겟-추가) |
| 2026-01-27 | [k6 부하 테스트 & Prometheus 연동](#모니터링-k6-부하-테스트--prometheus-연동) |

<br>

---

### [모니터링] prom-client 메트릭 중복 등록 (HMR)

> 2026-01-22

**증상**

```
Error: A metric with the name X has already been registered
```

Hot Module Reload 시 메트릭이 이미 등록되어 있어서 에러 발생

**원인**

- `new Counter()` 등으로 직접 메트릭 생성 시, HMR이 모듈을 다시 로드하면 같은 이름으로 재등록 시도
- Prometheus 레지스트리는 동일 이름 메트릭 중복 허용 안 함

**해결**

`register.getSingleMetric()`으로 기존 메트릭 확인 후 재사용:

```typescript
private getOrCreateCounter<T extends string>(config: CounterConfiguration<T>): Counter<T> {
  const existing = register.getSingleMetric(config.name);
  if (existing) return existing as Counter<T>;
  return new Counter(config);
}
```

**대안**

- `@willsoto/nestjs-prometheus`의 `makeCounterProvider` + `@InjectMetric` 패턴 사용
- 단점: 보일러플레이트 증가, 메트릭별 provider 필요

<br>

---

### [모니터링] Prometheus 네이밍 컨벤션 위반

> 2026-01-22

**증상**

Grafana에서 메트릭 타입 경고, 또는 PromQL 쿼리 혼란

**원인**

- Gauge 타입에 `_total` 접미사 사용 (Counter 전용)
- prefix 없이 메트릭 이름 사용 (도메인 구분 어려움)
- camelCase 라벨 이름 (`slotId` 대신 `slot_id`)

**Prometheus 공식 네이밍 규칙**

| 메트릭 타입 | 접미사 | 예시 |
|------------|--------|------|
| Counter | `_total` | `http_requests_total` |
| Histogram | `_seconds`, `_bytes` | `request_duration_seconds` |
| Gauge | 없음 또는 `_ratio` | `queue_depth`, `cpu_usage_ratio` |
| Info | `_info` | `build_info` |

**해결**

```typescript
// Before
readonly slotsFullyBooked = new Gauge({ name: 'slots_fully_booked_total', ... });

// After
readonly slotsFullyBooked = new Gauge({ name: 'bookstcamp_slots_fully_booked', ... });
```

<br>

---

### [모니터링] 라벨 카디널리티 폭발

> 2026-01-22

**증상**

Prometheus 메모리 사용량 급증, 쿼리 느려짐

**원인**

- HTTP path에 동적 파라미터 포함: `/events/123`, `/events/456` 등이 모두 별도 시계열
- `slotId`, `eventId` 등 무제한 증가 가능한 값을 라벨로 사용

**해결**

path 정규화 함수 추가:

```typescript
private normalizePath(path: string): string {
  return path
    .replace(/\/\d+/g, '/:id')           // /events/123 → /events/:id
    .replace(/\/[a-f0-9-]{36}/gi, '/:uuid'); // UUID 정규화
}
```

**주의:** `slotId`, `eventId` 라벨은 현재 유지하되, 데이터가 많아지면 제거 또는 버킷화 검토

<br>

---

### [모니터링] @willsoto/nestjs-prometheus vs 직접 생성

> 2026-01-22

**두 가지 접근법 비교**

| 항목 | Provider 패턴 | 직접 생성 (현재) |
|------|--------------|-----------------|
| 코드량 | 많음 (메트릭별 provider) | 적음 (한 파일) |
| HMR 안정성 | 좋음 | getOrCreate 필요 |
| NestJS 통합 | 완벽 (@InjectMetric) | 수동 DI |
| 테스트 | 복잡 | 간단 (mock 1개) |

**결론:** 직접 생성 + `getOrCreate` 헬퍼 패턴 선택
- 모든 메트릭을 한 서비스에서 관리 → 가독성 좋음
- 테스트 시 MetricsService 하나만 mock
- HMR 문제는 헬퍼로 해결

<br>

---

### [모니터링] 현재 메트릭 구조

> 2026-01-22

**파일**

- `backend/src/metrics/metrics.module.ts`: Global 모듈
- `backend/src/metrics/metrics.service.ts`: 메트릭 정의 + 헬퍼 메서드
- `grafana/dashboards/reservation-system.json`: Grafana 대시보드

**메트릭 prefix:** `bookstcamp_`

**주요 메트릭**

| 이름 | 타입 | 용도 |
|------|------|------|
| `bookstcamp_reservations_total` | Counter | 예약 요청 수 (상태별) |
| `bookstcamp_reservation_latency_seconds` | Histogram | API 응답 시간 |
| `bookstcamp_optimistic_lock_conflicts_total` | Counter | 낙관적 락 충돌 |
| `bookstcamp_redis_stock_decrement_*_total` | Counter | Redis 재고 연산 |
| `bookstcamp_queue_waiting_users` | Gauge | 대기열 인원 |

<br>

---

### [모니터링] Prometheus 스테이징 타겟 추가

> 2026-01-27

**배경**

스테이징 환경 모니터링을 위해 Prometheus 타겟 추가

**설정**

`prometheus.monitoring.yml`에 스테이징 서버 타겟 추가:

```yaml
# Staging 서버 타겟
- job_name: 'staging-node'
  static_configs:
    - targets: ['10.0.0.15:9100']
      labels:
        instance: 'staging-server'
        environment: 'staging'

- job_name: 'staging-backend'
  static_configs:
    - targets: ['10.0.0.15:3001']
      labels:
        instance: 'staging-server'
        environment: 'staging'
```

<br>

---

### [모니터링] k6 부하 테스트 & Prometheus 연동

> 2026-01-27

**목적**

k6로 부하 테스트 후 개선 전후 수치 비교

**결과 저장 방법**

| 방법 | 설명 | 난이도 |
|------|------|--------|
| JSON/CSV | `k6 run --out json=results.json` | 쉬움 |
| Prometheus | Remote Write로 메트릭 전송 | 중간 |
| InfluxDB + Grafana | 시계열 DB 활용 | 중간 |
| k6 Cloud | 웹 UI에서 자동 분석 | 쉬움 |

**Prometheus 연동 (선택)**

프로젝트에 이미 Prometheus + Grafana가 있으므로 연동 가능.

**Prometheus 설정 변경 필요:**

```yaml
# docker-compose.monitoring.yml
prometheus:
  command:
    - "--config.file=/etc/prometheus/prometheus.yml"
    - "--storage.tsdb.path=/prometheus"
    - "--web.enable-remote-write-receiver"  # 추가 필요
```

> ⚠️ 참고: 이전 방식인 `--enable-feature=remote-write-receiver`는 deprecated되었고 Prometheus 3.0에서 제거 예정.

**k6 실행:**

```bash
K6_PROMETHEUS_RW_SERVER_URL=http://49.50.139.155:9090/api/v1/write \
K6_PROMETHEUS_RW_TREND_STATS=p(95),p(99),min,max,avg \
k6 run -o experimental-prometheus-rw script.js
```

**주요 환경 변수**

| 환경 변수 | 설명 | 기본값 |
|-----------|------|--------|
| `K6_PROMETHEUS_RW_SERVER_URL` | Prometheus remote write 엔드포인트 | `http://localhost:9090/api/v1/write` |
| `K6_PROMETHEUS_RW_TREND_STATS` | Trend 메트릭 통계 | `p(99)` |
| `K6_PROMETHEUS_RW_PUSH_INTERVAL` | 메트릭 전송 주기 | `1s` |
| `K6_PROMETHEUS_RW_STALE_MARKERS` | 테스트 종료 시 stale 마킹 | `false` |

**Grafana 대시보드:**
- [k6 Prometheus Dashboard](https://grafana.com/grafana/dashboards/19665-k6-prometheus/) import

**Remote Write 주의사항**

> "This is not considered an efficient way of ingesting samples. Use it with caution for specific low-volume use cases."
> — Prometheus 공식 문서

**의미:** Remote Write는 대규모 프로덕션 메트릭 수집보다는 테스트/개발 용도에 적합.

**우리 상황:** k6 테스트는 프로덕션이 아닌 스테이징 환경에서 하므로 문제 없음.

<br>

---

[← 트러블슈팅 목차로 돌아가기](./트러블슈팅)
