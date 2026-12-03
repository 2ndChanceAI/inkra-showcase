# Inkra (showcase)

**Case management and team calls for nonprofits, where the AI stays off until everyone agrees to turn it on.**

Inkra is the product I am building at [Scrybe Solutions](https://www.scrybesolutions.com). The source code is private while it is in active development; this page explains what it does and the decisions behind it. A live walkthrough is available on request.

## The problem

I was a reentry case manager. Most of the job was paperwork: notes after every session, the same intake typed into two systems, decisions made in a group chat and then re-entered by hand. Most AI tools answer that by recording everything. In reentry and health work, that breaks trust with the people we serve.

## What Inkra does

| Area | What it does |
|---|---|
| **Consent-first calls** | AI is off by default. Anyone on the call can ask to turn it on, and it runs only while everyone has said yes. The database is the only source of truth for consent, and the transcriber is removed the moment consent ends. |
| **Clients, programs and reports** | Organizations, care teams and program teams, enrollments, attendance and funder-ready reports, with role-based screens for each kind of staff. |
| **Forms with AI help** | Reads a paper form and fills the digital one, with hourly and daily usage limits and nothing stored from the upload. |
| **Actions from team chat** | When teammates make a decision in chat ("let's move it to Thursday"), Inkra marks it quietly. One tap shows a plan card with a checkbox for each change; nothing happens until a person confirms, and the AI never posts in the conversation. Two-minute undo. |
| **Permissions that grow with use** | Small nonprofits have people who wear several hats. Staff earn abilities through approved work instead of getting broad access on day one. |
| **Scrybe Academy link (built, not yet deployed)** | Two-way link with [Scrybe Academy](https://github.com/2ndChanceAI/scrybe-academy) over signed requests. Learners in linked courses join the program roster (new people arrive as Pending for staff review), clients staff enroll get a course invite, and results flow onto each client's record: course completions (counted in funder reports), lessons, exercise scores, attendance, certificates, credit milestones and goals. Credit data follows the participant's choice, or the program's when a grant requires it. Matched by exact email on one client only; never enrolls anyone; covered by 57 attack tests. |
| **Pathways (in design)** | Milestone tracks like a Credit Pathway (secured card to regular card) where a bank or credit union partner can approve a step without Inkra ever storing account numbers, balances or credit reports. |

## Screenshots

All names and numbers below are demo data in a test organization.

**Reports for funders:** people served, hours delivered and attendance by program
![Reports](screenshots/01-reports.jpg)

**Clients**
![Clients](screenshots/02-clients.jpg)

**Case notes in SOAP format**
![Client notes](screenshots/03-client-notes.jpg)

**Programs with sessions and attendance**
![Program detail](screenshots/04-program-detail.jpg)

## Design decisions

- **Humans decide, AI assists.** The AI drafts plans and fills forms; a person confirms every change.
- **Least data.** No analytics, ad networks, outside fonts or tracking. Partners see only a program ID, first name and last initial, never notes or contact details. Sharing needs a signed, revocable consent.
- **Rules live in the database.** Consent, roles and privacy are enforced with Postgres row-level security, so a bug in the app cannot skip them.
- **Honest claims.** Encryption is designed but not built yet, so the product is not described as end-to-end encrypted.
- **Accessible by default.** Every color pair is checked against WCAG AA; motion respects reduced-motion settings.

## Security work

- Row-level security on every table, with automated **attack tests** that try to break the rules (for example, 21 tests for earned permissions, 16 for chat privacy and 57 for the Scrybe Academy link).
- Invite-only sign-up, per-person rate limits, CAPTCHA on web sign-in.
- CI runs gitleaks, osv-scanner, semgrep, type checks and a release check that fails if test-only controls reach a production build.
- Written plans for data handling, sessions, two-factor for admins and abuse limits.

## Built with

React Native and Expo (iPhone, Android, web) · TypeScript · Supabase (Postgres, auth, realtime, edge functions) · LiveKit (calls) · AssemblyAI (transcription, only while consent is on) · Anthropic Claude (form and planning help) · Vercel · built with Claude Code

## Progress

- 88+ commits and 46 pull requests since Nov 20, 2026
- 20 database migrations and 8 server functions (the newest pair is in review)
- Status: in active development, not yet in production use

## Contact

Richard (RJ) Jones · [LinkedIn](https://www.linkedin.com/in/richard-jones-9a0b19389) · richard@scrybesolutions.com
