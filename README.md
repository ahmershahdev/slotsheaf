# SlotSheaf

**Multi-location appointment and reservation platform**

A PHP-first WordPress application with a custom theme, Gutenberg blocks and a domain plugin. Use WordPress APIs, REST endpoints and custom InnoDB tables for transactional invariants where necessary.

> Status: repository foundation and planned development. Features, verification targets and diagrams describe intended scope; implementation and measured evidence are tracked by milestones.

## Product scope

- **Service catalog and availability** — Locations, resources and working schedules. Availability and search interface.
- **Reservation and payment workflow** — Hold, confirm and reschedule reservations. Deposits and refund lifecycle.
- **Communication and customer portal** — Customer account and booking history. Reminders and notifications.
- **Staff and business operations** — Staff scheduling and exceptions. Reporting and service configuration.
- **Workflow automation and integration** — Waitlist and capacity automation. Calendar interoperability.

## Intended users

Customer, provider, location manager, scheduler, finance operator, support agent, administrator.

## Development roadmap

| Milestone | Scope |
| --- | --- |
| [M1](https://github.com/ahmershahdev/slotsheaf/milestones) | Product research, architecture and repository foundation |
| [M2](https://github.com/ahmershahdev/slotsheaf/milestones) | Identity, permissions and security foundation |
| [M3](https://github.com/ahmershahdev/slotsheaf/milestones) | Service catalog and availability |
| [M4](https://github.com/ahmershahdev/slotsheaf/milestones) | Reservation and payment workflow |
| [M5](https://github.com/ahmershahdev/slotsheaf/milestones) | Communication and customer portal |
| [M6](https://github.com/ahmershahdev/slotsheaf/milestones) | Staff and business operations |
| [M7](https://github.com/ahmershahdev/slotsheaf/milestones) | Workflow automation and integration |
| [M8](https://github.com/ahmershahdev/slotsheaf/milestones) | Security hardening, UX, SEO and reliability |
| [M9](https://github.com/ahmershahdev/slotsheaf/milestones) | Complete verification, multi-user stress and defect repair |
| [M10](https://github.com/ahmershahdev/slotsheaf/milestones) | Final readiness, documentation and project showcase |

See the [detailed roadmap](docs/ROADMAP.md) and [GitHub milestones](https://github.com/ahmershahdev/slotsheaf/milestones).

## Engineering documentation

- [Architecture and proposed ERD](docs/ARCHITECTURE.md)
- [Original design, SEO and performance](docs/DESIGN.md)
- [Security engineering and threat model](docs/SECURITY-ENGINEERING.md)
- [Testing and 5–10-user scenario plan](docs/QUALITY.md)
- [GitHub wiki](https://github.com/ahmershahdev/slotsheaf/wiki) · [Wiki publication source](docs/wiki/README.md)

## Development and demonstration

M1 establishes the reproducible Docker Compose stack with pinned versions, seeded example content and initial automated checks. M10 publishes verified clean-clone instructions, actual logo, architecture, ERD, technical stack, aligned screenshot grid and test evidence. Local demonstrations are required; external hosting is optional. Free PHP/MySQL hosting can be evaluated for small portfolio demos. Stress tests run on isolated local Docker infrastructure.

## Contributing and license

[Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security policy](SECURITY.md) · [GPL-2.0-or-later](LICENSE)
