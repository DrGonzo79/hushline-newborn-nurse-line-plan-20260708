# PRD — Hushline

## Product goal
Help first-time parents resolve overnight newborn uncertainty in under 10 minutes with context-aware nurse/lactation support grounded in baby-tracker data.

## ICP
- Baby age: 0-6 months.
- Parent profile: first-time, sleep deprived, already tracking feeds/sleep/diapers, willing to pay for reassurance.
- Acquisition clusters: Huckleberry/Nanit/Snoo/Baby Tracker users; postpartum doulas; lactation consultants; pediatrician after-hours overflow.

## JTBD
“When something feels wrong overnight, help me understand whether this is normal, what to do next, and when to escalate — using the data I already logged.”

## MVP scope
- Parent account and baby profile.
- Intake form for current concern, age, temperature, feeding, diapers, sleep, meds, red flags.
- Upload screenshots/CSV/manual log from tracker.
- Nurse dashboard with 72-hour summary, flags, suggested questions, escalation checklist.
- Live Zoom/phone handoff within 10 minutes.
- Post-call summary and confidence score.
- Admin roster/schedule for nurses.

## Non-goals
- No diagnosis.
- No emergency service replacement.
- No autonomous medical advice.
- No direct EHR integration in MVP.

## Success metrics
- Median time to first human response < 7 minutes.
- Parent confidence score increases by >=2 points on 5-point scale.
- 60%+ month-one renewal for subscribers.
- <5% safety/quality incidents requiring review.
- 25%+ of one-off users convert to monthly plan.

## Data model
- Parent: id, contact, timezone, consent, plan, pediatrician info.
- Baby: id, parent_id, DOB, gestational age, weight notes, allergies, feeding type.
- LogSnapshot: baby_id, source_app, time_window, feeds, sleep, diapers, temperature, notes, uploaded_files.
- Concern: id, urgency, category, symptoms, red_flags, intake_text, status.
- Session: concern_id, clinician_id, start/end, disposition, follow_up, confidence_before/after.
- Clinician: license, specialty, availability, state coverage, quality score.

## AI/model strategy
Use AI only as clinical operations assist: summarize logs, detect missing intake fields, surface red-flag checklist, draft non-diagnostic after-call note, cluster repeated concerns for knowledge base. Require clinician confirmation before any parent-facing guidance.
