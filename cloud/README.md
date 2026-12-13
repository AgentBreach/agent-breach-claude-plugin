# Agent Breach for Claude

Brings [Agent Breach](https://agentbreach.com) into Claude. Agent Breach tests the running web apps and APIs you are authorized to test and keeps a recorded proof for each confirmed finding. From Claude you can plan a test, read the findings, and fix them with a fix kit, a regression test and a retest link.

This is the directory edition of the plugin. It connects to one remote server and runs nothing on your computer.

## What it connects to

One MCP server: `https://api.agentbreach.com/api/v1/mcp` (Streamable HTTP, hosted in the EU).

- **Sign-in:** OAuth in your browser with your Agent Breach account. You pick the workspace Claude may read and press **Allow**. No key is copied or stored in a file.
- **Read-only:** every tool only reads the workspace you picked. No tool starts a scan, changes a setting or deletes anything. `plan_scan` and `request_retest` return a link; the scan or retest starts only when you open that link in Agent Breach and confirm it.
- **What is sent:** the tool arguments Claude passes, such as the URL of the app you ask to test, a finding id or a search phrase. Your source code and files are not sent.
- **What comes back:** your targets, scans, findings with their recorded proof, fix kits, regression tests and plan limits.
- **Disconnect:** **Settings > Security > Connected apps** in Agent Breach lists the connection and removes it at any time.

The plugin runs no commands, installs no packages, has no hooks and fetches nothing else.

## Set up

1. Install the plugin, then run `/mcp`, pick `plugin:agent-breach:agent-breach` and choose **Authenticate**.
2. Your browser opens Agent Breach. Sign in if needed, pick the workspace and press **Allow**.
3. Run `/agent-breach:setup` to verify the connection.

You need an Agent Breach account. Only test apps and APIs you own or are authorized to test.

## Skills

| Skill | What it does |
|---|---|
| `/agent-breach:setup` | Connects the server and checks it with `get_usage_limits` |
| `/agent-breach:test-app` | Plans a test of a running app or API with `plan_scan` and gives you a link to confirm it |
| `/agent-breach:findings` | Lists and explains findings with their recorded proof |
| `/agent-breach:fix` | Applies a fix from the fix kit, adds the regression test and gives you the retest link |

## Tools

`list_targets`, `find_target`, `get_target`, `list_scans`, `find_scan`, `get_scan`, `get_scan_summary`, `get_scan_findings`, `list_findings`, `find_finding`, `get_finding`, `get_usage_limits`, `plan_scan`, `get_fix_kit`, `get_regression_test`, `request_retest`.

## Local code review

The full edition of this plugin, in the root of this repository, also starts the open-source [absec](https://github.com/AgentBreach/absec) scanner on your machine to review code changes. Install that edition from the repository if you want both.

## Support

support@agentbreach.com · [Docs](https://agentbreach.com/en/docs) · [Privacy policy](https://agentbreach.com/en/privacy-policy) · [Terms](https://agentbreach.com/en/terms)

MIT licensed.
