Planned improvements for Career Intelligence, roughly prioritized by impact and feasibility.

---

## In Progress

### PWA (Progressive Web App)

**Goal:** Access and use Career Intelligence on mobile devices without a native app.

**Status:** PWA view scaffolding exists in `app/views/pwa/` (routes currently commented out). Needs service worker registration, manifest configuration, and mobile-responsive styling refinements.

**Why:** Quick reference to STAR stories, resource sheets, and interview prep guides while on the go — especially useful immediately before interviews.

---

## Near-Term

### Sign-In Page UI Improvements

**Goal:** Replace the default Devise sign-in page with a polished, branded login experience.

**Why:** The sign-in page is the first impression for visitors. A professional login page strengthens the portfolio presentation and matches the quality of the rest of the app.

### Dockerized Deployment

**Goal:** Production-ready Docker deployment using the existing multi-stage Dockerfile and Kamal configuration.

**Status:** The Dockerfile is complete (Ruby 3.4.6 slim image, jemalloc, non-root user, Thruster). `config/deploy.yml` exists for Kamal orchestration. Needs target server provisioning and deployment pipeline finalization.

### Public Deployment

**Goal:** Deploy to a public URL so visitors can experience the demo mode without running the app locally.

**Status:** Infrastructure TBD. The demo mode is fully functional — unauthenticated visitors get read-only access to seed data.

**URL:** TBD — will be updated here once deployed.

---

## Medium-Term

### Enhanced GitHub Actions CI/CD

**Goal:** Expand the current CI pipeline beyond security scanning, linting, and tests.

**Current pipeline:**

- Brakeman security scan
- Importmap dependency audit
- RuboCop linting
- RSpec test suite with PostgreSQL service

**Planned additions:**

- Automated deployment on merge to `main` (via Kamal)
- Code coverage reporting and thresholds
- Database migration safety checks
- Performance regression detection
- Staging environment deployment on PR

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

_Enhancements will be moved here as they are completed._

---

← [Data-Driven Job Search Strategy](Data-Driven-Job-Search-Strategy) | [Back to README](../#career-intelligence)
