# AGENTS.md — VoxRelay (Twilio Voice AI Hackathon)

> **Read this file FIRST before making any changes.**  
> Built by **Mustafa (`@cloudafay`)** and **Mert (`@bozkurtmert`)** working in parallel with AI coding agents.

## 1. Mission & Hard Hackathon Rules
- **Event:** [Twilio Voice AI Hackathon](https://twilio.devpost.com/)
- **Hard Deadline:** **January 25, 2027 · 5:00 PM PST** (Judging runs **Feb 4 – Feb 16, 2027** — live number & server MUST stay active through Feb 16!)
- **Track:** **Track 1 — The Voice AI Agent** (\$7,500 1st / \$3,000 2nd + 6 × \$1,500 Honorable Mentions)
- **What Makes VoxRelay Win:**
  - Pure **Go** ultra-low-latency WebSocket engine built directly on **Twilio ConversationRelay** (`<50ms` barge-in cancellation via `context.WithCancel`, serialized WS write loop, real-time streaming tokens).
  - **Real Utility:** Voice-native Engineering Incident Commander — callers dial in (or trigger an outbound incident call from the live War-Room UI), ask about live service alerts & GitHub commits, interrupt mid-sentence naturally, and trigger safe rollbacks ONLY behind a verbal/DTMF PIN confirmation gate.
  - **Judge Testing Access:** Live Twilio phone number + one-click outbound-call trigger + live War-Room telemetry dashboard showing transcripts, TTFT/barge-in latency gauges, and tool traces.

## 2. Bundled Skills (Read Before Editing)
All required skills are **already vendored in `.agents/skills/`** (see `SKILLS.md`):
1. `.agents/skills/twilio-conversation-relay/SKILL.md` — Wire protocol, TwiML, Go barge-in pattern, security
2. `.agents/skills/golang-patterns/SKILL.md` & `.agents/skills/golang-testing/SKILL.md` — Idiomatic concurrent Go & race-free tests
3. `.agents/skills/api-design/SKILL.md` & `.agents/skills/security-and-hardening/SKILL.md` — Webhook signatures & PIN guard
4. `.agents/skills/frontend-design/SKILL.md` — Live War-Room dashboard UI

### Non-Negotiable Technical Invariants
- **NEVER commit `.env` or secrets** (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `LLM_API_KEY`).
- **Concurrency safety:** Every WebSocket connection MUST serialize writes through a single writer goroutine/channel (`go test -race ./...` MUST pass with 0 data races).
- **Verbal/DTMF PIN Gate:** Mutating tools (`rollback_deployment`, `restart_service`) MUST fail closed in Go code unless verified with the session's active 4-digit PIN.

## 3. Team Ownership Split (Zero Merge Conflicts)

| Owner | Owned Directories | Branch Pattern |
| :--- | :--- | :--- |
| **Mustafa (`@cloudafay`)** | `cmd/voxrelay/`, `internal/relay/`, `internal/llm/`, `go.mod` | `feat/mustafa-*` |
| **Mert (`@bozkurtmert`)** | `internal/tools/`, `internal/telemetry/`, `web/` | `feat/mert-*` |
| **Shared (coordinate via PR)** | `docs/CONTRACTS.md`, `TASKS.md`, `README.md` | PR review required |

## 4. Onboarding Prompt for Any AI Agent
> "Read `AGENTS.md`, `SKILLS.md`, `docs/CONTRACTS.md`, and `TASKS.md`. I am **Mert (`@bozkurtmert`)** [or **Mustafa (`@cloudafay`)**]. Read `.agents/skills/*/SKILL.md` first (especially `twilio-conversation-relay`), then pick my next unchecked task in `TASKS.md` on a new `feat/<name>-...` branch."
