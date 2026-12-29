<h1>Artur Bulatov</h1>

**Full-stack & mobile developer.** I build products end to end — from database schema and APIs to mobile UI, deployment and monitoring — and ship them to real users.

Software engineering student at Astana IT University · Kazakhstan · RU / KZ / EN

---

### Featured work

| Project | What it is | Stack |
|---|---|---|
| **[kz-toolkit](https://github.com/Bulatovv8/kz-toolkit)** <sub>open source</sub> | Zero-dependency library for Kazakhstan: IIN/BIN and IBAN validation, fiscal receipt QR parsing, National Bank exchange rates. Extracted from Moneybek and SENIM; tested on Node 18–22 in CI. | TypeScript · Vitest · GitHub Actions |
| **[Invoice Fraud Benchmark](https://github.com/Bulatovv8/invoice-fraud-benchmark)** <sub>open source</sub> | Reproducible benchmark for pre-payment invoice fraud checks (IBAN substitution, duplicates, anomalies) with a hard tier of realistic confounders. Rule baseline: F1 1.00 on standard, 0.81 on hard. | Python · synthetic data · CI-verified reproducibility |
| **[Moneybek](https://apps.apple.com/kz/app/moneybek-expense-tracker/id6825653018)** <sub>App Store ↗</sub> | Personal finance app for iOS & Android, live on the App Store. Drag-and-drop money flows, budgets, multi-currency accounts, family budgets, AI receipt & statement parsing. | Expo · React Native · TypeScript · Supabase · Postgres · Claude API |
| **DAKLAB CRM** <sub>(commercial, private)</sub> | Multi-tenant SaaS inbox for WhatsApp, Telegram and Instagram with an AI agent and knowledge base. Running in production. | Next.js · NestJS · Prisma · PostgreSQL · Redis · BullMQ · Docker |
| **[SENIM AI](https://github.com/Bulatovv8/senim-ai)** | FraudTech MVP: checks supplier invoices *before* payment — IBAN substitution, duplicates, VAT errors, anomalous amounts. Fully on-prem, no external AI. | FastAPI · scikit-learn · Tesseract OCR · Next.js · PostgreSQL |
| **[UpCoach AI](https://apps.apple.com/kz/app/upcoachai/id6803819631)** <sub>App Store ↗</sub> | Football coaching app, live on the App Store: drill cards, drag-and-drop tactical board, formations. RU / KZ / EN. | React · Vite · Tailwind |
| **[ClickUp → Telegram bot](https://github.com/Bulatovv8/clickup-telegram-bot)** | Pushes important ClickUp task events to Telegram chats, with filters, subscriptions and webhook verification. | Node.js · Express · PostgreSQL · Docker |
| **[CargoTwin AI](https://github.com/Bulatovv8/cargotwin-ai)** | IoT digital twin for cargo monitoring with anomaly detection (university project). [Live monitor](https://bulatovv8.github.io/cargotwin-ai/monitor/) | Node-RED · Node.js · Wokwi |

### What I work with

**Languages** — TypeScript, JavaScript, Python, SQL, Java
**Frontend & mobile** — React, Next.js, React Native / Expo, Tailwind, TanStack Query
**Backend** — NestJS, FastAPI, Node.js, Prisma, SQLAlchemy, REST, WebSockets, queues (BullMQ / Redis)
**Data** — PostgreSQL, Supabase (RLS, Edge Functions, pg_cron), Redis, pgvector
**AI** — LLM integrations (Claude API), RAG / knowledge bases, OCR, anomaly detection (Isolation Forest)
**Infra** — Docker Compose, Linux servers, Caddy / TLS, backups & restore checks, GitHub Actions CI, EAS builds

### How I work

- Ship to production, not just to a demo: migrations, backups, monitoring, rollback plans.
- Security by default: tenant isolation, encrypted secrets, CSRF, role-based access.
- Tests and type checks on every change.
