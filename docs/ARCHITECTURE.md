# Architecture

## System overview
Hushline begins as a thin software layer around a human clinical support workflow. The product should optimize context gathering, routing, documentation, and safety review.

## Components
- Static marketing/app shell: landing page, pricing, sample dashboard.
- Parent web app: auth, baby profile, concern intake, file upload, consent.
- Clinician console: queue, baby timeline, AI summary, red-flag checklist, call notes.
- Scheduling/on-call: Calendly or custom rota; Twilio/Zoom for call initiation.
- Data ingestion: manual screenshot upload first; CSV import next; API partnerships later.
- Observability: response-time metrics, queue depth, escalation rates, satisfaction, incident log.

## Suggested stack
- Frontend: Next.js or Remix.
- Backend: Supabase/Postgres + Row Level Security.
- Auth: Clerk or Supabase Auth.
- File storage: Supabase Storage/S3 with short retention.
- Communications: Twilio voice/SMS, Zoom links, SendGrid/Postmark email.
- AI: OpenAI/Anthropic for summarization behind clinician-only interface.

## Safety architecture
- Hard-coded red-flag triage screen before session.
- Emergency disclaimer and “call emergency services” flow for high-risk inputs.
- Clinician license/state constraints stored and enforced.
- All AI output labeled draft and hidden from parent until clinician approves.
- Audit trail for every recommendation and disposition.

## Data retention
Keep only what is needed for service quality and compliance. Default delete uploads after 30 days unless parent opts into longitudinal support. Encrypt data at rest and in transit.

## Integration path
1. Manual screenshot upload.
2. CSV/export parser for major baby trackers.
3. OAuth/read-only API where available.
4. Partnership SDK/embedded support inside tracker communities.
