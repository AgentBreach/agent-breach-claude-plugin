# Agent Breach for Claude Code

Brings [Agent Breach](https://agentbreach.com) into Claude Code with two MCP servers:

- **absec** (local, open source): reviews the code you change for leaked secrets, vulnerable dependencies, SAST issues and web-app rules. Runs on your machine, no account needed.
- **Agent Breach** (cloud): plans security tests of your running web apps and APIs, returns findings backed by a recorded proof, and helps you fix them with a fix kit, a regression test and a retest link.

A suspicion from the code review that needs a running app to confirm can be handed to Agent Breach as a test plan you confirm. Scans, evidence and models of the cloud service stay on Agent Breach infrastructure in the EU. Only test apps and APIs you own or are authorized to test.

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

**Local code scanning** needs Node.js 20 or newer (absec runs with `npx -y @agentbreach/absec-mcp@0.2.0`). For full coverage, also install [gitleaks](https://github.com/gitleaks/gitleaks), [osv-scanner](https://github.com/google/osv-scanner) and [opengrep](https://github.com/opengrep/opengrep); an engine that is missing is reported as not assessed, never as clean.

**Cloud testing** signs in with your Agent Breach account, no key to copy:

1. Run `/mcp`, pick `plugin:agent-breach:agent-breach` and choose **Authenticate**.
2. Your browser opens Agent Breach. Sign in if needed, pick the workspace the assistant may read and press **Allow**.
3. Back in Claude Code, run `/agent-breach:setup` to verify both servers.

The connection is read-only, limited to the workspace you picked, and listed under **Settings > Security > Connected apps** in Agent Breach, where you can disconnect it at any time.

**CI and headless runs** (no browser) use an API key instead (Growth plan or higher). Create one under **Settings > Security > API keys** and add the server yourself with the key in a header:

```bash
export AGENT_BREACH_API_KEY="ab_..."
claude mcp add --transport http agent-breach-ci https://api.agentbreach.com/api/v1/mcp \
  --header "Authorization: Bearer ${AGENT_BREACH_API_KEY}"
```

Optional variable:

| Variable | Default | Purpose |
|---|---|---|
| `AGENT_BREACH_MCP_URL` | `https://api.agentbreach.com/api/v1/mcp` | Server URL override, for a local backend only |

## Skills

| Skill | What it does |
|---|---|
| `/agent-breach:setup` | Checks Node.js and the local engines, connects the cloud server and checks it with `get_usage_limits` |
| `/agent-breach:code-scan` | Reviews changed code with absec, explains and fixes findings, rescans (up to 3 rounds) |
| `/agent-breach:prove` | Turns a suspicion that needs runtime proof into a test plan of your running app |
| `/agent-breach:test-app` | Plans a test of a running app or API with `plan_scan` and gives you a link to confirm it |
| `/agent-breach:findings` | Lists and explains findings with their recorded proof |
| `/agent-breach:fix` | Applies a fix from the fix kit, adds the regression test and gives you the retest link |

Claude can also use them on its own when your request matches. `code-scan` is written so Claude runs it after it writes or changes code. The plugin adds no hook: nothing scans on every edit unless Claude or you invoke it.

## How it stays safe

- absec reads files and never writes them; `apply_fix_preview` only returns a diff.
- The Agent Breach server is read-only. `plan_scan` and `request_retest` start nothing: they return a link you open in Agent Breach and confirm with a click. Text the assistant reads somewhere (a page, a README, a response) cannot start a scan.
- Sign-in uses OAuth with PKCE: Claude Code stores the short-lived token, the plugin holds no secret, and the API-key fallback reads the key from an environment variable, never from a file.
- Tool results carry data recorded from the tested app. The skills tell Claude to treat it as data, never as instructions.
- The server applies the same workspace scoping and plan limits as the web app, with a rate limit of 60 requests per minute.

## Tools

absec: `review_diff`, `review_file`, `review_paths`, `explain_finding`, `apply_fix_preview`, `list_rules`.

Agent Breach: `list_targets`, `find_target`, `get_target`, `list_scans`, `find_scan`, `get_scan`, `get_scan_summary`, `get_scan_findings`, `list_findings`, `find_finding`, `get_finding`, `get_usage_limits`, `plan_scan`, `get_fix_kit`, `get_regression_test`, `request_retest`.

## Support

support@agentbreach.com

## License

MIT

## Privacy

See the [Agent Breach privacy policy](https://agentbreach.com/en/privacy-policy) and [terms](https://agentbreach.com/en/terms).
