# Guide for AI Coding Assistants

This repository holds Docana agent specs as JSON files, deployed with the Docana CLI (`docana`). The files on disk are the source of truth — edit them here, validate, and push; don't edit agents in the Docana UI while working in this repo, or the next push will overwrite those changes.

## Before Editing a Spec

Two commands give you everything the platform knows about spec authoring. Run them instead of guessing:

```bash
docana help ai                                       # the CLI's guide FOR AI agents:
                                                     #   design rules, transition semantics,
                                                     #   template variables, full command list
docana agents schema > /tmp/agent-schema.json        # agent spec JSON Schema
docana agents eval-schema > /tmp/eval-schema.json    # eval spec JSON Schema
```

Key facts about the file shapes:

- Agent files (`agents/*.agent.json`) are **export payloads**: `{ "exportVersion": 1, "agent": { "spec": { ... } }, "subAgents": [] }`. The spec itself lives at `.agent.spec`.
- Eval files (`evals/**/eval-*.json`) are registry entries: `{ "name", "description", "enabled", "evalSpec": { "steps": [...] } }`. Subfolders map to folders in the platform's eval registry; the envelope may also carry `folderPath`, `tags`, and `metadata` (put provenance in `metadata.sources`, a list of `{ threadId, executionId, url, label }` pointing at the conversations the eval came from).
- Steps alternate `user` messages and assertions: `smartAssertion` (judge scores the reply against `expectedOutput`, `evaluationCriteria`, `minScore`), `nodeAssertion` (a workflow node executed, or did not: `count: 0`), and `conversationAssertion` (the turn produced a visible reply, or deliberately none).
- Mock webhooks with `evalSpec.nodeMocks` (`{ "<nodeId>": { "type": "webhook", "mode": "staticResponse", "response": { "status", "body" } } }`) so runs never hit real systems; `mode: "sequence"` answers each call in order, and `{ "noResponse": true }` simulates an unanswered call, which routes differently from a 5xx.
- Reliability lives at the top of `evalSpec`: `repeats` (run the whole conversation N times), `minPassRate` (fraction that must pass; 1 = all), `advisory: true` (runs and reports, never fails the suite). One green run of a stochastic agent proves little — prefer `repeats: 3` with `minPassRate: 1`.
- `docana.manifest.json` maps entity keys (`agent:main`) to source files and remote IDs. See the [manifest reference](https://docs.docana.com/developer/agent-projects).

## Design Rules

The rules that separate an agent that works from one that fails silently. `docana help ai` has the full version; these are the ones that bite:

- **Every decision node needs a way out.** Conditional transitions are evaluated first, and if none matches and there's no fallback, the run just stops — the user gets no reply at all. Give each decision node a transition with `"default": true` (and no condition) that catches everything the conditions miss. One default per node.
- **Unconditional transitions are not fallbacks.** A transition without a condition and without `"default": true` *always* runs, in parallel with any matched conditional ones. Use it for "also do this every time", never for "otherwise do this".
- **Multiple matching conditions run in parallel.** If two conditions can be true at once and you only want one branch, make the conditions mutually exclusive.
- **Decision nodes need non-empty `evaluationCriteria`**, and decision and action nodes should always have a `label` — labels are what you see in run traces and analytics.
- **No mid-run pause for user input.** The runtime cannot stop a workflow and wait for the user to answer. If a node asks the user a question, make it a leaf (`"transition": []`); the user's next message starts a fresh run from the entry points.
- **Check graph connectivity before you finish**: every node reachable from `entryPoints`, every transition target exists, no orphan nodes. `docana validate` catches schema errors, but a well-formed graph with an unreachable node is still a bug.
- **Action configs are Handlebars templates.** Useful values: flattened structured fields (prefer `{{clientName}}` over node paths), `{{webhookResponse.status}}` and `{{webhookResponse.body}}`, `{{context.userId}}`, and `{{env.KEY}}` for secrets (see Safety Rules). Use the `JSONStringify` helper when embedding a value inside a JSON payload — plain `{{var}}` breaks on quotes and newlines.
- **Prefer small, incremental edits** over rewriting a spec wholesale. Diffs stay reviewable and `docana agents diff` stays meaningful.

## The Workflow

Always in this order — each step catches what the previous one can't:

```bash
docana validate                              # 1. schema-check every entity in the manifest
docana agents diff agents/main.agent.json    # 2. review what would change remotely
docana push -y                               # 3. update the WORKING version
docana agents eval agents/main.agent.json -e "evals/*.json"   # 4. run the evals
```

`docana push` only updates the **working version** — the one visible in the builder and playground. Users keep talking to the **live version** until it's promoted. Only suggest `--publish` (push + promote in one step) when the human asks for it and evals are green.

For quick behavior checks between pushes, run the local spec directly — the streamed output includes workflow node events (start/end, type, label), which is a usable execution trace for debugging:

```bash
docana agents run agents/main.agent.json "hello"
```

## Writing Evals

Every behavior you change should have an eval that would catch its regression. One file per scenario in `evals/`; each is a conversation script with assertions:

- `user` steps send a message.
- `smartAssertion` steps grade the reply: `expectedOutput` describes what a good answer looks like, `evaluationCriteria` tells the grader what to check, `minScore` (0–10, default 7) sets the bar.

Keep `expectedOutput` about *substance* ("names the support hours and offers further help"), and `evaluationCriteria` about *quality* ("concise, no fabricated facts"). See [Testing Agents](https://docs.docana.com/agents/testing-agents) for what makes a good test case.

Evals travel with the agent: `docana push` uploads everything matching `evals/*.json` into the agent's test registry, and `docana pull` writes the registry back to disk. A change to a prompt and the eval that guards it belong in the same commit.

## Safety Rules

- **Never push to a production application to test something.** Iterate against a dev application (`--app-id` or a dev manifest) and let the human decide when production gets the change.
- **Never commit credentials.** `DOCANA_API_KEY` lives in `.env` (gitignored) or the environment, never in specs or the manifest. Agent secrets (provider API keys) belong in Docana **application environments** (`docana app <id> envs ...`), referenced from specs as `{{env.KEY}}`.
- **Never commit `metadata.environmentId`** in a spec. Environment IDs are per-application; a foreign ID makes every `{{env.*}}` resolve to empty, silently. Pushes that omit it preserve the deployed agent's existing environment.
- **`envs update` replaces the entire variable set** — re-send every variable, don't send just the changed one.
- **Don't invent spec fields.** If validation fails, re-read the schema; the API's error messages name the offending path.
- **Preserve `remoteId`s** in the manifest — losing one disconnects a file from its deployed agent, and the next push creates a duplicate.

## Handy Commands

```bash
docana help ai                       # the full AI-agent guide (start here)
docana whoami                        # check credentials and target environment
docana applications list             # find application IDs
docana app <id> envs ls              # environments (variables/secrets) in the application
docana agents list                   # agents in the application
docana agents pull <id> -o file.json # bring a remote agent down to a file
docana agents run agents/main.agent.json "hello"   # run a local spec once, streamed
docana agents open <id>              # open the agent in the playground UI
```

## Where the Docs Are

- [Agent Projects](https://docs.docana.com/developer/agent-projects) — the manifest reference this repo follows
- [CLI](https://docs.docana.com/developer/cli) — everything else the `docana` command does
- [Testing Agents](https://docs.docana.com/agents/testing-agents) — eval concepts and best practices
- [Routines](https://docs.docana.com/agents/routines) — scheduled runs, if this project adds `routine:` entities
- [Docana MCP](https://docs.docana.com/developer/mcp) — the same platform surface as tools in an AI editor
