# Blocker & Dependency Radar for Jira

**Read-only, zero-egress Atlassian Forge app** that surfaces active blockers, 2-hop transitive dependency chains, circular links, aging blocker owners, and cross-project risks across Jira Cloud.

## Key Features

- **Project Page — Dependency Radar**
  - **0–100 Dependency Health Score** summarizing active risk across open issues.
  - **Active Blocker Queue** ranked by severity (`critical` when holding up *In Progress* work or stale cross-project blockers), showing owner, age in days, blocked status, and remote project key.
  - **Blocker Owners Leaderboard** showing which assignees hold up the most downstream tickets.
  - **Cross-Project Risk Breakdown** and **Circular Link Cycle Warnings**.
  - **1-Click CSV Export** with RFC-4180 escaping and spreadsheet formula neutralization.
- **Issue Panel — Upstream, 2-Hop Chains & Downstream Impact**
  - Direct upstream blockers (`blocks` / `is blocked by` / `depends on` / `requires` / `precedes`).
  - **2-hop transitive blocker chains** (e.g. `APP-1 → APP-2 → INFRA-5`).
  - Downstream issues waiting on the current ticket, plus cycle warnings.
- **Dashboard Gadget — Live Blocker Widget**
  - Configurable by **Project Key** or **Custom JQL**, stale threshold (`3d` / `7d` / `14d` / `30d`), and max row count.

## Runs on Atlassian — Zero External Egress

Built 100% on **Atlassian Forge UI Kit 2** (`nodejs22.x`, `render: native`) with:
- **Zero external servers or outbound network permissions**
- **Least-privilege read-only Jira scopes**: `read:jira-work`, `read:jira-user`, and `storage:app`
- **Permission-safe reads** via `api.asUser()` — users only see issues they already have permission to browse

## Documentation & Policies

- [Privacy Policy](./PRIVACY.md)
- [Security & Permissions](./SECURITY.md)
- [End User License Agreement (EULA)](./EULA.md)

## Support

Please report bugs or feature requests via [GitHub Issues](https://github.com/surjasarker/jira-blocker-radar-docs/issues).

Published by **Flare Gem**.
