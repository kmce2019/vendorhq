# VendorHQ product specification
Build an original self-hosted multi-tenant event discovery, vendor management and profitability platform for mobile food, beverage, craft and retail vendors. Sippin Station in Grapeland TX is the first tenant, not hardcoded. ROVE OS is a conceptual reference only; do not copy proprietary code, branding or assets.

## Architecture
Modular monolith: Next.js App Router, TypeScript, Tailwind, shadcn/ui, Lucide, Recharts, TanStack Query, React Hook Form, Zod; Python FastAPI, Pydantic, SQLAlchemy, Alembic, REST /api/v1; PostgreSQL UUIDs, UTC timestamps, configurable time zones, decimal or minor-unit money; Redis, Celery and Beat with retries, idempotency and job history. Docker Compose on Debian/Proxmox, internal networking, persistent volumes, health checks, reverse proxy support, no Kubernetes. Pytest, Vitest, Playwright, CI and lockfiles. Backend-managed Argon2id authentication, HttpOnly sessions, CSRF, revocation, RBAC; optional OIDC later.

## Tenancy
Organizations, multiple businesses, users with multiple memberships, switching, roles (platform admin, organization owner/admin, business manager, staff, read-only). Server-side authorization for all tenant IDs; tenant-aware queries and constraints; evaluate RLS. Isolate jobs, exports, caches, files and integrations.

## Modules
- Dashboard: upcoming events, discoveries, deadlines, applications, bookings, projected/actual revenue and profit, activity and alerts.
- Discovery: configurable location/radius, dates, category, vendor type, attendance, fees, amenities and application availability. Festivals, fairs, markets, rodeos, concerts, sports, car shows and community events.
- Research: event name, description, dates/hours, venue/address/coordinates, organizer/contact, website/application URL/deadline, fees, attendance and historical attendance, electricity/water, generator/food restrictions, insurance/permits, exclusivity, setup/teardown, source URLs, verification date and confidence. Distinguish verified, organizer estimate, inferred and unknown; never invent facts.
- Event management: manual/imported events, deduplication, watchlists, recurring series, notes, attachments, contacts, tags, filters and history. Separate public occurrences from tenant participation.
- Applications: discovered, researching, interested, not open, open, submitted, awaiting response, accepted, rejected, confirmed, completed, canceled, not interested. Track dates, fees, documents, communications and follow-ups.
- AI: provider adapters for OpenAI-compatible APIs, Ollama and local models; SearXNG/commercial search, RSS, public feeds, chambers, municipal/tourism calendars and manual URLs. Playwright only as needed. Respect access restrictions and rate limits. Treat web content as untrusted; no autonomous submissions, communications or payments. Record evidence, runs, usage, cost and errors.
- Recurring monitoring: detect new dates, applications, deadlines, fees, venue changes and cancellations; never assume prior-year data is current.
- Finance: estimated/actual sales, discounts, refunds, tax, tips, processing, ingredients, packaging, booth, travel, fuel, lodging, labor, rentals, electricity, permits, insurance, waste and other expenses. Contribution profit, allocated profit, margin, break-even revenue/units, revenue/profit per hour, average transaction, cost per transaction and return on expenses. Conservative/expected/optimistic scenarios; distinguish cash and imputed costs; exclude sales tax from revenue.
- Square: official API, OAuth/sandbox, locations, catalog, orders, payments, refunds, discounts, tax, tips, available fees, item/hourly sales, historical/incremental sync and verified webhooks. Associate by location/time or explicit assignment and review; deduplicate and preserve historical data after catalog/location deletion. Read-only by default.
- Calendar: internal, Google Calendar, ICS, setup/event/teardown and deadline reminders, deduplicated entries.
- Notifications: in-app, SMTP, ntfy, web push, generic webhooks, optional n8n; tenant/user preferences.
- Products: generic categories, variations, sizes, prices, ingredients, packaging, recipe quantities/versions, units, purchase costs, suppliers and cost history. Compatible unit conversions only; density required for mass/volume.
- Inventory/production: ingredients, packaging, finished goods, adjustments, purchases, waste, event plans, quantities, requirements, safety stock, shopping lists; forecast using history, attendance, duration, weather and category, showing assumptions and uncertainty.
- Analytics: event comparisons, revenue/profit trends, product/hourly sales, categories, distance, acceptance, forecast vs actual and accuracy, CSV export.
- Explainable suitability: distance, attendance, fees, duration, profit, history, product fit, competition, amenities, weather, deadlines and conflicts; expose weights and missing data, no guarantees.

## UI and security
Original responsive mobile-first interface, light/dark, accessible WCAG AA contrast, collapsible desktop sidebar, useful mobile navigation, empty/loading/error states, keyboard access. Navigation for implemented modules only. Tenant authorization, input validation, CSRF/XSS/SQL injection prevention, rate limits, encrypted integration credentials, audit logs, safe uploads, webhook signatures, dependency scanning and redacted logs. Block SSRF including private networks, localhost, metadata endpoints and unsafe redirects. Never expose secrets to browsers or send private business data to external AI without authorization.

Read AGENTS.md and ROADMAP.md. Implement only the authorized phase.
