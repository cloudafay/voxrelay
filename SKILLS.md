# SKILLS.md — Bundled & Upstream Skills for VoxRelay

All required skills are **already vendored in `.agents/skills/`**:

| Skill | Local Path | Source | Who Needs It |
| :--- | :--- | :--- | :--- |
| **`twilio-conversation-relay`** | `.agents/skills/twilio-conversation-relay/SKILL.md` | Synthesized from [twilio-labs/conversationrelay-bridge-js](https://github.com/twilio-labs/conversationrelay-bridge-js) & Twilio docs | Both Mustafa & Mert |
| **`golang-patterns`** | `.agents/skills/golang-patterns/SKILL.md` | Vendored Go concurrency & design guide | Both |
| **`golang-testing`** | `.agents/skills/golang-testing/SKILL.md` | Vendored Go race-free testing guide | Both |
| **`api-design`** | `.agents/skills/api-design/SKILL.md` | Vendored REST/SSE API guide | Both |
| **`security-and-hardening`** | `.agents/skills/security-and-hardening/SKILL.md` | Vendored security & webhook hardening guide | Both |
| **`frontend-design`** | `.agents/skills/frontend-design/SKILL.md` | Vendored War-Room dashboard UI craft guide | Mert (`web/`) |

## External Free Resources & Setup
- **Twilio Account:** Use the hackathon Twilio trial + request the **\$25 Twilio hackathon promo code** from the Devpost Resources tab so the test number stays live through **Feb 16, 2027** judging!
- **Public HTTPS/WSS Tunnel for Local Dev:** `cloudflared tunnel --url http://localhost:8080` (free, zero account limits) or deploy single Go binary to Render / Fly.io free tier.
- **Go 1.24+** required locally.
