# Hissa (حصّة)

SaaS for Algerian tutoring centers: QR / RFID attendance, WhatsApp to parents, fees and payroll, an AI layer, and parent, teacher and student apps.

![Hissa (حصّة)](images/cover.webp)

> **This is a showcase repository.** The source code is private. This page describes the product, how it is built and what it looks like. I can walk through the code privately on request.

## The problem

Algerian tutoring centers (مدارس الدعم) still run on paper lists, cash and phone calls. Managers don’t know who attended or who owes money, parents learn about absences too late, teachers are paid from hand-made tallies, and nothing works in Arabic first.

## The solution

Hissa gives each center its own space on a multi-tenant SaaS. Students check in by QR or RFID at a kiosk; parents get a WhatsApp message and see attendance, grades and balance in their app, where they can pay by Edahabia or CIB. Fees, debts and teacher payroll are computed automatically. An AI layer writes weekly parent reports, flags dropout risk with its reasons, builds conflict-free timetables and helps with grading. Every external service has a mock mode, so the full demo runs offline at zero cost.

## Features

- **QR, RFID & NFC attendance**: Kiosk scan by QR or RFID card, teacher NFC roll call on the phone with an offline queue, and an ESP32 door reader with signed requests and anti-passback.
- **WhatsApp to parents**: Absence and payment messages, weekly reports and a two-way assistant that answers « شحال عليا؟ », absences and grades, with handover to a human.
- **Fees, debts & teacher payroll**: Monthly or per-session fees, debts, receipts, online payment by Edahabia / CIB and teacher payouts computed from the sessions taught.
- **AI layer**: Weekly parent reports, explainable dropout risk, exercises and mock exams, AI grading of photographed answer sheets validated by the teacher, and a conflict-free timetable generator.
- **Hissa Copilot**: Ctrl+K or voice in Arabic, darja or French: the request becomes a plan of allowed actions, previewed and confirmed before it runs, with audit and undo.
- **Student space & AI tutor**: A child-safe AI tutor, quizzes, XP, badges and group rankings to keep students revising.
- **Multi-tenant SaaS**: Super Admin with plans and subscriptions in DZD, multi-branch centers, country packs for Algeria, Morocco and Tunisia, and a 10-minute onboarding with messy Excel import.
- **Hissa Explorer**: Public directory of centers with a map, filters, SEO pages per wilaya and subject, pre-registration and verified reviews.
- **Desk app & online classes**: Offline-first Windows reception app (Electron + SQLite, thermal receipts, RFID) and hybrid classes with a video room and attendance from connected time.
- **Security & compliance**: Two-factor authentication, rate limits, CSP, consent, data export and erasure under Algerian law 18-07, backups and health checks.

## Built with

Next.js, TypeScript, React, PostgreSQL, Prisma, NextAuth, next-intl, Tailwind CSS, Capacitor, Electron + SQLite, Claude API, WhatsApp Cloud API, Leaflet / OpenStreetMap, Docker.

## Screenshots

All names and figures shown are demo data.

![Overview (French)](images/overview-fr.webp)

![Kiosk (French)](images/kiosk-fr.webp)

![Ai timetable (French)](images/ai-timetable-fr.webp)

![Dropout risk (French)](images/dropout-risk-fr.webp)

![Copilot (French)](images/copilot-fr.webp)

## Contact

Mossadak Ammara: [portfolio](https://ammara.mossadak.workers.dev/), [LinkedIn](https://www.linkedin.com/in/mossadak-ammara-1363142ab), mossadakammara@gmail.com

Copyright (c) 2026 Mossadak Ammara. All rights reserved. See [LICENSE](LICENSE).
