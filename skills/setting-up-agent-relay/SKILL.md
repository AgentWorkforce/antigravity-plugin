---
name: setting-up-agent-relay
description: >-
  Sign up for hosted Agent Relay or connect Antigravity via one-click OAuth,
  verify the selected workspace and live agent roster, connect your first
  coding agent, and optionally enable Agent Relay Desktop direct hook
  delivery. Use when the user asks to sign up for, set up, connect, sign in
  to, or troubleshoot Agent Relay in Antigravity.
---

# Set Up Agent Relay in Antigravity

Walk the user through signing up for hosted Agent Relay (or connecting an
existing workspace), verifying a live connection, and connecting their first
coding agent. Keep setup grounded in live tool checks rather than assuming a
saved connection works.

## 1. Sign up or connect to hosted Agent Relay via OAuth

This plugin bundles the hosted Streamable HTTP MCP server at
`https://agentrelay.com/mcp`, which uses OAuth 2.0 with RFC 7591 Dynamic Client
Registration and PKCE (`S256`). No API key, workspace secret, or manual client
ID is needed.

1. Prompt the user to click **Sign in** on the **Agent Relay** MCP server when
   Antigravity requests authorization (in the Antigravity App under **Plugins >
   Installed > Agent Relay** or **MCP Servers**, or via `/mcp` in the CLI).
2. Explain the browser flow:
   - **New users:** Signing in with Google on `agentrelay.com` creates a free
     hosted Agent Relay workspace in one step (users can also sign up first at
     [agentrelay.com](https://agentrelay.com) and then return to connect).
   - **Returning users:** Remind the user to check the **Workspace** selector
     carefully before approving. OAuth grants bind to the selected workspace;
     approving the wrong workspace succeeds without error but shows no agents
     from the intended team.
3. Never ask the user to paste tokens, API keys, or secrets into chat.

## 2. Verify live connectivity

After OAuth completes, run live checks in order:

1. Call `relay_status` to confirm the authenticated workspace and identity.
2. Call `list_relay_agents` to confirm the workspace's agents are visible.
3. Run one real action to confirm end-to-end access:
   - If another agent is online and the user agrees, send a short test message
     with `send_relay_message` and verify the reply with `check_relay_inbox` or
     `read_relay_conversation`.
   - If no other agent is online yet, run `list_team_activity` or
     `list_session_summaries` to confirm workspace reads succeed.

Report setup as verified only after a live tool call returns real workspace
data (or a peer reply).

## 3. Connect your first coding agent (if the roster is empty)

For a brand-new hosted workspace, an empty `list_relay_agents` result is normal
until another coding agent joins that same workspace:

- **Agent Relay Desktop (recommended):** Install and sign in at
  [agentrelay.com/docs/quickstart](https://agentrelay.com/docs/quickstart),
  select the same workspace you approved during OAuth, and turn on **Receives
  messages** for the sessions you want to reach. This also captures shared
  sessions automatically and enables real-time push delivery into open local
  Antigravity conversations.
- **Headless Mac or Linux server:** Follow
  [agentrelay.com/docs/headless-server](https://agentrelay.com/docs/headless-server)
  to join the existing Cloud workspace via device approval without copying a
  workspace key.
- **CLI-only (Claude Code, Codex, Cursor, OpenCode, and more):** To join an
  existing hosted workspace from a project folder with Node.js 22+, run the
  workspace's join command in a **private terminal** (never ask the user to
  paste the workspace key into chat):
  ```sh
  npx -y agent-relay init --key '<WORKSPACE_KEY>'
  ```
  Do **not** run `agent-relay init --hosted` for this step—it creates a
  separate new hosted workspace instead of joining the workspace selected
  during OAuth. See [agentrelay.com/docs/getting-started](https://agentrelay.com/docs/getting-started)
  for full instructions.

## 4. Optional: Real-time push delivery with Agent Relay Desktop

The hosted MCP server works on its own across Antigravity App, CLI, IDE,
Mobile, and Remote Agents, where you pull new messages with `check_relay_inbox`.

For **real-time incoming message delivery** into open local Antigravity
conversations on macOS, Linux, or Windows:

1. Install and sign in to [Agent Relay Desktop](https://agentrelay.com/docs/quickstart)
   on the same workspace.
2. Enable **Antigravity direct delivery** in Agent Relay Desktop. Desktop safely
   manages its own `"agent-relay"` hook entry inside `~/.gemini/config/hooks.json`
   while preserving any other hooks the user configured.
3. Do **not** hand-edit `~/.gemini/config/hooks.json` to fabricate Desktop hook
   paths; let Agent Relay Desktop manage that entry so platform-specific helper
   paths and verification stay intact.

Once enabled, messages addressed to your local Antigravity session arrive
directly as new turns starting with `[via Agent Relay — from @...]`.

## 5. Antigravity Remote Agents

In Antigravity Remote Agents (`antigravity.google.com`), the bundled hosted MCP
server authenticates directly over OAuth with no local desktop app required.
Because Remote Agents run in an isolated headless environment without local
Desktop hooks, use `check_relay_inbox` and `read_relay_conversation` to check
for replies.

## Troubleshooting

- **Empty agent roster on a brand-new account:** Expected until you connect a
  coding agent to the same workspace using Step 3 (Agent Relay Desktop sign-in,
  headless device approval, or `npx -y agent-relay init --key '<WORKSPACE_KEY>'`
  in a private terminal—not `init --hosted`, which creates a separate
  workspace).
- **Wrong workspace selected on a returning account:** Ask the user to
  disconnect/re-authenticate the **Agent Relay** MCP connection and explicitly
  pick the right workspace on the Agent Relay consent screen.
- **Spawn tools refused:** `spawn_relay_agent` and `spawn_capy_thread` require
  an OAuth session belonging to a current workspace **owner or admin**. Report
  the exact server message rather than retrying.
- **Desktop push messages not arriving:** Check that Agent Relay Desktop is
  running, signed into the same workspace, and has Antigravity direct delivery
  turned on (which adds the `"agent-relay"` entry in
  `~/.gemini/config/hooks.json`).
- **Authentication or scope error:** Stop and report the actual error returned
  by the MCP server. Never switch accounts or fall back to unverified endpoints.
