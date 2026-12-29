# Privacy Policy — Blocker & Dependency Radar for Jira

**Effective date:** December 29, 2026  
**Publisher:** Flare Gem

## Summary

Blocker & Dependency Radar runs **exclusively inside Atlassian Forge** (`Runs on Atlassian`). It has **no external servers, no external network permissions, no analytics trackers, and no cookies**.

## Data Accessed

Using the signed-in user's own permissions (`api.asUser()`), the app reads only the fields needed to compute active blocking relationships:

- Issue key, summary, status, status category, priority, issue type, project key, created/updated timestamps
- Issue link types and linked issue references
- Assignee display name (used to display blocker ownership inside Jira)

## Data Storage & Retention

- Computed project scan summaries (up to 60 blockers, 25 owner totals, 25 cross-project rows, and 10 cycle entries) are stored inside your tenant's **Atlassian Forge Key-Value Storage** (`storage:app`).
- Full CSV exports are generated on demand in memory and returned directly to the requesting user's browser — they are not persisted in storage.
- No Jira data ever leaves Atlassian Cloud infrastructure.
- Data resides in your Atlassian site's configured data residency region and is deleted by Atlassian when the app is uninstalled according to Forge lifecycle rules.

## Third-Party Sharing

None. Flare Gem does not transmit, sell, log, or share customer data with any third party.

## Contact

For privacy inquiries, open an issue at [github.com/surjasarker/jira-blocker-radar-docs/issues](https://github.com/surjasarker/jira-blocker-radar-docs/issues).
