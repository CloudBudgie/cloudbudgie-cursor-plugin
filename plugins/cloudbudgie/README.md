# CloudBudgie for Cursor

Connects Cursor to [CloudBudgie](https://www.cloudbudgie.com) so you can ask about cloud cost savings across your AWS accounts, GCP projects and Azure subscriptions while you work on infrastructure code.

By default a connection only reads. Three optional actions are off until an organization admin turns on AI tool actions and you allow actions for your connection; they follow your own CloudBudgie permissions. Nothing changes in your cloud accounts: a pull request waits for your team to review and merge it.

## What you can ask

- "What are my biggest CloudBudgie savings opportunities?"
- "Show the recommended fix for the top EC2 finding."
- "Which Off-Hours schedules failed this week?"
- "Open a pull request for the top EC2 finding." (needs actions and pull requests turned on)

## Tools

| Tool | What it returns |
| --- | --- |
| `list_cloud_accounts` | Connected AWS accounts, GCP projects and Azure subscriptions |
| `list_findings` | Optimization findings ranked by estimated monthly savings |
| `get_finding` | One finding: savings, risk, status, pull request in flight |
| `get_fix` | The configuration change CloudBudgie recommends for a finding |
| `get_savings_summary` | Estimated monthly savings per account |
| `get_savings_history` | Savings from accepted optimizations over time |
| `list_optimizations` | Optimization types evaluated and which are turned off |
| `get_offhours_schedules` | Off-Hours schedules and recent failures |
| `get_automation_status` | Automation policies, paused resources and PR caps |

Optional actions (off by default):

| Tool | What it does |
| --- | --- |
| `ignore_finding` | Ignores a finding, or restores it, as the dashboard's Ignore does |
| `report_fix` | Records that you fixed a finding yourself, with a pull request or commit link; shown as "Fix reported, not yet confirmed" until the next scan |
| `create_pull_request` | Asks CloudBudgie to open an infrastructure-as-code pull request for a finding in your connected GitHub repository; needs pull requests turned on too |

Savings are estimates, not measured billing savings.

## Setup

1. Install the plugin and open Cursor's MCP settings.
2. Select **Connect** on CloudBudgie and sign in with your CloudBudgie account.
3. On the first tool call, approve the connection in the CloudBudgie dashboard using the link the tool returns. A tenant admin must have turned on AI tools under Settings.
4. Optional: to use actions, an admin turns on AI tool actions (and pull requests) under Settings, AI tools, and you select Allow actions for the connection under Settings, My AI connections, in the CloudBudgie dashboard.

You need a CloudBudgie account with at least one connected cloud account.

Docs: https://www.cloudbudgie.com/docs/mcp

## Privacy

See the [CloudBudgie Privacy Policy](https://www.cloudbudgie.com/legal/privacy). Support: support@cloudbudgie.com
