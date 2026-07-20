# Guide for AI Coding Assistants

This repository holds Docana agent specs as JSON files, deployed with the Docana CLI (`docana`). The files on disk are the source of truth — edit them here, validate, and push; don't edit agents in the Docana UI while working in this repo, or the next push will overwrite those changes.

## Before Editing a Spec

Fetch the JSON Schemas instead of guessing field names:

```bash
docana agents schema > /tmp/agent-schema.json        # agent spec schema
docana agents eval-schema > /tmp/eval-schema.json    # eval spec schema
```

Key facts about the file shapes:

- Agent files (`agents/*.agent.json`) are **export payloads**: `{ "exportVersion": 1, "agent": { "spec": { ... } }, "subAgents": [] }`. The spec itself lives at `.agent.spec`.
- Eval files (`evals/*.json`) are registry entries: `{ "name", "description", "enabled", "evalSpec": { "steps": [...] } }`. Steps alternate `user` messages and assertions (e.g. `smartAssertion` with `expectedOutput`, `evaluationCriteria`, `minScore`).
- `docana.manifest.json` maps entity keys (`agent:main`) to source files and remote IDs. See the [manifest reference](https://docs.docana.com/developer/agent-projects).

## The Workflow

Always in this order:

```bash
docana validate                              # 1. schema-check every entity in the manifest
docana agents diff agents/main.agent.json    # 2. review what would change remotely
docana push -y                               # 3. update the WORKING version
docana agents eval agents/main.agent.json -e "evals/*.json"   # 4. run the evals
```

Only suggest `--publish` (promote to the live version users talk to) when the human asks for it and evals are green.

## Safety Rules

- **Never push to a production application to test something.** Iterate against a dev application (`--app-id` or a dev manifest) and let the human decide when production gets the change.
- **Never commit credentials.** `DOCANA_API_KEY` lives in `.env` (gitignored) or the environment, never in specs or the manifest. Agent secrets (provider API keys) belong in Docana **application environments** (`docana app <id> envs ...`), referenced from specs as `{{env.KEY}}`.
- **Never commit `metadata.environmentId`** in a spec. Environment IDs are per-application; a foreign ID makes every `{{env.*}}` resolve to empty, silently. Pushes that omit it preserve the deployed agent's existing environment.
- **`envs update` replaces the entire variable set** — re-send every variable, don't send just the changed one.
- **Don't invent spec fields.** If validation fails, re-read the schema; the API's error messages name the offending path.
- **Preserve `remoteId`s** in the manifest — losing one disconnects a file from its deployed agent, and the next push creates a duplicate.

## Handy Commands

```bash
docana whoami                        # check credentials and target environment
docana applications list             # find application IDs
docana app <id> envs ls              # environments (variables/secrets) in the application
docana agents list                   # agents in the application
docana agents pull <id> -o file.json # bring a remote agent down to a file
docana agents run agents/main.agent.json "hello"   # run a local spec once, streamed
docana agents open <id>              # open the agent in the playground UI
```
