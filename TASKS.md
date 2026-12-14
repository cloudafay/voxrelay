# TASKS.md — VoxRelay Sprint Plan (Deadline: Jan 25, 2027)

> **Primary build sprint:** Jan 13 – Jan 25, 2027 (right after BlindMesh #1 and DraftForge #2 submit!).

## Phase 1: Go Core & Contracts
- [x] `[SHARED]` Initialize repo with MIT license, `.agents/skills/` (including `twilio-conversation-relay`), `AGENTS.md`, `CLAUDE.md`, `docs/CONTRACTS.md`.
- [ ] `[MUSTAFA]` Initialize `go.mod`, `cmd/voxrelay/main.go`, `internal/relay/` (TwiML `/voice` + `X-Twilio-Signature` check + ConversationRelay `/ws` server + `<50ms` `context.WithCancel` barge-in engine + serialized writer goroutine).
- [ ] `[MUSTAFA]` Implement `internal/llm/` streaming OpenAI-compatible client (supports Gemini / Groq / OpenRouter free & fast tiers) with function-calling loop and table-driven mock tests (`go test -race ./...`).

## Phase 2: Diagnostic Tools & Live War-Room UI
- [ ] `[MERT]` Implement `internal/tools/` matching `docs/CONTRACTS.md`:
  - `check_service_health`, `inspect_recent_commits` (live GitHub API), `get_incident_timeline`, and PIN-gated `rollback_deployment` (supports both spoken PIN and Twilio `dtmf` keypad entry!).
  - Full unit test suite proving PIN-gated mutations fail closed on wrong/missing PIN.
- [ ] `[MERT]` Implement `internal/telemetry/` SSE event broker + `web/` Live Visual War-Room dashboard:
  - Live transcript stream with real-time TTFT & barge-in cancellation latency meters
  - Tool call execution cards + PIN lock/unlock badge + active incident status
  - Rate-limited Judge Demo Test panel (inbound number display + outbound call trigger)

## Phase 3: Live Phone Testing, Deploy & Submission (Jan 21–25)
- [ ] `[SHARED]` Deploy single Go binary with WSS TLS (Render / Fly.io free tier), connect Twilio phone number webhook, and test real phone calls with aggressive mid-sentence barge-ins!
- [ ] `[SHARED]` Verify Twilio credit / trial covers judging period (**Feb 4 – Feb 16, 2027**).
- [ ] `[SHARED]` Record <3 min YouTube demo showing a live phone call + War-Room dashboard simultaneously, and submit on Devpost before **Jan 25, 2027 5:00 PM PST**.
