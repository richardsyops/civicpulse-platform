# CivicPulse — Product Specification

## Product
CivicPulse is a local community information and issue-reporting platform. Residents can discover verified public updates, submit neighbourhood reports and follow their status.

## Initial market
Pilot in one local area with a clearly defined moderation process and at least one trusted community partner. It is not an emergency-response service.

## MVP journey
Resident opens local area → browses official/community updates → submits a report with category and approximate location → moderators review → status changes are published → resident follows progress.

## MVP modules
1. Public browsing by locality and category
2. Resident account and profile
3. Issue submission with description, category and optional image
4. Approximate map pin and privacy-aware location handling
5. Report status and update timeline
6. Moderator queue, triage and duplicate marking
7. Verified organisation profiles and announcements
8. Abuse reporting and audit history

## Core data model
User, Locality, Organisation, OrganisationVerification, Announcement, IssueReport, ReportMedia, ReportUpdate, ModerationAction, AbuseReport.

## Trust, safety and privacy
Clearly distinguish verified organisation updates from resident submissions. Never label an unverified claim as confirmed. Avoid publishing exact home addresses or sensitive reporter identity. Provide report visibility controls, moderation tools, rate limits and appeal/contact routes. Display an explicit emergency disclaimer and direct urgent danger to local emergency services.

## Suggested stack
Next.js, TypeScript, PostgreSQL/Supabase, MapLibre, private media storage, moderation queue, Vitest and Playwright.

## Non-goals for MVP
No emergency dispatch, public accusation wall, automatic identity verification or unmoderated real-time public chat.

## Acceptance criteria
- Reports have clear statuses and an auditable update history.
- Private reporter details are not exposed publicly.
- Moderators can hide, merge and resolve reports.
- Verified organisation status is explicit and traceable.
- Maps display approximate locations where exact precision is unsafe.
