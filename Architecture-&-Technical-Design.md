# Architecture & Technical Design

Career Intelligence is a Rails 8 monolith built on PostgreSQL, using Hotwire for frontend interactivity and a service-oriented backend for analytics. This page covers the domain model, multi-role system, service layer, database design, and authorization model.

---

## Domain Model

```
User
├── CommunityPulseVotes (public, anonymous widget data)
├── Companies
│   ├── Contacts
│   ├── Opportunities
│   │   ├── OpportunityTechnologies ↔ Technologies
│   │   ├── InterviewSessions (→ Contact optional)
│   │   ├── StarStoryOpportunities ↔ StarStories
│   │   └── ResourceSheets
│   └── ResourceSheets
├── StarStories
├── CoreNarratives
├── ResourceSheets
└── ResourceGuideQuestions
```

**Key relationships:**

- All data is scoped to a `User` — either directly or through `Company`
- `Opportunity` is the central model, connecting to technologies, interviews, STAR stories, and resource sheets
- `Technology` is a shared reference table (75 entries, 6 categories) linked to opportunities via a join table
- `StarStory` connects to multiple opportunities through `StarStoryOpportunity`
- `CommunityPulseVote` captures anonymous public poll votes and broadcasts live updates via Turbo Streams

---

## Multi-Role System

Opportunities support multiple role types through a flexible architecture that avoids rigid column proliferation.

### Design

Each opportunity has:

- `role_type` — an enum string (`software_engineer`, `sales_engineer`, `solutions_engineer`, `product_manager`, `support_engineer`, `success_engineer`, `other`)
- `role_metadata` — a JSONB column with a GIN index for fast querying

### Concern Modules

Role-specific logic lives in `app/models/concerns/role_types/`:

| Module              | Key Metadata Fields                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `SoftwareEngineer`  | tech_stack_importance, required/nice-to-have technologies, architecture_type, team_size, greenfield_vs_legacy           |
| `SalesEngineer`     | sales_motion, deal_type, ACV range, quota_type, customer_persona, demo_intensity, pressure_sources, nervous_system_cost |
| `SolutionsEngineer` | Customer success and implementation-focused fields                                                                      |
| `ProductManager`    | product_stage, product_type, pm_type, engineering_ratio, stakeholder_complexity, data_driven_level, roadmap_horizon     |
| `SupportEngineer`   | Support-specific workflow fields                                                                                        |
| `SuccessEngineer`   | Customer success lifecycle fields                                                                                       |

Each concern module provides:

- Validation hooks for its metadata structure
- Helper methods (e.g., `tech_stack_summary`, `sales_motion_summary`, `product_summary`)
- Metadata structure documentation

The Opportunity model includes all concern modules, and the active one is determined by `role_type`.

### Why JSONB?

- **Flexibility** — Each role type stores different fields without schema migrations
- **Queryability** — GIN index enables efficient queries like `WHERE role_metadata @> '{"sales_motion": "enterprise"}'`
- **Extensibility** — New role types can be added with a concern module and enum value — no migrations needed

---

## Service Layer

### TechStackAnalyzer

`app/services/tech_stack_analyzer.rb`

Analyzes technology demand patterns across tracked opportunities:

| Method                            | Purpose                                               |
| --------------------------------- | ----------------------------------------------------- |
| `analyze_combinations`            | Full tech stack groupings with frequency counts       |
| `analyze_main_stack_combinations` | Backend + Frontend pairing analysis                   |
| `analyze_by_category`             | Technology counts grouped by category                 |
| `top_technologies(limit)`         | Most frequently requested individual technologies     |
| `analyze_pairings(tech_name)`     | What other technologies appear alongside a given tech |
| `learning_priorities(min_count)`  | High-value skills to focus on based on demand         |
| `learning_insights(limit)`        | Contextual insights with priority scoring             |

### RoleFocusAnalyzer

`app/services/role_focus_analyzer.rb`

Drives dashboard insights based on role distribution:

- Calculates role type distribution across opportunities
- Generates role-specific focus area recommendations
- For Software Engineer roles, focus areas are driven by technology demand data
- For other roles, provides predefined domain-specific focus areas

### UrlShortenerService

`app/services/url_shortener_service.rb`

- Uses the is.gd API (free, no API key required) to shorten URLs
- Applied via `before_save` callbacks on Company, Contact, and Opportunity models
- Graceful fallback — retains original URL if shortening fails

### CSV Exporters

Three exporters for data portability:

- `OpportunitiesCsvExporter` — Opportunities with role metadata
- `InterviewSessionsCsvExporter` — Interview sessions with scoring
- `StarStoriesCsvExporter` — STAR stories with skills and outcomes

---

## Database Design Highlights

### Indexing Strategy

| Index                                                 | Table                    | Purpose                                  |
| ----------------------------------------------------- | ------------------------ | ---------------------------------------- |
| GIN on `role_metadata`                                | opportunities            | Fast JSONB containment queries           |
| GIN on `skills`                                       | star_stories             | Array column search                      |
| Composite unique on `[opportunity_id, technology_id]` | opportunity_technologies | Prevent duplicate associations           |
| `lower(name)` unique                                  | companies                | Case-insensitive company name uniqueness |
| Composite on `[opportunity_id, scheduled_at]`         | interview_sessions       | Efficient interview timeline queries     |
| Composite on `[narrative_type, role_target]`          | core_narratives          | Fast narrative lookup by type and role   |

### Enum Usage

Heavy use of Rails enums for controlled vocabularies:

- Interview stages: `recruiter`, `hiring_manager`, `technical`, `panel`, `take_home`, `final`
- Interview signals: `strong_yes`, `yes`, `neutral`, `no`, `strong_no`
- STAR story categories: `incident`, `technical_mistake`, `leadership`, `devops`, `refactor`, `conflict`, `architecture`, `scaling`, `problem_solving`, `collaboration`, `innovation`
- Company types: `Product`, `Consultancy`, `Staffing`

### Rich Text & Attachments

- `ActionText` for interview session notes (rich text with formatting)
- `ActiveStorage` configured for file attachments

---

## Authorization Model

### User Scoping

All queries are scoped to the current user throughout every controller:

```ruby
# Every controller uses this pattern
current_or_demo_user.companies
current_or_demo_user.opportunities  # through companies
current_or_demo_user.contacts       # through companies
current_or_demo_user.star_stories
```

### Demo Mode

- A `demo` boolean flag on the User model identifies the demo account
- `current_or_demo_user` helper returns the signed-in user or falls back to the demo user
- Write operations (POST, PATCH, DELETE) are blocked for unauthenticated users via `require_authentication_for_writes`
- Demo visitors see real seed data but cannot modify anything

### Admin-Only Pulse Readout

- `admin_user?` currently maps to: signed-in user and not demo user
- `/admin/community-pulse` is restricted by controller guards (`authenticate_user!` + `require_admin_user`)
- Demo users are redirected back to dashboard with an access alert
- This page exposes aggregate-only analytics (daily topic counts and 7-day breakdown)

---

## Frontend Architecture

- **Hotwire (Turbo + Stimulus)** — SPA-like page transitions without a JavaScript framework
- **Turbo Streams (Community Pulse)** — Public sign-in widget streams live updates for totals and recent activity
- **Tailwind CSS 4** — Utility-first CSS framework with custom component layer for dashboard grids and role-focus layouts
- **Responsive Design** — Adaptive layouts via Tailwind breakpoints (`md:`, `lg:`), hidden columns on mobile, viewport-relative table heights
- **Importmap** — ES module loading without a bundler (no Webpack/esbuild)
- **Propshaft** — Modern asset pipeline (replaces Sprockets)
- **PWA** — Installable web app with service worker (cache-first static assets, network-first HTML), web app manifest, and mobile meta tags
- **Role-specific form partials** — Each role type renders different form fields dynamically
- **Technology checkboxes** — Grouped by category for opportunity forms

---

## Infrastructure

### Rails 8 Solid Adapters

- **Solid Queue** — Database-backed job queue (Rails 8 default, replaces Sidekiq/Redis)
- **Solid Cache** — Database-backed cache store (Rails 8 default)
- **Solid Cable** — Database-backed Action Cable adapter (Rails 8 default)

### AWS Production Architecture

```
Route 53 (mycareerintel.com)
  └─► ALB (HTTPS/443 via ACM certificate)
        ├─► HTTP/80 → 301 redirect to HTTPS
        └─► HTTPS/443 → EC2 Target Group
              └─► EC2 t3.micro (Docker container, port 80)
                    └─► RDS PostgreSQL (private subnet)
```

| Component      | Service               | Details                                                             |
| -------------- | --------------------- | ------------------------------------------------------------------- |
| DNS            | Route 53              | A-record alias to ALB                                               |
| SSL/TLS        | ACM                   | Managed certificate for `mycareerintel.com` + `*.mycareerintel.com` |
| Load Balancer  | ALB                   | HTTPS termination, HTTP→HTTPS redirect                              |
| Compute        | EC2 (t3.micro)        | Docker container with multi-stage build, jemalloc, Thruster proxy   |
| Database       | RDS PostgreSQL        | Private subnet, automated backups                                   |
| Container Repo | ECR                   | Private Docker image registry                                       |
| Remote Mgmt    | SSM (Systems Manager) | Secure remote command execution (no SSH needed)                     |

### Observability

| Tool        | Gem          | Purpose                                                                |
| ----------- | ------------ | ---------------------------------------------------------------------- |
| Sentry      | sentry-rails | Exception tracking, error grouping, and alerting in staging/production |
| Honeybadger | honeybadger  | Exception tracking and uptime/insights monitoring in production        |
| AppSignal   | appsignal    | Performance monitoring, throughput, error rates, and host metrics      |
| Bullet      | bullet       | N+1 query and unused eager load detection (development only)           |

- Sentry is configured via `config/initializers/sentry.rb` with DSN and environment sourced from env vars (`SENTRY_DSN`, `SENTRY_ENVIRONMENT`).
- Honeybadger is configured via `config/honeybadger.yml` with API key sourced from env vars (`HONEYBADGER_API_KEY`) and environment inferred from `Rails.env`.
- AppSignal is configured entirely via env vars (`APPSIGNAL_PUSH_API_KEY`, `APPSIGNAL_APP_NAME`, `APPSIGNAL_APP_ENV`).
- Bullet is enabled in `config/environments/development.rb` with browser alerts, Rails logger output, and page footer warnings.

---

### CI/CD Pipeline

GitHub Actions workflow with manual deploy trigger (`workflow_dispatch`):

1. **CI jobs** (run on every push/PR): Brakeman scan, importmap audit, RuboCop lint, RSpec tests
2. **Deploy job** (manual trigger only): Build Docker image → push to ECR → SSM command to EC2 → pull image & restart container

Deploy uses AWS SSM `send-command` with a base64-encoded script — avoids SSH port exposure and handles secrets safely via Docker `--env-file`.

---

← [Back to README](../#career-intelligence) | [Features & Usage Guide →](Features-&-Usage-Guide)
