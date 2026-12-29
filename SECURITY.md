# Security & Permissions — Blocker & Dependency Radar for Jira

**Publisher:** Flare Gem

## Architecture

- **Platform:** Atlassian Forge (`nodejs22.x`, UI Kit 2 `render: native`)
- **Hosting:** 100% Atlassian-hosted serverless compute & Forge Key-Value Storage (**Runs on Atlassian**)
- **External Egress:** None (`permissions.external` is not declared)
- **Write Permissions:** None (strictly read-only against Jira Cloud APIs)

## Scopes Requested

| Scope | Purpose |
| --- | --- |
| `read:jira-work` | Read issues, statuses, links, and timestamps via Jira REST v3 (`/rest/api/3/search/jql` and `/rest/api/3/issue/{key}`) to compute blocking chains. |
| `read:jira-user` | Read assignee display names so blocker-owner leaderboards and panels show who owns each open blocker. |
| `storage:app` | Store compact per-project scan summaries inside tenant-isolated Forge Key-Value Storage. |

## Authorization & Data Safety

- All Jira REST calls execute with `api.asUser()`, ensuring Jira enforces each viewer's existing Browse Project and Issue Security Level permissions.
- Marketplace licensing is enforced fail-closed in production environments.
- CSV export neutralizes leading spreadsheet formula characters (`=`, `+`, `-`, `@`, tab, CR) and uses RFC-4180 quoting.
- No secrets, API tokens, or external credentials are stored or processed.

## Vulnerability Reporting

Please open an issue at [github.com/surjasarker/jira-blocker-radar-docs/issues](https://github.com/surjasarker/jira-blocker-radar-docs/issues) without posting sensitive tenant data.
