---
layout: default
title: A little more room for your data.
---

## Sample SDK release tracker

All entries below are fictional examples. On smaller screens, scroll the table sideways to see every column.

| Service | Package | Version | API version | Channel | Status | Validation | Next action | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Compute | azure-mgmt-demo-compute | 3.2.0 | 2026-09-01 | Stable | Ready | Passed | Publish package | Demonstrates a release that has completed all required checks. |
| Storage | azure-mgmt-demo-storage | 2.0.0b1 | 2026-10-01-preview | Preview | In review | Passed | Review changelog | Preview release with new sample storage configuration options. |
| Network | azure-mgmt-demo-network | 5.1.0 | 2026-08-01 | Stable | Building | Running | Wait for validation | A longer note stays readable without squeezing the entire report into a narrow column. |
| Key Vault | azure-mgmt-demo-keyvault | 1.4.0 | 2026-07-01 | Stable | Ready | Passed | Publish package | Sample maintenance release with documentation improvements. |
| Monitor | azure-mgmt-demo-monitor | 4.0.0b2 | 2026-11-01-preview | Preview | Blocked | Failed | Investigate sample failure | Fictional blocked item to demonstrate filtering by status. |
| Container Service | azure-mgmt-demo-containerservice | 6.0.0 | 2026-09-01 | Stable | In review | Passed | Approve release notes | Sample major release requiring a final review. |
| App Service | azure-mgmt-demo-web | 2.3.0 | 2026-08-01 | Stable | Ready | Passed | Publish package | Try typing "ready" in the search box to narrow the report. |
| Data Factory | azure-mgmt-demo-datafactory | 1.1.0b1 | 2026-10-01-preview | Preview | Building | Running | Wait for validation | Try typing "preview" to show only preview releases. |
| Event Hubs | azure-mgmt-demo-eventhub | 3.0.1 | 2026-06-01 | Stable | Published | Passed | No action | Example of a completed release that remains in the historical report. |
| Service Bus | azure-mgmt-demo-servicebus | 2.2.0 | 2026-07-01 | Stable | In review | Passed | Review examples | Sample release with updated usage examples and API documentation. |
| SQL | azure-mgmt-demo-sql | 7.0.0b1 | 2026-11-01-preview | Preview | Blocked | Failed | Review compatibility | This example has enough columns to demonstrate a genuinely wide table. |
| Resources | azure-mgmt-demo-resource | 4.5.0 | 2026-09-01 | Stable | Published | Passed | No action | The Markdown source is also available directly for agent processing. |

## Try editing this page

1. Click **Edit table on GitHub** at the top and sign in if prompted.
2. Change a cell in the Markdown table, or add a new row.
3. Click **Commit changes** and save to `main`.
4. Wait for the Pages deployment to finish, then refresh this page.

The layout lives in `_layouts/default.html`. Everyday table updates only require editing `index.md`; you do not need to touch HTML.

## Why agents can read it

The complete table is included in the published HTML. JavaScript only adds the optional filter, so fetching the page without running scripts still returns all rows. Agents can also read the Markdown directly using the **Raw source for agents** link.
