# Example: Tasks from Webhook Retry Design

These examples show the right granularity and context level for agent
execution.

---

## Task 1

**Subject**: Tracer Bullet: Retry failed webhook deliveries with exponential backoff

**Description**:

### Context

Webhook deliveries silently fail when downstream services are temporarily
unavailable. Currently there's no retry mechanism — a failed POST is just
logged and dropped. We're adding a retry queue with exponential backoff so
transient failures recover automatically.

### Outcome

A function exists that retries a failed webhook delivery with exponential
backoff, respecting a max-attempts limit.

### Why This Task

This is the tracer bullet — the core retry primitive everything else builds on.
Proves the backoff logic works in isolation before we wire it into the delivery
pipeline and persistence layer.

### Acceptance Criteria

- [ ] `retryWebhookDelivery(delivery, options)` exists and is exported
- [ ] Retries with exponential backoff: 1s, 2s, 4s, 8s... up to `maxAttempts`
- [ ] Returns `{ success, attempts, lastError }` after exhausting retries or
      succeeding
- [ ] Respects `AbortSignal` for cancellation

### Interface Contracts

```typescript
interface RetryOptions {
  maxAttempts: number;
  baseDelayMs: number;
  signal?: AbortSignal;
}

interface RetryResult {
  success: boolean;
  attempts: number;
  lastError: Error | null;
}
```

### Starting Points

- New file: `src/webhooks/retry.ts`
- Existing delivery logic in `src/webhooks/deliver.ts`
- Use built-in `setTimeout` with `AbortSignal` — no external deps

### Design Reference

docs/plans/2026-02-10-webhook-retry-design.v2.md § Retry Logic

---

## Task 2

**Subject**: Add delivery attempt tracking schema

**Description**:

### Context

Webhook deliveries silently fail with no retry mechanism. We're adding retries
with exponential backoff. This task adds the schema to track delivery attempts
so we can persist retry state and surface delivery history.

### Outcome

The webhook system has a `delivery_attempts` table and corresponding Zod schemas
for recording each attempt.

### Why This Task

The retry function (Task 1) produces attempt results. This task creates the
schema to persist them. The queue processor and dashboard depend on this schema
existing.

### Acceptance Criteria

- [ ] `DeliveryAttemptSchema` exported from `src/webhooks/schemas.ts`
- [ ] `delivery_attempts` migration creates the table with: `id`, `webhook_id`,
      `attempt_number`, `status_code`, `error`, `attempted_at`
- [ ] Can insert and query attempts via the existing database client

### Interface Contracts

```typescript
const DeliveryAttemptSchema = z.object({
  id: z.string().uuid(),
  webhookId: z.string().uuid(),
  attemptNumber: z.number().int().positive(),
  statusCode: z.number().nullable(),
  error: z.string().nullable(),
  attemptedAt: z.date(),
});
```

### Starting Points

- `src/webhooks/schemas.ts` — existing webhook schemas
- `src/db/migrations/` — follow existing migration naming convention
- Follow existing `WebhookEventSchema` pattern

### Design Reference

docs/plans/2026-02-10-webhook-retry-design.v2.md § Delivery Tracking Schema

---

## Task 3

**Subject**: Wire retry logic into webhook delivery pipeline

**Description**:

### Context

Webhook deliveries silently fail with no retry mechanism. We're adding retries.
The retry function and tracking schema exist; this task wires them into the
delivery pipeline so failed deliveries are automatically retried.

### Outcome

A failed webhook delivery triggers automatic retries with backoff, and each
attempt is recorded in the database.

### Why This Task

Connects the retry function (Task 1) and tracking schema (Task 2) to the
delivery flow. After this, transient failures recover automatically. Dashboard
and alerting changes come next.

### Acceptance Criteria

- [ ] Failed delivery to a temporarily unavailable endpoint retries up to 5 times
- [ ] Each attempt is persisted as a `delivery_attempt` row
- [ ] Successful retry on attempt N stops further retries
- [ ] All 5 attempts failing marks the webhook event as `failed`

### Interface Contracts

Pipeline integration point:

```typescript
// In the delivery handler, after initial failure:
if (!result.ok) {
  const retryResult = await retryWebhookDelivery(delivery, {
    maxAttempts: 5,
    baseDelayMs: 1000,
  });
  await recordAttempts(webhookId, retryResult);
}
```

### Starting Points

- `src/webhooks/deliver.ts` — main delivery handler
- `retryWebhookDelivery` from `src/webhooks/retry.ts` (Task 1)
- `DeliveryAttemptSchema` from `src/webhooks/schemas.ts` (Task 2)

### Design Reference

docs/plans/2026-02-10-webhook-retry-design.v2.md § Pipeline Integration
