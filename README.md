# VoxRelay — Ultra-Low-Latency Go Voice AI Incident Commander on Twilio

> **Hackathon #3:** [Twilio Voice AI Hackathon](https://twilio.devpost.com/)  
> **Track:** Track 1 — The Voice AI Agent  
> **Deadline:** January 25, 2027 · 5:00 PM PST  
> **Team:** Mustafa Yardim (`@cloudafay`) & Mert Bozkurt (`@bozkurtmert`)

## Vision
A sub-300ms real-time voice-native engineering incident commander written in **Go**, built directly on **Twilio ConversationRelay / Media Streams**:

- **Zero-Lag Concurrency & Instant Barge-In:** Pure Go WebSocket hub using `context.WithCancel` per utterance so interrupting the AI mid-sentence halts audio generation in <50ms.
- **Grounded Real-Time Tool Execution:** Diagnoses live service health, inspects recent GitHub commits/deployments, explains root causes conversationally over a real phone call, and executes safe remediation actions strictly behind verbal PIN confirmation.
- **Live Visual War-Room:** Judges dial the live Twilio phone number (or trigger an outbound call) while watching live transcripts, latency gauges, tool traces, and incident timelines stream in real time.

## Status
- [x] Repository initialized & MIT licensed
- [ ] Go Twilio ConversationRelay WebSocket server & barge-in state machine
- [ ] Streaming LLM + deterministic diagnostic tool registry
- [ ] Live SSE/WebSocket war-room dashboard + public phone test trigger
- [ ] <3 min demo video & Devpost submission
