# Roadmap & Future Enhancements

Planned improvements for Career Intelligence, roughly prioritized by impact and feasibility.

---

## Near-Term

### Sign-In Page UI Improvements

**Goal:** Replace the default Devise sign-in page with a polished, branded login experience.

**Why:** The sign-in page is the first impression for visitors. A professional login page strengthens the portfolio presentation and matches the quality of the rest of the app.

**Progress update (May 2026):** A public-facing Live Community Pulse widget now runs on the sign-in page with Turbo Streams, including one-tap voting, live totals/activity updates, and burst rate limiting.

---

## Medium-Term

### RAG / VectorDB Integration

**Goal:** Add a Retrieval-Augmented Generation layer to surface refined insights from the accumulated job search data.

**Potential use cases:**

- Semantic search across STAR stories, interview notes, and resource sheets
- AI-powered company research summaries from stored data
- Pattern detection: "opportunities with these characteristics tend to result in offers"
- Intelligent resource sheet generation using context from similar past opportunities

**Considerations:** Vector database selection (pgvector as a PostgreSQL extension for simplicity vs. a dedicated vector DB), embedding model selection, and query interface design.

### Wins Tracking System

**Goal:** A new module to capture achievements as they happen and articulate their value to prospective employers.

**Concept:**

- Track wins (certifications earned, projects completed, skills demonstrated, positive interview signals)
- Link wins to the skills and technologies they validate
- Generate "impact narratives" that connect wins to employer value propositions
- Surface relevant wins when preparing for specific opportunities

**Why:** Job searching is a long process. Tracking wins maintains momentum and provides concrete talking points for interviews — "Since starting my search, I've earned AWS SAA-C03, built two full-stack apps, and..."

---

## Longer-Term

### GraphQL Endpoint

**Goal:** Expose a GraphQL API alongside the existing HTML interface.

**Potential uses:**

- Power a future React or mobile frontend
- Enable third-party integrations or personal automation
- Provide a more flexible data query interface than REST for complex analytics
- Portfolio demonstration of API design skills

**Status:** Usage TBD — the primary driver is adding GraphQL to the portfolio's demonstrated skill set while providing a practical API layer.

---

## Completed Enhancements

### Dockerized AWS Deployment

**Completed:** April 2026

Production deployment on AWS using Docker:

- **EC2 (t3.micro)** — Multi-stage Docker build with jemalloc optimization and Thruster HTTP proxy
- **RDS PostgreSQL** — Managed database in private subnet with automated backups
- **ALB + ACM** — HTTPS termination with managed SSL certificate, HTTP→HTTPS redirect
- **Route 53** — DNS for [mycareerintel.com](https://mycareerintel.com)
- **ECR** — Private Docker image registry
- **SSM** — Secure remote command execution (no SSH port exposure)

### Enhanced GitHub Actions CI/CD

**Completed:** April 2026

Full CI/CD pipeline via GitHub Actions:

- **CI jobs** (every push/PR): Brakeman security scan, importmap audit, RuboCop linting, RSpec test suite
- **Deploy job** (manual `workflow_dispatch` trigger): Build Docker image → push to ECR → deploy to EC2 via SSM
- Uses base64-encoded deploy script with Docker `--env-file` for secure secret handling

### PWA (Progressive Web App)

**Completed:** April 2026

Career Intelligence is now installable as a Progressive Web App on mobile and desktop:

- **Web App Manifest** — App name, icons (192px + 512px), standalone display mode, theme colors
- **Service Worker** — Cache-first for static assets, network-first for HTML, automatic cache versioning
- **Service Worker Registration** — Auto-registered on page load
- **Mobile Meta Tags** — Apple and Android web-app-capable tags, theme color, touch icons

### Responsive Design & Tailwind CSS 4

**Completed:** April 2026

Full mobile-responsive refactoring using Tailwind CSS 4 utility classes:

- **Dashboard** — Row-based layout: KPI stat cards → Applications by Week → Tech Skills + Source Distribution → Focus Areas by Role Type, all with responsive grid breakpoints
- **Index Tables** — Secondary columns hidden on small screens (`hidden md:table-cell`) across all five index views (Contacts, Opportunities, Interview Sessions, Resource Sheets, STAR Stories)
- **Sticky Table Headers** — All index tables have fixed headers with scrollable data and viewport-relative heights (60vh → 70vh → 80vh)
- **CI Pipeline** — Tailwind build step added to GitHub Actions workflow

### Live Community Pulse (Hotwire)

**Completed:** May 2026

Public-facing real-time interaction on the sign-in page:

- **One-tap poll widget** with anonymous vote options
- **Turbo Stream broadcasts** update totals and recent activity in real time
- **Live-update animation** on stream replacement for immediate visual feedback
- **Burst rate limit guard** on vote endpoint (5 requests / 10 minutes per IP)
- **Admin readout page** at `/admin/community-pulse` with daily topic counts and 7-day breakdown

---

← [Data-Driven Job Search Strategy](Data‐Driven-Job-Search-Strategy) | [Back to README](../#career-intelligence)
