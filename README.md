# Manor plugin for Claude Code and Codex

Build, version, test and deliver Manor Workspaces for your customers from your
coding agent. The plugin connects the agent to Manor's hosted MCP endpoint and
adds Workspace skills:

| Skill | Use it to |
| --- | --- |
| `build-workspace` | Turn a customer brief into services, agents, workflows, skills, Knowledge, goals and rules on a live Workspace, then test it. |
| `blueprint-as-code` | Keep the Workspace's Blueprint in git: export, validate, prove a round trip with a simulated install, diff, release. |
| `deliver-workspace` | Promote a simulation Workspace to live or deliver a trial copy to a client. |


The plugin connects to Manor over OAuth. It requests Workspace access
(`mcp`) by default. Check the account and permissions before authorizing.

You sign in with your Manor account in the browser the first time a tool runs.
The agent then acts as you, with your role in your current team: it can only do
what you can do in Manor.
