# Docana Agent Project Template

Your Docana agents deserve version control. This template gives you a git repository where agents live as JSON files you can review, diff, test, and deploy with the [Docana CLI](https://docs.docana.com/developer/cli) — the same workflow you already use for code.

```
docana-agent-template/
├── docana.manifest.json    # Maps local files to agents in Docana
├── agents/
│   └── main.agent.json     # An agent spec (a working example to start from)
├── evals/
│   └── eval-*.json         # Test cases that ship with the agent on push
├── AGENTS.md               # Guide for AI coding assistants (Claude Code, Cursor, ...)
└── .github/workflows/      # CI: validate specs on every pull request
```

## Get Started

**1. Create your repository from this template** (the "Use this template" button on GitHub), then clone it.

**2. Install the CLI and log in:**

```bash
npm install -g @docana/cli
docana login
```

`docana login` asks for your API URL (`https://platform.docana.com`), an [API key](https://docs.docana.com/tutorials/generating-api-keys), and an optional default application.

**3. Point the manifest at your application.** Find your application ID and put it in `docana.manifest.json` under `project.applicationId`:

```bash
docana applications list
```

**4. Push the example agent:**

```bash
docana validate        # check the spec against the Docana schema
docana push -y         # create the agent (and its evals) in your application
```

The first push prints the new agent's ID. Save it in the manifest as `remoteId` on `agent:main` so `docana pull` and `docana agents diff` know which remote agent this file tracks.

## The Everyday Loop

```bash
# Edit agents/main.agent.json in your editor, then:
docana validate                      # schema check
docana agents diff agents/main.agent.json   # compare with what's deployed
docana push -y                       # update the agent's working version
docana agents open <agent-id>        # try it in the playground
```

Pushing updates the agent's **working version** — the one you see in the builder and playground. Your users keep talking to the **live version** until you promote:

```bash
docana push -y --publish             # push and promote to live in one step
```

Test changes in a **non-production application** first. Point `project.applicationId` (or `--app-id`) at a dev application, iterate there, and only push to the production application when evals pass.

## Evals: Tests for Your Agent

Files in `evals/` travel with the agent: `docana push` uploads every file matching `evals/**/eval-*.json` into the agent's test registry, and `docana pull` writes the registry back to disk. Subfolders become folders in the platform's eval registry, so organize by capability. Add a file per scenario you never want to break — see `evals/tone/eval-stays-concise.json` for the shape.

Agents are stochastic, so one green run proves little. The example sets `"repeats": 3` and `"minPassRate": 1` at the top of `evalSpec`: the conversation runs 3 times and all 3 must pass. Set `"advisory": true` on cases for capabilities that don't exist yet — they run and report but never fail the suite.

You can also run a spec against an eval directly, without pushing first:

```bash
docana agents eval agents/main.agent.json -e 'evals/**/eval-*.json'
```

## Secrets and Environment Variables

Agents call external APIs, and those API keys can't live in this repo. Docana solves this with **environments**: each application holds named sets of variables, stored encrypted on the server. Your specs reference variables by name; the values never touch git.

Manage them with the CLI (`docana app <application-id> envs ...`):

```bash
docana app 42 envs ls                                  # list environments
docana app 42 envs create -n production \
  -v EXA_API_KEY=xxx -v BRAVE_API_KEY=yyy              # create with variables
docana app 42 envs update <env-id> --variables-json '{"EXA_API_KEY":"zzz"}'
docana app 42 envs show <env-id>                       # prints VALUES — careful in shared terminals
docana app 42 envs rm <env-id> -y
```

> **Careful: `envs update` replaces the whole variable set.** To change one key, pass all of them again (`-v` per variable, or `--variables-json` with the complete object).

In your agent spec, read variables with `{{env.KEY}}` — it works in any interpolated field (instructions, webhook URLs and headers, decision prompts):

```json
{
  "id": "screen-supplier",
  "type": "action",
  "actionType": "WEBHOOK",
  "config": {
    "url": "https://api.example.com/search",
    "headers": { "Authorization": "Bearer {{env.EXA_API_KEY}}" }
  }
}
```

**Connecting the agent to an environment.** The link is `metadata.environmentId` in the spec — but **don't commit it**. Environment IDs are per-application, so a spec carrying your dev application's environment ID pushed to production points at an environment that doesn't exist there, and every `{{env.*}}` silently resolves to empty (the only signal is a warning in Docana's server logs). Instead:

1. Create the environment in each application (same variable names, that application's values).
2. Attach it to the agent once — pick it in the agent builder, or do a one-time push with `metadata.environmentId` set and then remove the field from the file.
3. Commit specs **without** `environmentId`. When a push updates an existing agent and the spec doesn't carry an environment, Docana keeps the one the deployed agent already has — so the same committed file works against dev and production, each with its own values.

The `.env` file in this repo is only for **CLI credentials** (`DOCANA_API_KEY`). Agent secrets belong in Docana environments, never in the repo.

## Working with More Agents

Add an entry per agent (or [routine](https://docs.docana.com/agents/routines)) under `entities`, and group the ones you deploy together under `targets`:

```json
{
  "entities": {
    "agent:main": { "type": "agent", "source": "agents/main.agent.json" },
    "agent:triage": { "type": "agent", "source": "agents/triage.agent.json" },
    "routine:daily-report": {
      "type": "routine",
      "source": "routines/daily-report.json",
      "routine": { "agentRef": "agent:main" }
    }
  },
  "targets": {
    "main": { "entities": ["agent:main", "agent:triage", "routine:daily-report"] }
  }
}
```

Then `docana push agent:triage` pushes one entity, `docana push --target main` pushes the group, and `docana push "agent:*"` pushes every agent.

Full manifest reference: [Agent Projects](https://docs.docana.com/developer/agent-projects) in the Docana docs.

## Multiple Environments

Keep one manifest per environment side by side — same sources, different application and `remoteId`s (and each application carrying its own Docana environment with that stage's secrets, per the section above):

```bash
docana push -y                                    # dev (docana.manifest.json)
docana push -y --manifest docana.manifest.prod.json   # production
```

## CI

`.github/workflows/validate.yml` validates every spec on each pull request. Add `DOCANA_API_URL` and `DOCANA_API_KEY` as repository secrets to turn it on. Extend it with `docana agents eval` if you want evals gating your merges too.

## Using AI Coding Assistants

This repo ships an `AGENTS.md` (and `CLAUDE.md`) so tools like Claude Code and Cursor know how to fetch the agent spec schema, validate changes, and push safely. You can also connect the [Docana MCP server](https://docs.docana.com/developer/mcp) to edit agents from your AI editor directly.
