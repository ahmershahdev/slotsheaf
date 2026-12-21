# SlotSheaf delivery roadmap

All ten milestones are open planning stages. Tests, threat controls and documentation are maintained throughout development. Each issue requires implementation, appropriate tests and verifiable acceptance evidence; dates follow estimation.

## M1 - Product research, architecture and repository foundation

### Define product scope, journeys and visual design

Map requirements and every role (Customer, provider, location manager, scheduler, finance operator, support agent, administrator) to tasks, acceptance criteria, sitemap and wireframes. Review three relevant Awwwards references, define original design tokens, accessibility and performance budgets.

### Establish reproducible WordPress engineering foundation

Define WordPress integration boundaries, GPL-compatible licenses, ADRs, logical ERD, REST contracts and migrations. Implement pinned PHP/WordPress/plugin versions, Docker Compose development and test profiles, synthetic seeds and CI lint/test foundation.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M2 - Identity, permissions and security foundation

### Identity lifecycle and authorization

Implement unique normalized verified email, maintained disposable-domain checks with an appeal path, strong password policy and vetted WordPress hashing, MFA/recovery, secure session rotation, role/capability and object-level access checks, abuse restrictions and explicit authorization tests.

### Secure WordPress infrastructure and request boundaries

Implement CSRF nonce and origin checks, request validation, SQL injection and output-escaping tests, nonce-based CSP compatibility, throttling, signed replay-safe callbacks where used, audited moderation, ClamAV upload quarantine, safe secrets and least-privilege services.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M3 - Service catalog and availability

### Locations, resources and working schedules

Develop provider calendars, recurring hours, exceptions, timezones, service duration and capacity.

### Availability and search interface

Build customer filters, accessible time selection, live availability and staff calendar views.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M4 - Reservation and payment workflow

### Hold, confirm and reschedule reservations

Implement transactionally enforced capacity, temporary holds, cancellation rules and waitlist with concurrent slot tests.

### Deposits and refund lifecycle

Use sandbox payments, signed replay-safe webhooks, immutable fee rules and refund/reconciliation controls.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M5 - Communication and customer portal

### Customer account and booking history

Expose owned bookings, rescheduling, attendance and receipt access with secure signed references.

### Reminders and notifications

Implement local mail queue, timezone-aware reminders, opt-out, delivery status and retry/deduplication.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M6 - Staff and business operations

### Staff scheduling and exceptions

Build admin calendar, time-off, resource reassignment, conflict warnings and permission checks.

### Reporting and service configuration

Deliver booking utilization, no-show and cancellation metrics, duration/pricing editor and audit exports.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M7 - Workflow automation and integration

### Waitlist and capacity automation

Implement ordered waitlist offers with expiry, revalidation, duplicate prevention and manual review.

### Calendar interoperability

Implement scoped ICS/API exports, signed callbacks, job recovery, reconciliation and privacy controls.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M8 - Security hardening, UX, SEO and reliability

### Complete responsive UI, accessibility and discoverability

Finish design system, keyboard/screen-reader checks and WCAG 2.2 AA, real HTTP error pages and network-aware offline/reconnect states. Use clean slugs, canonical, breadcrumbs, sitemap, JSON-LD (LocalBusiness, Service, BreadcrumbList), gzip/Brotli, cache invalidation and performance budgets.

### Execute threat model and recovery hardening

Verify all security controls, tamper-evident audit, rate/abuse controls, corrupt and malicious upload cases, concurrency and replay defenses, scoped caches, backup/restore, secret/dependency scans, logging and resource limits. Resolve and retest defects.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M9 - Complete verification, multi-user stress and defect repair

### 100% first-party branch coverage and full E2E testing

Map every role/action and endpoint, block/widget, plugin hook, job and state transition to tests. Use PHPUnit and Xdebug branch coverage, JS coverage and Playwright Chromium/Firefox/WebKit across viewport sizes, validation/denial/failure cases, accessibility and visual regression. Fix defects and rerun.

### Docker smoke, 5–10 simultaneous users and stress suites

Build an isolated Docker test stack; exercise every permitted and forbidden user workflow in concurrent groups of 5 and 10, with distinct accounts, synchronization barriers, invariant checks, smoke, k6 load/stress/spike/soak, restarts and offline recovery. Record breakpoints, fix failures, add regression tests and rerun.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.

## M10 - Final readiness, documentation and project showcase

### Verify clean-clone release and publish evidence

Rebuild and seed from a fresh clone; run full CI, branch coverage, browser matrix, concurrent user/load tests, security checks, restore drill and SBOM. Document real measurements, remaining limits and defects; tag only after acceptance. Hosted deployment remains optional.

### Complete README, GitHub Wiki and repository showcase

Create original SlotSheaf logo and actual 2x2 or 3x3 screenshot grid from passing build with alt text and consistent cropping; update architecture, ERD, stack, setup/demo guide, security and quality evidence; publish wiki, llms.txt and llms-full.txt from public docs. Validate links, formatting, reproducibility and platform exports.

**Exit criteria:** Both workstreams pass their acceptance checks, relevant tests run, defects are resolved and documentation matches verified behavior.
