# Shared Interface Contracts — VoxRelay

> Mustafa (`internal/relay`, `internal/llm`) and Mert (`internal/tools`, `internal/telemetry`, `web`) integrate through these exact Go interfaces and SSE event schemas.

## 1. Tool Registry Contract (`internal/tools`)
```go
package tools

import "context"

type ToolResult struct {
    ToolName   string         `json:"tool_name"`
    OK         bool           `json:"ok"`
    Summary    string         `json:"summary"` // concise spoken-friendly sentence (<25 words)
    Data       map[string]any `json:"data,omitempty"`
    RequiresPIN bool          `json:"requires_pin,omitempty"`
}

type Registry interface {
    ListSpecs() []ToolSpec
    Execute(ctx context.Context, callSid, name string, args map[string]any) ToolResult
    VerifyPIN(callSid, pin string) bool
}
```

### Mandatory Built-In Tools
1. `check_service_health(service_name)` — Read-only HTTP/synthetic status & p99 latency check.
2. `inspect_recent_commits(repo)` — Read-only GitHub public API lookup of latest commits & author/timestamp.
3. `get_incident_timeline(incident_id)` — Read-only incident timeline & open alerts.
4. `rollback_deployment(service_name, target_sha, pin)` — **PIN-gated** mutating action; returns `OK: false, RequiresPIN: true` unless `pin` matches the active call's 4-digit PIN (entered via voice or DTMF!).

## 2. Live War-Room SSE Contract (`internal/telemetry` <-> `web/`)
Endpoint: `GET /api/v1/events` (`text/event-stream`)

Event types emitted as JSON:
- `call_started`: `{ "call_sid", "from", "timestamp" }`
- `transcript`: `{ "call_sid", "speaker": "caller" | "agent", "text", "ttft_ms", "timestamp" }`
- `barge_in`: `{ "call_sid", "cancel_latency_ms", "truncated_at", "timestamp" }`
- `tool_executed`: `{ "call_sid", "tool_name", "ok", "summary", "pin_verified", "duration_ms", "timestamp" }`
- `call_ended`: `{ "call_sid", "duration_sec", "timestamp" }`

## 3. Judge Outbound-Call Trigger (`POST /api/v1/calls/demo`)
Allows judges (or live demo viewers) to test VoxRelay without dialing internationally:
- Request: `{ "to_phone": "+1...", "scenario": "checkout-latency-spike" }` (rate-limited!)
- Response: `{ "ok": true, "call_sid": "CA...", "status": "queued" }`
