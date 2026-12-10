# Custom AI Harness: Technical Roadmap

This roadmap outlines the strategic upgrades for the `custom-ai-harness` repository. It builds upon our multi-tier local proxy architecture to optimize token consumption, integrate local compression and routing intelligence, and harden execution against local model loops.

The work splits into two parts (see [ADR 0002](docs/adr/0002-orchestrator-is-an-optional-add-on.md)):

* **Core — the Model Layer (Phases 1–4):** Interceptor → Router → Gateway. Stateless, runs on its own, and is useful to any agent pointed at port 3000.
* **Add-on — the Orchestrator:** a separate, higher-level layer for planning, dispatch, and audit. It consumes the Model Layer like any other client; the core never depends on it. Orchestrator work starts after the core phases are finished.

---

# Core: Model Layer

## Phase 1: Architecture Stabilization & Core Routing
* ✅ **Unified Service Interceptor (`server.js`):** Express interceptor on port 3000 with a 50MB body-parser limit to handle massive context windows and repository payloads cleanly.
* ✅ **Dual Route Handling:** Handles both `/chat/completions` and `/v1/chat/completions` to support standard OpenAI-compatible coding extensions and agents.
* ✅ **Claude Code Support (Anthropic `/v1/messages`):** The Interceptor accepts the Anthropic Messages format alongside OpenAI's, so Claude Code runs through the harness with `ANTHROPIC_BASE_URL=http://localhost:3000`. The Gateway translates tool use and streaming for non-Anthropic models; the Interceptor strips unsigned thinking blocks from history (no provider accepts them back) and ignores `<system-reminder>` text when routing.
* ✅ **Size-Aware Free Tier:** Groq's free tier caps every text model at 8K tokens/min (input plus requested output), which no Claude Code request fits under. The Interceptor sends the Router a size estimate; weak requests over 7K tokens go to OpenRouter's free tier instead of failing on Groq first. Groq now serves GPT-OSS 120B, which has the same free limits as the 20B.
* ✅ **Router as a Classifier Service (`router.py`):** RouteLLM's bundled proxy server rejected tool schemas, couldn't carry the Anthropic format, and needed an OpenAI key even for BERT. The Router now only answers "strong or weak?"; the Interceptor sends the request to the Gateway itself. If the Router is down, requests degrade to the free tier instead of failing.
* ✅ **LiteLLM Proxy Tier (Port 4000):** Central fallback chain via `config.yaml`, routing across local wrappers and free-tier APIs.
* **Local Qwen 3 Coder Launch Flags:** Finish hardening `launch-local.sh` for Qwen 3 Coder:
  * ✅ Clamp local context length (`-c 8192`) to prevent VRAM memory crashes.
  * Pass `--chat-template-kwargs '{"preserve_thinking": true}'` to prevent tool calls from stalling inside reasoning blocks.
  * Enforce stop tokens (`<|endoftext|>` ID: `151643` & `<|im_end|>` ID: `151645`) to prevent Fill-In-the-Middle (FIM) autocomplete loops.

## Phase 2: Intelligent Complexity Routing ✅
* ✅ **Local BERT Classifier Integration:** RouteLLM on port 6060 uses the local `bert` router instead of matrix factorization (`mf`), bypassing the need for external embedding API keys (`text-embedding-3-small`).
* ✅ **Three-Part Model Mutation:** Strict `router-bert-[threshold]` model names in `server.js` prevent RouteLLM parser crashes (`ValueError`).
* ✅ **Dynamic Cost Thresholds:** The Interceptor scores only the text typed in the latest user turn (string or text blocks). The system prompt and tool output are never scored, since they mention "test"/"debug"/"design" constantly and pinned nearly every request at the 0.5 default. Turns carrying only tool results keep the routing of the request that started them.
* ✅ **Concurrency Throttling (Gateway):** Per-deployment `max_parallel_requests` in `config.yaml` (CLI wrapper 1 per alias → 2 total, Groq 3, OpenRouter 5). Bursts queue in LiteLLM instead of tripping provider rate limits. This lives in the Gateway rather than the Interceptor because only the Gateway knows which provider a request finally hits. A local Qwen deployment gets a cap of 10 when it is added to the model list.
* ✅ **Context Anchor (within one request):** A tool result identical to an earlier one in the same request (a re-read file, a re-run command) is replaced with a pointer to the first copy's tool ID. The first copy is always kept, so earlier messages never change and provider prompt caches stay valid. Results under 500 chars, images, and anything the user typed are left alone.
  * Anchoring across requests or model handoffs needs memory the stateless core doesn't have; that part moves to the Orchestrator add-on as **Cross-Session Context Handoff**.

## Phase 3: Zero-Cost Token & Context Compression
* ✅ **Caveman Output Compression:** The Interceptor injects the `CAVEMAN_PROMPT` system instruction (`"Be terse. Do not restate context. Do not use preamble text."`) to slash expensive output tokens by ~65%.
* ✅ **Headroom Compression (in the Interceptor):** Tool outputs are cleaned of noise and truncated from the middle past 4,000 chars, keeping the tail where errors usually land.
  * **Headroom MCP Server:** Optionally wire Headroom as an MCP server to intercept tool outputs at the agent, dropping code search token overhead by up to 92%.
* ✅ **Standing Context Trimming:** `caveman-compress` trims standing workspace memory files (`CLAUDE.md`, `GLOSSARY.md`, `.qwen/settings.json`) to minimize foundational overhead before execution.

## Phase 4: Local Model Resilience & Lifecycle Management ✅
* ✅ **Local Engine Hardening (`llama.cpp` / vLLM):** Anti-looping parameters for local models (such as Qwen 3 Coder and Gemma 4) using explicit context limits (`-c 8192`), layer offloading (`-ngl`), and reasoning budget controls (`--reasoning-budget 2048`).
* ✅ **Non-Breaking Space Validation:** `validate-config.js` enforces valid UTF-8 spacing across configuration directories to prevent silent JSON parser crashes in VS Code extensions.
* ✅ **Automated Deprecation Fallbacks:** LiteLLM fallback chains substitute deprecated models (such as legacy Llama variants) with active free-tier workhorses like OpenAI GPT-OSS 120B.

## Ideas for Later
* ✅ **Free VPS Hosting (Docker):** `docker compose up -d --build` runs the Interceptor, Router and Gateway as containers on a server; README "Run it on a server" walks through Oracle Cloud Always Free with Tailscale. About 450 MB of memory with the `systemone` Router, so 1 GB free tiers fit too; the RouteLLM BERT Router is a build option (`ROUTER_BACKENDS=routellm`, ~2 GB more). The local engine and Ollama don't run there, so strong requests use OpenRouter fallbacks.
  * ✅ **Access control:** `HARNESS_PASSWORD` locks every page and API (browser login box, or the agent's API key), and the Docker setup won't start without it.
  * ✅ **Task runner as a container (`COMPOSE_PROFILES=runs`):** `docker/runner.Dockerfile` runs the runner beside the Interceptor, reached as `http://runner:3100` with a shared `RUNNER_TOKEN`; run records and branches stay in `./runs` and `./repos`. Agents work in an E2B cloud sandbox (`RUNNER_SANDBOX=e2b`), so the image needs no language toolchains and agent commands never run in a container that has the host's folders mounted.

---

# Runner: Cloud Sandboxes (E2B) ✅

Agent runs can work in a Linux VM from [E2B](https://e2b.dev) instead of a worktree on this machine, so `run_command` and the file tools never touch the host. Set `RUNNER_SANDBOX=e2b` and `E2B_API_KEY` in `.env`; nothing else changes for workflows, tools, the command guard, approvals or the Runs page.

* ✅ **`E2BSandbox` behind the `LocalSandbox` interface:** `runner/sandbox.js` exports both with the same methods (`resolve`, `readFile`, `writeFile`, `listDir`, `exec`, `git`, `commit`, `diffStat`, `diff`, `sync`, `destroy`), and `createSandbox`/`attachSandbox` pick one, so `runs.js`, `tools.js` and `swarm.js` never know which they got. The e2b module is required lazily, so a local setup needs no key and no network.
* ✅ **Branch in and out as a git bundle:** the base commit is packed here and written into a fresh sandbox (`E2B_TEMPLATE`, default `base`), which checks it out on its own `harness/<id>` branch in `E2B_WORKDIR`; at the end everything is committed, packed back and fetched into the local repo, so `git diff`, **Continue**, **Retry** and pushing all work as with a local run. A base that is not a branch tip packs with its full history; a carried-on branch sends only the commits made since the base.
* ✅ **Swarm support:** each worker's branch is handed *to* the swarm's sandbox before the merge, and the swarm's merged branch is handed back after.
* ✅ **Billing stops with the run:** the sandbox is killed when the run ends and when a restart finds a run that was in progress; `destroyById` covers one whose process died. `E2B_API_KEY` is never passed into the commands the agent runs (the trimmed env allowlist applies here too).
* ✅ **Tests:** `test/e2bSandbox.test.js` covers the start point, the handed-back branch, an unchanged run, exit codes and timeouts, workspace bounds, a swarm merge, `createSandbox`'s choice and error, and a non-tip base, with a stand-in for `e2b` so it needs neither network nor key.
* **Not done:** no real-key smoke test yet (mocked only), and `E2B_WORKDIR`/template choice is per-runner, not per-run.
* ✅ **Terminal panel on the Agents page (formerly Runs):** xterm.js (vendored in `ui/vendor/xterm/`) replays a run's commands and output as the page refreshes. **Not done:** an interactive shell in the sandbox, and streaming output while a long command is still running (it appears when the command ends).

---

# Add-on: Orchestrator

Optional, higher-level operation built on top of the Model Layer. State lives on GitHub issues ([ADR 0001](docs/adr/0001-tracker-is-the-orchestrators-only-state.md)).

* **Multi-Session Orchestration (`/wayfinder`):** Claude Code command maps project destinations, records "fog of war" domain questions, and drafts a topologically ordered JSON ticket matrix. The draft is review-only; GitHub issue creation and dispatch remain future work.
* **Interactive State Interrogation (`/grill-me` & `/grill-with-docs` via Claude Opus 5):** Run multi-round interview sessions on architectural decision tickets to update domain models, `CONTEXT.md`, and Architectural Decision Records (ADRs) prior to writing code. Grilling is HITL and happens in the human's own session.
  * **Voice Grilling (STT/TTS):** Voice lives client-side in Claude Code, not in the Orchestrator or Model Layer.
    * ✅ **MVP TTS:** `.claude/hooks/speak.js` Stop hook reads each reply aloud via Windows `System.Speech` when `GRILL_VOICE=1` is set; strips code blocks and markdown, and cuts off stale speech when a new reply arrives.
    * ✅ **MVP STT:** No code — answer with Windows dictation (`Win+H`) or Claude Code `/voice` push-to-talk.
    * **Natural Local Voices:** Swap `System.Speech` for Piper or Kokoro (free, local) behind the same hook.
    * **Voice-Mode Prompting:** When `GRILL_VOICE` is set, instruct the grilling skill to ask one short question per turn, state its recommended answer in one sentence, and avoid tables and option menus.
    * **Glossary-Primed Transcription:** Run Whisper (local or Groq free tier) with `CONTEXT.md` glossary terms in its `prompt` parameter so domain words (Orchestrator, Build Ticket, ADR) transcribe correctly.
    * **Gateway Audio Routes (optional):** Add `/v1/audio/transcriptions` and `/v1/audio/speech` pass-through to the Interceptor so audio calls use LiteLLM fallbacks like chat does. Only if dictation accuracy becomes a real problem.

* ✅ **Parallel Worker Fan-Out (from a ticket draft):** a swarm can take the `/wayfinder` JSON draft instead of planning (`runner/tickets.js`): build tickets run in dependency waves, each worker on its own branch, merged into the swarm branch, then reviewed. **Not done:** creating the GitHub issues, reading Ready marks from the tracker, and writing the status comment (ADR 0001).

* **Agentic Teams (ChatDev vs. build in-house):** Evaluate ChatDev against extending the existing Runner/Orchestrator with collaborating specialist agents. Compare integration effort, fit with isolated worktrees and ticket state, model flexibility, and operational overhead; choose an approach and define a small MVP before committing to a framework.

* **Adversarial Audit & Closed-Loop Refactoring:** Run a short Opus 5 Audit over each Worker's pull request. If rejected, route a concise JSON critique back to the Worker for refactoring without burning high-cost frontier output tokens.
* **Cross-Session Context Handoff:** When work moves between Workers or models, pass hash pointers (`Ref ID`) and Git diffs instead of re-sending full workspace files, backed by a local cache.

* ✅ **Redesign: settings drawer and chat view (2026-10-27).** The Options panel is now a right-hand drawer with Model, Context, Tools and Voice tabs instead of a four-column strip that pushed the chat down; replies are plain text with a small orb beside them (your messages stay bubbles), actions sit under each reply, and the composer floats over a soft fade. All element ids are unchanged. **Still to do in the redesign:** the same drawer treatment for the activity panel, a per-message model label under each reply, and the Settings page.

* **Split the web app into Bright Chat and Bright Code.** Keep one deployment, account system and backend, but give each product a focused entry point and navigation. Bright Chat groups chat, usage and chat routing. Bright Code groups coding chat, agents/runs, usage and routing; coding agents already support choosing a routing strategy per agent or run. Reuse the same usage data and routing editor rather than duplicating them. Plan the work in stages:
  1. Define the entry points and navigation groups: Bright Chat → chat, usage, routing; Bright Code → coding chat, agents/runs, usage, routing. Keep Dashboard, Tools and Settings available as shared controls.
  2. Add a clear product switcher and make navigation preserve which product the user is in, while retaining existing direct page URLs and mobile navigation.
  3. Make the coding-chat entry point useful for repo-oriented work and surface agent/run routing choices without changing the shared routing strategy model.
  4. Preserve shared accounts and existing data by default; decide whether chat history, projects or preferences need product-specific separation before implementation.
  5. Document the two experiences and add navigation tests for page grouping, product switching, direct links and mobile behavior.

* **GitHub in chats (full development from a chat).** ✅ Done (PR #136): Connect GitHub (GitHub App or OAuth App, one token per person shared with Runs), attach a repo to a chat, read tools (files, search, commits, branches, issues, PRs), GitHub Actions tools (workflows, runs, logs), and changes that wait for Allow (issue, comment, PR from an existing branch, run/re-run/cancel a workflow). **To do**, each as an Allow-gated tool plus the App permission it needs:
  * **Create repositories.** Organizations work with a GitHub App (org Administration write); a personal account needs an OAuth App token (scope `repo`) because App user tokens can't create user repos, so this means running an OAuth App beside the GitHub App.
  * **Packages and container images.** Publishing needs a classic or OAuth token with `write:packages`; GitHub App tokens are not accepted by the registries. Listing and deleting package versions may work with the App's Packages permission.
  * **Deploys.** Fly deploys use a Fly token, not GitHub. Start with Actions-driven deploys (already possible through `github_run_workflow`), then Deployments and Environments permissions to read and approve them, and a repo-secrets tool (Secrets and Variables permission).
  * **Projects (v2) and project management.** Apps can't reach personal Projects v2; org Projects work with the org Projects permission. Issues, labels, milestones and sub-issues are reachable today with the Issues permission and just need tools.
  * **Repo settings and branch protection** (Administration write; high risk, keep behind its own Allow wording).
  * **Pushing code from a chat.** Today code changes go through Runs; a chat tool that commits files to a new branch (Contents write) would let a chat open a PR with real changes.
  * **A Disconnect button** for the connected token in chat Options and on Agents, and a project-level GitHub repo (shared by all chats in a project).
  * **Verify against real GitHub:** App install flow, token refresh, code search, job-log download redirect, callback on Fly.

* **Benchmarking: the harness, the routing and each technique.** Nothing is measured against a baseline yet; the Usage page estimates savings per layer from token counts, but never checks that the answers stayed as good. Plan, in three layers that share one replayable set:
  1. **The harness end to end.** For a fixed set of tasks, record latency (first token and total), cost, tokens, fallbacks hit, and success. Chat tasks get a pass/fail check (exact answer, regex, or a Jev yes/no against a reference); agent tasks (Runs, workflows, swarm) pass when their test command passes on the branch they produce, and also record retries and escalations.
  2. **Routing quality.** Replay the same prompts through each routing (and `x-harness-model` pinned to the strong model as the baseline). Report: cost versus always-strong, **win rate** (cheap answer judged as good as the strong one), **misroute rate** in both directions (sent weak and failed; sent strong and a weak model passed), and how the Router score separates the two. The result is a measured threshold per routing, instead of the 0.5 default.
  3. **Techniques by ablation.** Run the set with one technique off at a time and report tokens, cost and pass rate against the all-on run: Caveman output compression, Headroom truncation, context anchor, cache markers and keep-alive (cache-hit rate and cost), tiers and effort (`x-harness-effort`, `x-harness-max-tier`), escalate-on-failure, workflows and swarm versus a single run, and the Jev command guard (blocks, false blocks, added latency). A technique that saves tokens but lowers the pass rate shows up as a loss, not a saving.
  * **First steps, using what exists:** (a) a `bench/` folder with a small set (about 30 prompts: easy chat, hard reasoning, tool-heavy coding, a few long contexts, and 5 small repo tasks with a test command), each with its check, stored as JSON so a run is replayable; (b) a script that sends the set through `localhost:3000` with `x-harness-profile`, `x-harness-model`, `x-harness-effort` and `x-harness-request-id` set, and reads cost, latency, route and fallback from the routing log and usage log by request id; (c) a judge step that scores weak-model answers against the strong baseline's, using Jev for cheap checks and a strong model only where a check can't be coded; (d) results written to `bench/results/<date>.json` and shown on the Usage page next to the estimated savings per layer, so an estimate can be compared with a measured result; (e) per-model quality ratings from `utils/modelStats.js` (Artificial Analysis) stay the prior, and measured win rates feed Auto-route in place of the ratings once there are enough samples.
  * **Notes:** model output varies, so run each task 3 times and report the pass rate; keep a cost ceiling on every benchmark run (the hosted cap, `x-harness-max-tier`); the set must not contain private chats, so write the tasks by hand or draw them from public benchmarks. **Not built.**

* **App builder: pick a template, get a running app that can chat and improve itself.** Today the harness can change *one* app (itself) from inside it: app registration, change runs, ship/undo, the agent widget on Bright Chat and PR-only self-improvement proposals (see `roadmap/in-app-agents-design.md`). The builder turns that into a way to *create* apps. Flow: **choose a template → answer a few questions (name, what it does) → the builder scaffolds a repo and a first version → preview → deploy with approval.** Every generated app ships with two things already wired in:
  * **A chat panel routed through the harness.** The app calls the harness's OpenAI-compatible endpoint with a per-app key (`x-harness-profile` set to the app's routing, `x-harness-max-tier` as its cost cap), so routing, fallbacks, cost limits and the usage log apply to the app's chat like any other request. The template carries a small chat component and a server route that holds the key; the key never reaches the browser.
  * **The improvement widget.** The same widget as on Bright Chat (`ui/agent-widget.js`), configured with the app's id. Asking inside the app starts a change run against the app's repo; the result is a preview, then Ship (PR, merge, deploy) or Undo, with the owner as sole approver. Self-improvement stays PR-only (the 3-per-hour-per-app limit applies).
  * **Templates.** A template is a folder in `templates/<id>/` with `template.json` (name, description, stack, questions to ask, the commands to install, test, build and run, the port, the deploy target, tool sets and editable paths for change runs, the default routing profile) plus the files themselves with `{{placeholders}}`. First presets, each small enough to read in one sitting: **web app + API + DB** (Node server, static front end, Postgres or SQLite), **static site + chat**, **API service only**, **scheduled job / bot**. A template can also be added by pointing at any repo that has a `template.json`, so templates are versioned and shareable like apps. The builder records the template id and version in the app's registration so a later template update can be offered as a change run.
  * **Where apps live.** Each app is its own GitHub repo (created from the template through the GitHub App; see "Create repositories" above for the OAuth caveat on personal accounts), registered in the harness's app list with its repo, preview command, editable paths, deploy target and chat key. The harness stores only the registration, never the code. Local mode scaffolds into a folder under `RUNNER_ROOTS`; hosted mode scaffolds in a cloud sandbox.
  * **Running and deploying.** Preview uses what exists: a local sandbox, or E2B/Sprites in hosted mode, with live reload and a preview URL. Deploy goes behind an Allow card: Fly (one app per project, its own Neon database or a volume; the deploy token is the owner's) first, since the harness already uses it; Vercel or others later as extra template deploy targets. Undo reverts the merge and redeploys the previous release.
  * **Cost and limits.** A build is a workflow run (planner, workers, reviewer, verifier) under the usual run caps and `x-harness-max-tier`. Per-person limits: apps per person (e.g. 5), builds per hour, preview sandbox minutes, and a monthly chat cap per generated app (the app's key is capped, and hosted guests cannot build). Generated apps on Fly scale to zero like the harness; the builder shows the estimated monthly cost of the chosen template before deploy.
  * **First steps, using what exists:** (a) `templates/` plus a loader and validator in `runner/templates.js`, with one template (web app + API + DB) built by hand and run through the existing preview; (b) a "New app" page: pick template, answer questions, the builder fills the placeholders, creates the repo and registers the app, then runs one workflow "build the first version from the description" in a sandbox; (c) the chat panel: a per-app key (a new `apps` table column and a scoped key check in `utils/access.js`), the template's chat component, usage tagged by app on the Usage page; (d) the widget embedded and pointed at the app, with ship/undo working on the app's repo; (e) deploy to Fly behind Allow, plus the cost estimate; (f) more templates, template updates as change runs, and sharing templates by repo.
  * **Open questions:** one repo per app or a monorepo of apps; whether the chat key is a harness user key or a separate app credential with its own cap; auth for the generated app's own users (none at first: owner-only behind the harness login); how much of the first build is automated versus a guided conversation. **Partly built:** the Apps page (nav after Chat) lists your apps and starts a new one from `templates/web-app` in a New app dialog (step a and the first half of step b): it fills the template in, puts it in a local git repo under an allowed root or makes or links a GitHub repo (`create` makes a private repo on your account; `existing` clones an empty one), adds the CI workflow and a deploy workflow for the chosen host (Vercel, Netlify or Fly.io) and database (Neon or Supabase) with a DEPLOY.md listing what to connect (no credentials are created or stored), registers it, and runs the first build from the description as a change run. Not yet: the GitHub App in place of your token, the per-app chat key and chat panel wiring, deploy behind Allow, the cost estimate, and more templates.
  * **Deploy backends, planned: Cloudflare Durable Objects.** Cloudflare Durable Objects (planned). Stateful, single-owner objects at the edge: one object per room, board or user, with its own storage (SQLite-backed) and WebSockets. It fits apps that need live state coordinated in one place (a shared board, a chat room, a counter per user), which Vercel, Netlify and Fly.io do not give without a separate database. Planned as a deploy target beside Vercel, Netlify and Fly.io: a Worker template with a wrangler.toml that declares the Durable Object classes, a deploy workflow that runs `wrangler deploy` with CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID secrets, and DEPLOY.md steps for the Cloudflare account. The object storage would replace Neon or Supabase for that app, so the database choice would be hidden for it. Not built: no template or deploy code yet.

# Add-on: Personal Assistant

One agent with notes and a memory, on the web, Telegram, Slack and Discord ([docs](docs/assistant.md)).

* ✅ **Floating assistant on every page:** a round orb button with an icon in the bottom-left corner (`ui/assistant-dock.js`), shared conversation with the Assistant page, the page you are on sent for that turn. It moves above the chat composer and the chat sidebar's footer, and shows a close icon while open.
* ✅ **Allow and Decline for tool calls:** a dot on the button while a call waits for `/yes` or `/no`, and the request with Allow and Decline buttons in the panel and on the Assistant page (`pending` on `GET /ui/api/assistant/history` and `POST /ui/api/assistant/message`).
* ✅ **Streamed replies in the panel:** `POST /ui/api/assistant/stream` sends each model step and its text as server-sent events; the final reply replaces what streamed. Also on the Assistant page (`ui/assistant-stream.js` reads the stream for both). **Not done:** streaming on Telegram, Slack and Discord (edit-in-place messages).
* ✅ **Markdown in replies:** drawn with `ui/markdown.js` in the panel and on the Assistant page (still never raw HTML from the model).
* ✅ **A keyboard shortcut:** Alt+A (Option+A on a Mac) opens and closes the panel from anywhere but a text field.
* ✅ **Unread dot:** a blue dot on the button when a reply came in while the panel was shut; it rechecks when the tab comes back into view, and opening the panel in one tab clears it in the others.
* ✅ **A Stop button** for a reply that is still streaming, in the panel and on the Assistant page: the server stops the model call when the page drops the connection and keeps the words so far, marked Stopped.
* ✅ **Searchable notes:** `/notes WORDS` lists the notes with all those words.
* **Notes per channel:** today notes are one shared list for the owner.
* **Shell and repo tools for the assistant**, behind Allow like the harness tools.
* **Test Telegram, Slack and Discord against the real APIs** (stub-tested only).

# Bugs
* **Allow Tool Call messages should surface and show a clear indicator of user input being needed.** The chat page opens a waiting call and marks it "Needs your input"; the assistant now has the same (see Personal Assistant above).

# Additional

* ✅ **Advisor as a real command (`/advisor MODEL`):** Set a model as an advisor and give the chat's model an `ask_advisor` tool for second opinions. Short names match a served Gateway model; `/advisor` reports the current setting and `/advisor off` removes it. The advisor answers in one plain request with no tools of its own, and its cost is counted with the calling reply.
* **Subagent spawning (`/subagent`):** Spawn a subagent for an individual task, with its own model — default a cheaper, lower tier than the chat's — and its own tool budget. The parent chat gets the subagent's summary back as a tool result, so research and grunt work run on the cheap model while the parent keeps the thread.
* **Plan mode:** A mode in which the agent reads, searches and reasons but makes no changes. Every write and every mutating command is refused with "plan mode", the agent finishes with a plan instead of a diff, and a button turns the plan into a normal run. Fits the existing tool sets: plan mode is the `read`/`check` toolset plus a refusal in `makeTools`, not a new sandbox.
* **One working tree per chat:** Chats linked to the same repo currently share the user's working copy, so a chat's `run_command` (and its uncommitted edits) interfere with other chats and with runs. Give each chat its own worktree on its own branch, created on link and reused across turns, so concurrent chats and runs never see each other's changes.
* **Queue a message into a thinking chat:** Sending into a chat that is still replying is refused ("Stop the current reply first"). Instead queue the message; when the reply finishes, the queued one is sent in order, with the queued messages shown in the composer.
* **Thinking pane keeps its place:** While a reply streams, an open thinking pane jumps to the newest text on every redraw, so scrolling up is impossible. Follow only while you are at the bottom; once you scroll up, stay where you are and show a **scroll to bottom** button in the pane to jump back (and re-arm following).
* **Fix the thinking animation that outlives the thinking:** `.spark i { animation-delay: inherit }` in `ui/chat.css` inherits the `.thinking` frame delay, so the dots keep hopping after the reply stops streaming. Give them their own delays, and stop the animation when the message is no longer streaming.

## Failing tests to fix

From `testout.txt` (264/282 passing):

* **`access.test.js` (2):** the harness password and API keys sent as `x-api-key`/`Bearer` reach the Gateway instead of being stripped (`seen.authorization`, `seen['x-api-key']`).
* **`login.test.js` (2):** same credential leak through the login gate, and `users.json` is created world-readable (`mode & 0o077` is `54`, not `0`).
* **`gateway.test.js` (2):** a Gateway that resets the connection is not retried — the error never reaches the retry middleware, so the request hangs until the client times out.
* **`gatewayConfig.test.js` (3):** resolved for the shipped `config.yaml` (its fallback chains had been deleted and are restored); the remaining fixture assertions depend on LF line endings — see `.gitattributes`.
* **`calm.test.js` (1):** the test's `@media (hover: hover)` stripping regex misses the blocks in `ui/calm.css`, so hiding rules look like they sit outside the media query.
* **`mcp.test.js` (1):** a stdio server that times out once is not retried — the second connect never lists tools (`test/fixtures/flaky-mcp-server.js`).
# UI/UX improvement catalog (hand test, Dec 10, 2026)

Ideas from the browser hand test of the live server ([results](docs/hand-testing.md#results-dec-10-2026)). This is a catalog only: nothing here is built or planned in order. The first list compares the harness with proactive assistants (Claude Duet, Muse).

## Make it a proactive assistant

* **Show the real model path state everywhere.** When the Gateway or OpenRouter is down, the assistant panel, the Chat composer and the Dashboard say so in one line ("Models are down: Gateway not running"), and Send explains why it will fail. Today the panel says "Ready".
* **Show the OpenRouter balance.** One line on the Dashboard and Usage: credit left and when it runs out at the current pace, with a warning before it is empty. An empty balance is a silent outage today.
* **Morning brief.** One short digest each morning: what changed in runs and PRs, what waits on you, what failed, the spend since yesterday. Sent to a web notification and a channel (Telegram, Discord).
* **A Tasks page.** One list of open items with states (working, needs you, blocked, done). Approval cards, failed runs and finished runs each become an item, so "what needs me" has one answer.
* **"Needs you" first.** The Dashboard opens on the items that wait on you (approvals, failed checks, runs to review), above the system status.
* **Wake on a schedule.** Check-ins and the brief cannot run while the Machine sleeps after 5 idle minutes. Wake it with an outside timer.
* **Persistent memory.** Notes and skills survive a sleep (today `/notes` is empty after a wake). Show "Saved" next to `/remember`.
* **Check-ins that can use read-only tools**, so a check-in can look at runs, PRs and mail and report something useful.
* **Connectors in one place.** Show which apps the assistant can reach (Gmail, Calendar, GitHub) and connect them from the panel, like a connect card.
* **Ask before a large or costly request.** When a request will send many tools or a large context, show the token count and cost before it goes.

## Chat

* **A small default tool set for a new chat.** Today a new chat turns on all 344 tools (about 159k tokens a request). Default to no MCP servers, or to the set of the last chat, and show the token cost next to each server.
* **A sane Max tokens default and limit.** Cap the field at the chosen model's real output limit; 800,000 is accepted today.
* **Do not jump after load.** Show a loading state until server chats load, keep the open drawer open, and stay on the chat the user opened.
* **Hide controls the server cannot use.** Hide "Add a git folder" on the hosted server instead of showing it disabled.

## Assistant panel and page

* **Alt+A closes the panel from the message box too**, since that is where focus goes when it opens.
* **One conversation for real.** Show commands such as `/notes` and their answers on both the panel and the Assistant page, use one greeting, and give the page the mic button the panel has.
* **List `/yes` and `/no` in `/help`.**
* **Suggested first actions** in an empty panel ("What needs me?", "Summarize today's runs"), like the prompt chips in Duet.

## Dashboard, Usage and Routing

* **Usage opens on a range** (last 30 days, or All time when the last 30 days are empty), never on no range with zero totals.
* **Pace from recent use.** Hide or mark the "per 30 days" pace when nothing ran in the range, instead of an average from old data.
* **Fewer redraws.** The Dashboard redraws the agent and run lists every 3 seconds; update only what changed, so text does not flicker and focus is kept.
* **One source for "Recent chats".** Show a loading state, not "No chats yet on this browser", until server chats load.

## Agents, Apps and Skills

* **State on the agent orbs** (Idle, Running, Needs you), as on the Dashboard.
* **Keep Delete away from New run and Edit** on the agent page, and confirm it with an in-page dialog.
* **Do not show "No work committed yet" next to an unfinished run**; say "Run not finished".
* **Fix or remove the Apps fold on the Agents page.** It renders as an empty "▸" now that Apps has its own page.
* **Find duplicate apps.** `cadence` is registered two times with the same repo; warn on import and offer to merge.
* **Clear checkbox style on Skills.** Unchecked "Used by" boxes look like filled grey squares.

## Settings and Users

* **Warn when the Router's strong and weak models are the same**, since routing then makes no choice.
* **Unique field names.** Settings has two fields named "Prompt characters sent".
* **Fix the console errors on the Settings page.**
* **Review accounts on Users.** Flag admins and guests with no requests for a long time, so old accounts (such as test ones) are easy to remove.
* **Show the OpenRouter connection line** that #273 describes, or remove it from the docs.

## Small screens

* **Keep the sleep badge out of the text.** At 500 px it covers the Usage "Updated" line and the Routing "Loaded" time. Put it in the top bar.
* **Keep the assistant orb off card content** at the bottom of the Dashboard (add bottom padding).
* **Readable Routing graph on a phone**: scroll it sideways at a fixed size, or show a list in its place.
* **Usage chart axis to today**, not to the last day with data.
