---
name: twilio-conversation-relay
description: Twilio ConversationRelay TwiML, WebSocket JSON wire protocol, Go sub-50ms barge-in cancellation, and X-Twilio-Signature security rules for VoxRelay.
---

# Twilio ConversationRelay Skill (Go WebSocket Engine)

Reference upstream repositories:
- [twilio-labs/conversationrelay-bridge-js](https://github.com/twilio-labs/conversationrelay-bridge-js)
- [twilio-labs/mcp](https://github.com/twilio-labs/mcp)

## 1. TwiML Entrypoint (`POST /voice`)
Return `Content-Type: application/xml` pointing Twilio to your public `wss://` endpoint:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Connect>
    <ConversationRelay
      url="wss://YOUR_PUBLIC_HOST/ws"
      welcomeGreeting="VoxRelay Incident Commander online. Which service is alerting?"
      interruptible="true"
      dtmfDetection="true"
    />
  </Connect>
</Response>
```

## 2. WebSocket Wire Protocol (`/ws`)
Incoming JSON frames from Twilio:
- `{"type":"setup","sessionId":"...","callSid":"...","from":"...","to":"...","customParameters":{}}`
- `{"type":"prompt","voicePrompt":"...","lang":"en-US","last":true}`
- `{"type":"interrupt","utteranceUntilInterrupt":"...","durationUntilInterruptMs":420}`
- `{"type":"dtmf","digit":"4"}`
- `{"type":"error","description":"..."}`

Outgoing JSON frames to Twilio:
- Stream spoken text chunk: `{"type":"text","token":"Checking latest deployment... ","last":false}`
- Final chunk of turn: `{"type":"text","token":"Commit 4eb4664 passed all tests.","last":true}`
- Play audio asset: `{"type":"play","source":"https://.../alert.mp3","loop":1}`
- Send DTMF digits: `{"type":"sendDigits","digits":"1234"}`
- Switch language: `{"type":"language","ttsLanguage":"tr-TR","transcriptionLanguage":"tr-TR"}`
- Hang up cleanly: `{"type":"end","handoffData":"{}"}`

## 3. Go Sub-50ms Barge-In Pattern (CRITICAL!)
- Maintain one per-call `session` struct protected by a mutex + an `activeCancel context.CancelFunc` for the currently streaming LLM/TTS turn.
- On `prompt`: cancel any stale `activeCancel`, create `turnCtx, cancel := context.WithCancel(callCtx)`, spawn goroutine streaming LLM tokens directly into `{"type":"text","token":chunk,"last":false}` frames (using a serialized WebSocket write channel — `gorilla/websocket` is NOT concurrent-write safe!).
- On `interrupt`: call `activeCancel()` immediately (<1ms), flush/drop queued unsent text chunks, record `barge_in_ms` telemetry for the live War-Room dashboard, and preserve `utteranceUntilInterrupt` in conversation history so the LLM knows what the caller ACTUALLY heard!

## 4. Security & Hackathon Testing Rules
- Validate `X-Twilio-Signature` (HMAC-SHA1) on `/voice` webhooks when `TWILIO_AUTH_TOKEN` is set.
- NEVER commit `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, or LLM API keys.
- Any destructive/mutating remediation tool (rollback, restart, scale) MUST be gated behind a **verbal or DTMF 4-digit PIN** confirmed on the call!
- Remember: Twilio judges test between **Feb 4 – Feb 16, 2027** — keep the public phone number / outbound call trigger active throughout the entire judging window!
