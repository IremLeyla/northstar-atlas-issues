# Northstar Atlas Issues (fictional)

> **All issues in this repository are fictional teaching data.** Northstar Labs, the Atlas project, Acme Freight, and every person named here are invented. Nothing here describes real work, customers, or people.

This repository is the **live, read-only data source** for an educational project: [**ai-agent-project**](https://github.com/IremLeyla/ai-agent-project), a permission-aware internal AI assistant for the fictional company Northstar Labs.

## What it is used for

The assistant reads these issues through the GitHub REST API to answer employee questions such as *"Which Atlas issues are still open?"* and cites each issue by its stable ID (`GH-1`, `GH-2`, …).

It demonstrates:

- **A live connector:** issues are fetched page by page, pull requests are skipped, and errors are handled explicitly.
- **A local fallback:** if GitHub is unreachable, the assistant uses a saved local export and tells the user it is showing saved data, not live data.
- **Label-based access control:** GitHub has no company roles, so the assistant derives them from labels.

| Label | Who can see the issue in the assistant |
| --- | --- |
| *(any issue)* | Engineering and Finance |
| `customer-facing` | Also Customer Success |

People Operations sees no engineering issues.

## Issues

| # | Title | State |
| --- | --- | --- |
| 1 | Prevent duplicate reconciliation events | open |
| 2 | Rehearse Atlas rollback procedure | open |
| 3 | Add invoice reference to support export | closed |
| 4 | Show Atlas migration date in customer portal | open |

Please do not open real issues here: anything added becomes input to the assistant's demo.
