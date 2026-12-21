# Proposed architecture

A PHP-first WordPress application with a custom theme, Gutenberg blocks and a domain plugin. Use WordPress APIs, REST endpoints and custom InnoDB tables for transactional invariants where necessary.

```mermaid
flowchart TD
    U[Browser and editor] --> S[HTTPS reverse proxy]
    S --> WP[WordPress PHP and theme]
    WP --> E[Custom domain plugin and REST controllers]
    E --> DB[(MySQL or MariaDB)]
    E --> C[(Scoped object cache)]
    E --> J[Scheduled jobs and workers]
    J --> DB
    E --> Q[Upload quarantine]
    Q --> V[ClamAV validation]
    V --> F[Screened file storage]
    E --> O[Audit, metrics and logs]
    J --> O
```

## Technology stack

| Layer | Planned technology |
| --- | --- |
| Core | WordPress, supported PHP, MySQL or MariaDB, WP-CLI |
| Platform | Custom block theme, Gutenberg blocks, WordPress REST and PHP plugin |
| Frontend | PHP templates, semantic HTML, modern CSS, JavaScript/TypeScript where appropriate |
| Domain | WordPress capability/nonce APIs, validated REST, InnoDB constraints and migrations |
| Jobs and caching | WP-Cron with controlled runner or Action Scheduler, optional Redis object cache |
| Security | HTTPS proxy, ClamAV quarantine, scoped secrets, audit and rate limits |
| Infrastructure | Docker Compose, GitHub Actions, local mail/payment simulators where applicable |
| Tests | PHPUnit, Xdebug branch coverage, PHPCS/WPCS, PHPStan, Vitest, Playwright, axe, k6 |

## Domain model (initial logical ERD)

```mermaid
erDiagram
    LOCATION ||--o{ RESOURCE : hosts
    PROVIDER ||--o{ AVAILABILITY : defines
    CUSTOMER ||--o{ BOOKING : requests
    RESOURCE ||--o{ BOOKING : reserves
    BOOKING ||--o{ PAYMENT : records
    BOOKING ||--o{ CHANGE_EVENT : tracks
```

Use WordPress post types, taxonomy and metadata for editorial entities. Use custom InnoDB tables, transactions, constraints and atomic updates for high-integrity, concurrent records when needed. Define ownership, capabilities, data retention, foreign/key constraints, cache invalidation, idempotency and safe migration/backfill. Keep role checks close to every mutation and read query. Use core APIs and extension hooks; keep third-party distributions and install artifacts outside Git.

## Planned repository layout

```text
wp-content/themes/slotsheaf/   Custom theme or child theme
wp-content/plugins/slotsheaf-core/   Custom domain plugin and widgets
config/   Local and test configuration templates
infra/    Docker Compose and supporting service config
tests/    PHP and JavaScript unit, integration, E2E, load, security tests
docs/     Architecture, roadmap, security, UX and wiki source
```
