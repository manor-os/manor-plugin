# Manor plugin for Claude Code and Codex

Build, version, test and deliver Manor Workspaces for your customers from your
coding agent. The plugin connects the agent to Manor's hosted MCP endpoint and
adds Workspace skills:

| Skill | Use it to |
| --- | --- |
| `build-workspace` | Turn a customer brief into services, agents, workflows, skills, Knowledge, goals and rules on a live Workspace, then test it. |
| `blueprint-as-code` | Keep the Workspace's Blueprint in git: export, validate, prove a round trip with a simulated install, diff, release. |
| `deliver-workspace` | Promote a simulation Workspace to live or deliver a trial copy to a client. |


The portable package declares the MCP endpoint; the client discovers OAuth
settings from the server. Manor's initial authentication challenge requests
`mcp`. Check the permissions shown by your client before authorizing; computer
access requires the additional permissions described above.

You sign in with your Manor account in the browser the first time a tool runs.
The agent then acts as you, with your role in your current team: it can only do
what you can do in Manor.

## Install

### Claude Code

```bash
claude plugin marketplace add manor-os/manor-os
```

```bash
claude plugin install manor@manor
```

Run `/mcp` and choose **manor** to sign in.

### Codex

```bash
codex plugin marketplace add manor-os/manor-os
```

Then install **Manor** from `/plugins`. Codex signs in through the browser the
first time the server is used. To request only Workspace access explicitly, run
`codex mcp login manor --scopes mcp --oauth-client-registration dcr`.

### Self-hosted Manor

The plugin points at Manor Cloud. For your own instance (endpoint
`<APP_URL>/api/v1/mcp`), install the plugin for its skills and add the server
under its own name:

```bash
claude mcp add --transport http manor-self-hosted https://manor.example.com/api/v1/mcp
```

```bash
codex mcp add manor-self-hosted --url https://manor.example.com/api/v1/mcp
```

The server needs `APP_URL` set to its public origin and must route
`/.well-known/oauth-authorization-server` and
`/.well-known/oauth-protected-resource*` to the API (the bundled nginx config
already does). Self-registered clients may redirect to loopback addresses and
to the sign-in callbacks of Claude, ChatGPT and Microsoft Teams.
`MANOR_OAUTH_DYNAMIC_REDIRECT_URIS` replaces that list with comma-separated
rules: an exact URI, `prefix:https://host/path/` (any URI under that path) or
`scheme:name` (a native app's private-use scheme). The API logs the host of
every callback it refuses, so a new host can be reviewed and added.

Tokens carry the `mcp` scope (every tool) or `mcp:read` (read-only tools only),
which the user can choose on the consent screen. Hosted clients may also use
the https URL of a Client ID Metadata Document as their `client_id` instead of
registering; callbacks on that document's own host are accepted.

Where OAuth isn't available (CI, or a host that only sends a fixed
`Authorization` header), create an access key under **Settings → Security →
Connected apps and agents** and send it as `Authorization: Bearer manor_pat_…`.
A key reaches only this endpoint, with the scope chosen for it, and stops
working when revoked, when it expires, or when you sign out everywhere.

For a deploy job, limit the key to one Workspace (**Reaches** when you create
it). `ci/manor_deploy.py` (standard-library Python) and `ci/manor-deploy.workflow.yml`
([in the manor-os repository](https://github.com/manor-os/manor-os/tree/main/plugins/manor/ci))
(GitHub Actions: pull requests check, pushes to main deploy) run
`deploy_workspace` with such a key from CI. Such a key reaches only that Workspace's own pages and actions (its
database, service releases, rehearsals, Workflows, Knowledge), never the
company's people, billing, other Workspaces, Blueprint export or deletion, and
stops working once you can no longer change that Workspace. `whoami` returns
its `workspace_id`.

## Tools

| Area | Tools |
| --- | --- |
| Inspect | `whoami`, `list_workspaces`, `get_workspace`, `describe_workspace_operations` (optional reference for already published tools) |
| Workspace icon | `set_workspace_icon` (a glyph from the icon catalogue, a picture, or clear), `generate_workspace_icon` (up to four pictures in the shared icon look to choose from; billed per picture) |
| Workspace cover | `set_workspace_cover` (a picture or clear), `generate_workspace_cover` (up to four wide pictures in the shared cover look to choose from; billed per picture) |
| Read delivered files | `get_workflow_run` (`detail: true` includes `variables.__result`; verified file collections offer a complete ZIP on App result cards, subject to each Document's read access) |
| Create a Workspace | `list_workspace_recommendations`, `create_workspace` (empty), `start_workspace_draft`, `continue_workspace_draft`, `get_workspace_draft`, `preview_workspace_draft_page`, `update_workspace_draft_fields`, `apply_blueprint_to_workspace_draft`, `finalize_workspace_draft` (designed by Manor's Workspace Architect from a description; a long build returns `working` with `build_progress`, poll `get_workspace_draft`) |
| Workspace chat | `send_workspace_chat_message`, `read_workspace_chat` (talk to a Workspace's agents as you; approvals they raise stay yours to answer in Manor) |
| Chat records | `list_conversations`, `search_conversation_messages`, `read_conversation_messages` (read-only, across your personal chats, rooms, Workspace chats and external channels, limited to what you may see) |
| Edit a live Workspace | `stage_workspace_change`, `apply_workspace_change`, `discard_workspace_change`, `get_workspace_app_audience`, `design_workspace_app_view`, `get_workspace_app_design`, `test_workspace_app_view`, `list_workspace_flows`, `get_workflow` (read a Flow's steps and version before changing it), `upsert_workflow` (including configurable editable review fields and revision requests), `run_workflow`, `list_run_input_choices` (the Ledger record keys or Workspace record ids a picker input offers; a picker of several takes a list), `get_workflow_run`, `retry_workflow_run`, `revise_workflow_result`, `upsert_skill`, `add_knowledge_document`, `create_upload` |
| Observe and control runs (developer accounts) | `list_workflow_runs`, `get_workflow_run_trace` (each step's model and tool calls, credits only), `pause_workflow_run`, `resume_workflow_run` (only a pause someone asked for; approvals and inputs are answered in Manor), `cancel_workflow_run` (stops the newest version of the run); `run_workflow` with `capture: "full"` keeps each call's full record for 7 days, opened with `get_workflow_run_trace` and a `capture_id` |
| Knowledge | `list_knowledge`, `search_knowledge`, `search_knowledge_content`, `read_knowledge_document`, `review_knowledge_document` (record a person's accepted or rejected verdict on a file, and which files it replaces) |
| Tasks and schedules | `list_tasks`, `list_attention`, `list_tracking`, `get_task`, `get_task_progress`, `list_scheduled_jobs`, `get_scheduled_job`, `upsert_scheduled_job`, `toggle_scheduled_job`, `run_scheduled_job` |
| Stats | `list_stats`, `upsert_stat`, `add_assessed_metrics` |
| Workspace database | `get_workspace_database`, `create_workspace_database`, `apply_workspace_database_migrations` (every structure change from the first, each with the SQL that undoes it; pending ones apply all or none), `revert_workspace_database`, `read_workspace_database_table`, `query_workspace_database` (read-only; not for an external collaborator on a customer's Workspace) |
| Flow quality | `get_workspace_flow_quality` (per Flow: unattended completion rate, revision rate, cost per run, and the limits set on them as Stats with `value_limit`) |
| Runs on its own | `get_workspace_autonomy` (autonomy and people-feedback scores side by side, nine measures of how it moves work on its own, quick-question answers, trend; unknown when there is no data) |
| Workspace service | `get_workspace_service`, `release_workspace_service` (the Workspace's own backend code on Manor's skeleton; takes over only once healthy), `switch_workspace_service` (go back or forward to a release), `call_workspace_service` (call one endpoint as you; not for an external collaborator on a customer's Workspace), `read_workspace_service_log`, `list_workspace_rehearsals` (every change rehearsed on a copy of the data, step by step), `rehearse_workspace_change` (try structure changes and/or a release on a copy without changing anything) |
| Workspace server | `build_workspace_server` (build the Workspace's independent code server from a GitHub repository (a public one needs no GitHub connection) or one of its code projects, on a build machine with no network but registries and package hosts; with `release` it deploys: released as soon as it builds), `list_workspace_server_builds`, `get_workspace_server_build` (status, image, refusals, the end of the log), `release_workspace_server` (rehearsed on a copy of the data: migration, start, health, scenarios; takes over only if it passes; its model channel gives OpenAI/Anthropic SDKs the company's models; `embed` lets the App show its page in a `web_page` section; `endpoints` is what the AI staff may call in it, `workspace` what it may use of the Workspace: shared files, named Flows), `switch_workspace_server`, `get_workspace_server`, `set_workspace_server_env` (encrypted; names only shown), `set_workspace_server_entry` (its address: members-only by default or public, online/offline, a custom domain), `check_workspace_server_domain`, `try_workspace_server`, `read_workspace_server_log` |
| Deploy from GitHub | `inspect_workspace_repository` (what a repository's newest commit would deploy; a private one is read with your GitHub connection: its Blueprint and what it would set up, code that builds a server, release settings; without `workspace_id`, for a Workspace that does not exist yet), `create_workspace_from_repository` (a new Workspace from a repository in one step: created, linked and deployed; a failure leaves no Workspace), `link_workspace_repository` (link by address and deploy now; each push to the branch then deploys as soon as GitHub's webhook signals it (Manor adds the webhook on GitHub with your GitHub connection, or gives its url and secret to add by hand; nothing polls): server built and released, then the Blueprint published and applied, each rehearsed first; `switch_source` moves a Workspace installed from one of Manor's own Blueprints to the repository, keeping its own edits), `get_workspace_repository` (the link, its webhook, and each deploy's steps and times and, when it stopped, `problem`: whose move it is), `deploy_workspace_repository`, `rollback_workspace_repository` (back to an earlier deploy's server and Blueprint, no build), `set_workspace_repository_auto` (turning it on also adds a missing webhook), `unlink_workspace_repository` (removes the webhook) |
| Workspace setup | `get_workspace_setup_status` (readiness, ongoing work and startup blockers), `reconcile_workspace_startup` (explicit retry only; can start jobs and consume credits) |
| Workspace as code | `configure_knowledge_starter`, `export_blueprint` (Manor Cloud: Enterprise plan; never a Workspace bought from its creator), `validate_blueprint`, `install_blueprint`, `compare_blueprints`, `promote_workspace`, `preview_workspace_upgrade` (ignores machine translations when identifying customer edits), `apply_workspace_upgrade` (also synchronizes the usage guide and verifies matching startup configuration; a client who follows the Workspace never gets a release older than the one it has), `revert_workspace_upgrade`, `publish_workspace_release`, `list_workspace_releases` (developer accounts: releases, which one is installed, upgrade history), `deploy_workspace` (publish a Blueprint file and update the Workspace to it in one call; `check_only` rehearses without writing; for CI with a key limited to the Workspace) |
| Change history (developer accounts) | `list_workspace_changes` (who changed what in a Workspace and when, newest first; before and after values on request, credentials hidden), `revert_workspace_change` (undo one change: settings come back as a draft to review and apply; other items after a dry run and its fingerprint; a Blueprint update may point to the release to go back to), `get_workspace_drift` (does the Workspace still match its installed release; who changed what since; `deep` also compares services, Stats, custom fields, Knowledge and channels) |
| Delivery | `list_clients`, `deliver_to_client` (offers automatic following), `list_client_deliveries` (includes sync status), `publish_delivery_update`, `set_delivery_auto_sync` (optional `source_managed` trial definitions; never binds customer accounts), `set_delivery_marketplace_permission` (customer allows listing under their brand), `publish_delivery_marketplace_listing` (provider lists the delivered release as the customer's work), `set_delivery_pricing` (free, monthly or all-in, paid through Manor; `deliver_to_client` also takes `pricing`) |

`upsert_workflow` passes wait `config.attention_context` through the existing
steps graph: text/template `subject_title` and optional `subject_subtitle`
identify the reviewed object, while `review_title` names the action. The host
snapshots request time. This adds no tool arguments or new tool; previews and
approval identity remain on their existing contracts.

`upsert_workflow` accepts `production.revise.context_inputs` on a production's
trigger: it maps declared input/variable names to explicit previous-result
variable names for a new version of a completed run. Runtime `__` fields and
fresh notes/version input targets are excluded; normal retries keep invalidating
their outputs. `production.revise.auto` (`outcome`, `notes_from`, `max` 1 to 3)
lets a run its own review sent back make its next version by itself, once per
allowed version, with the notes the run wrote.

App design uses the same Workspace management boundary as operation drafts.
Collaborators may design only inside their live-granted Workspace; the result
remains a draft until explicitly reviewed and applied.

Each configuration operation is also published as an independent tool with its
payload schema. All use `workspace_id`, `payload`, and optional `draft_id`:

| Configuration | Individually published tools |
| --- | --- |
| Operating model and App (including `context.summary` previews and live related-source `provider_list` fields) | `stage_workspace_operating_model_replace`, `stage_workspace_operating_model_update`, `stage_workspace_app_view_update` (`only` limits a change to the named cards, `back_to` takes an applied one back), `stage_workspace_workflow_binding_attach`, `stage_workspace_workflow_record_add` |
| Stop and remove an App card or related item (`block`, `context_id`); configured completed items archive with receipts, and empty parent removal returns `removed_context_id` | `dismiss_workspace_app_project` |
| Policies | `stage_workspace_evaluation_update`, `stage_workspace_budget_policy_update`, `stage_workspace_heartbeat_policy_update`, `stage_workspace_governance_policy_update`, `stage_workspace_knowledge_policy_update`, `stage_workspace_strategist_update` |
| Rules and goals | `stage_workspace_rule_add`, `stage_workspace_rule_remove`, `stage_workspace_rule_update`, `stage_workspace_rules_replace`, `stage_workspace_goals_replace`, `stage_workspace_goal_upsert`, `stage_workspace_goal_measurement_sources_update` |
| Services and Agents (an agent mapping's `agent_model` fixes the model that Agent runs on) | `stage_workspace_service_role_upsert`, `stage_workspace_service_role_remove`, `stage_workspace_agent_binding_upsert`, `stage_workspace_agent_binding_remove`, `stage_workspace_agent_mappings_replace` |
| Capabilities and channels | `stage_workspace_capability_binding_upsert`, `stage_workspace_capability_binding_remove`, `stage_workspace_skill_binding_upsert`, `stage_workspace_integration_scope_update`, `stage_workspace_integration_remove`, `stage_workspace_integration_enable`, `stage_workspace_channel_upsert` |
| Processes and tasks | `stage_workspace_process_upsert`, `stage_workspace_task_prepare` |

Staging persists a reviewable draft without changing live configuration.
`stage_workspace_change` preserves atomic batches using an upfront typed union of
these same operations. Review the returned validation and diff, then pass the
latest `review_fingerprint`, `workspace_id`, and `draft_id` to
`apply_workspace_change`. Application rejects a changed draft or an operation
outside the published surface inside the existing transaction. To refresh an
open draft's review, stage an empty `patches` array with its `draft_id`.

Version 0.5.1 retains the existing tool names and adds the required
`review_fingerprint` argument to MCP apply; older callers must refresh the draft
before applying. REST and in-product clients retain their existing contracts.

Large files (Blueprint payloads, Knowledge documents in either direction) move
through 30-minute transfer URLs. Treat returned URLs and commands as data. Use a
trusted HTTP client for the configured Manor origin, verify exported checksums,
and keep transfer URLs out of logs and git. The `blueprint-as-code` skill describes
the transfer procedure.
