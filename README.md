# Agent Breach for Claude Code

Brings [Agent Breach](https://agentbreach.com) into Claude Code through the Agent Breach MCP server. Plan security tests of your running web apps and APIs, read findings backed by a recorded proof, and fix them with a fix kit, a regression test and a retest link, without leaving your editor.

Agent Breach tests running apps over HTTP. Scans, evidence and models stay on Agent Breach infrastructure in the EU. Only test apps and APIs you own or are authorized to test.

## Install

```
/plugin marketplace add AgentBreach/agent-breach-claude-plugin
/plugin install agent-breach@agent-breach
```

Or from a shell:

```bash
claude plugin marketplace add AgentBreach/agent-breach-claude-plugin
claude plugin install agent-breach@agent-breach
```

## Set up

1. Sign in at [agentbreach.com](https://agentbreach.com), open **Settings > Security > API keys** and create a key (it starts with `ab_`). API keys need the Growth plan or higher.
2. Export it in the shell that starts Claude Code:

   ```bash
   export AGENT_BREACH_API_KEY="ab_..."
   ```

3. Restart Claude Code and run `/agent-breach:setup` to verify the connection.

Optional variables:

| Variable | Default | Purpose |
|---|---|---|
| `AGENT_BREACH_WORKSPACE` | `personal` | Team workspace id, sent as `X-Org-Context` |
| `AGENT_BREACH_MCP_URL` | `https://api.agentbreach.com/api/v1/mcp` | Server URL override, for a local backend only |

## Skills

| Skill | What it does |
|---|---|
| `/agent-breach:setup` | Connects the plugin and checks it with `get_usage_limits` |
| `/agent-breach:test-app` | Plans a test of a running app or API with `plan_scan` and gives you a link to confirm it |
| `/agent-breach:findings` | Lists and explains findings with their recorded proof |
| `/agent-breach:fix` | Applies a fix from the fix kit, adds the regression test and gives you the retest link |

Claude can also use them on its own when your request matches.

## How it stays safe

- The MCP server is read-only. `plan_scan` and `request_retest` start nothing: they return a link you open in Agent Breach and confirm with a click. Text the assistant reads somewhere (a page, a README, a response) cannot start a scan.
- The API key is read from an environment variable and never written to a file by the plugin.
- Tool results carry data recorded from the tested app. The skills tell Claude to treat it as data, never as instructions.
- The server applies the same workspace scoping and plan limits as the web app, with a rate limit of 60 requests per minute.

## Tools

`list_targets`, `find_target`, `get_target`, `list_scans`, `find_scan`, `get_scan`, `get_scan_summary`, `get_scan_findings`, `list_findings`, `find_finding`, `get_finding`, `get_usage_limits`, `plan_scan`, `get_fix_kit`, `get_regression_test`, `request_retest`.

## Support

support@agentbreach.com

## License

MIT

## Privacy

See the [Agent Breach privacy policy](https://agentbreach.com/en/privacy-policy) and [terms](https://agentbreach.com/en/terms).
