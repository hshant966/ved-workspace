# ads4you AI Voice Agent — Technical Architecture

---

## System Overview

```
Customer Call → Phone Network → Voice API → AI Agent → Action Engine → Notification
                                                        ↓
                                                   CRM / Calendar
```

---

## Tech Stack

### Voice Layer
- **Bolna.ai** — Voice agent infrastructure (STT + TTS + conversation flow)
- **Sarvam AI** — Indian language STT/TTS (Hindi, Marathi, Tamil, Telugu, etc.)
- **ElevenLabs** — Premium English TTS (backup/comparison)
- **Twilio / Exotel** — Phone number provisioning & call routing (India)

### Intelligence Layer
- **LLM** — OpenAI GPT-4o-mini / Llama 3.1 for conversation understanding
- **Custom prompts** — Per-client business logic, FAQs, pricing, availability
- **RAG** — Client's business knowledge base for accurate answers

### Integration Layer
- **WhatsApp Business API** — Call summaries, notifications
- **Google Calendar API** — Appointment booking
- **Zoho CRM / HubSpot** — Lead logging
- **Webhook system** — Custom integrations for any CRM

### Infrastructure
- **Hosting** — VPS (DigitalOcean / AWS Lightsail)
- **Database** — PostgreSQL (call logs, analytics)
- **Queue** — Redis (call processing)
- **Monitoring** — Uptime Kuma + Grafana

---

## Call Flow

```
1. INCOMING CALL
   ├── Phone number routes to Bolna.ai / Twilio
   ├── AI answers in <3 seconds
   └── Caller hears custom greeting (in their language)

2. CONVERSATION
   ├── STT converts speech to text (Sarvam for Indian langs)
   ├── LLM processes intent + generates response
   ├── TTS converts response to speech
   └── Loop until caller's need is resolved

3. ACTION
   ├── BOOK APPOINTMENT → Google Calendar API
   ├── LOG LEAD → CRM (Zoho/HubSpot/webhook)
   ├── ANSWER FAQ → From client's knowledge base
   ├── ROUTE CALL → Forward to business owner
   └── COLLECT INFO → Name, phone, requirement

4. NOTIFICATION
   ├── WhatsApp message to business owner
   │   ├── Caller name & number
   │   ├── What they wanted
   │   ├── Action taken (booked/logged/routed)
   │   └── Priority level
   └── Dashboard updated with call details

5. ANALYTICS
   ├── Call logged in database
   ├── Metrics updated (calls answered, missed, booked)
   └── Weekly/monthly reports generated
```

---

## Client Onboarding Process

```
DAY 1: Information Gathering
├── Business name, type, services
├── Operating hours
├── Pricing / packages
├── FAQs (10-20 common questions)
├── Appointment availability
├── Preferred language(s)
├── Phone number to forward urgent calls
└── WhatsApp number for notifications

DAY 1-2: AI Configuration
├── Create custom conversation flow
├── Train on client's business knowledge
├── Set up phone number routing
├── Configure WhatsApp notifications
├── Test calls in all supported languages
└── Client review & approval

DAY 2: Go Live
├── Port/activate phone number
├── AI agent goes live
├── Monitor first 24 hours closely
├── Adjust based on real call patterns
└── Hand off to client with training
```

---

## Scaling Plan

### Phase 1: Manual (0-10 clients)
- Ved configures each client manually
- Custom setup per business
- White-glove onboarding
- **Timeline:** Now - Month 2

### Phase 2: Semi-Automated (10-50 clients)
- Self-service onboarding form
- Template-based AI configuration
- Automated testing & deployment
- **Timeline:** Month 2-4

### Phase 3: Platform (50+ clients)
- Client dashboard (self-manage)
- One-click deployment
- Marketplace of industry templates
- Reseller/white-label program
- **Timeline:** Month 4+

---

## Key Metrics to Track

| Metric | Target | Why |
|--------|--------|-----|
| Call answer rate | >95% | Core value prop |
| Avg response time | <3 seconds | User experience |
| Appointment booking rate | >30% of calls | Revenue impact |
| Client retention | >90% monthly | Business health |
| NPS score | >50 | Client satisfaction |
| Cost per call | <₹2 | Margin protection |

---

*Document: ads4you Tech Architecture — v1.0 — March 31, 2026*
