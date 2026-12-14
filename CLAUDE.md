# CLAUDE.md

Read and follow [`AGENTS.md`](./AGENTS.md), [`SKILLS.md`](./SKILLS.md), [`docs/CONTRACTS.md`](./docs/CONTRACTS.md), and [`TASKS.md`](./TASKS.md) before writing any code.

Key reminders:
- Read `.agents/skills/twilio-conversation-relay/SKILL.md` before modifying WebSocket/TwiML code.
- Respect Mustafa (`cmd/`, `internal/relay/`, `internal/llm/`) vs. Mert (`internal/tools/`, `internal/telemetry/`, `web/`) ownership boundaries.
- Always pass `go test -race ./...` and `go vet ./...` before committing. Never commit Twilio or LLM credentials.
