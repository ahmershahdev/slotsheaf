# Contributing

1. Read README.md, the roadmap and the security, architecture and quality documents.
2. Choose an open issue from the applicable milestone. Clarify acceptance criteria in the issue and use a focused branch from main.
3. Keep domain behavior, contracts, migrations, access checks, tests and documentation together. Follow the project's established formatting and linting.
4. Run local tests and linters, branch coverage gates, relevant Playwright flows and Docker smoke tests. For plugin, theme and template changes verify clean activation, upgrade and portability. Use GPL-2.0-or-later for first-party WordPress-derived code; preserve dependency and media licenses.
5. Submit a pull request linking the issue with scope, verification commands/results, risks, screenshots for UI and migration/rollback notes. Preserve accessibility, data integrity and security requirements.
6. Address review findings, add regression tests for defects, and update documentation before merge.

Never commit secrets, personal data, actual credentials, production data or unlicensed assets. Use synthetic/authorized examples. Report vulnerabilities privately as described in SECURITY.md.
