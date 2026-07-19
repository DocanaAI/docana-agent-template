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

Files in `evals/` travel with the agent: `docana push` uploads every file matching `evals/*.json` into the agent's test registry, and `docana pull` writes the registry back to disk. Add a file per scenario you never want to break — see `evals/eval-stays-concise.json` for the shape.

You can also run a spec against an eval directly, without pushing first:

```bash
docana agents eval agents/main.agent.json -e evals/eval-stays-concise.json
```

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

Keep one manifest per environment side by side — same sources, different application and `remoteId`s:

```bash
docana push -y                                    # dev (docana.manifest.json)
docana push -y --manifest docana.manifest.prod.json   # production
```

## CI

`.github/workflows/validate.yml` validates every spec on each pull request. Add `DOCANA_API_URL` and `DOCANA_API_KEY` as repository secrets to turn it on. Extend it with `docana agents eval` if you want evals gating your merges too.

## Using AI Coding Assistants

This repo ships an `AGENTS.md` (and `CLAUDE.md`) so tools like Claude Code and Cursor know how to fetch the agent spec schema, validate changes, and push safely. You can also connect the [Docana MCP server](https://docs.docana.com/developer/mcp) to edit agents from your AI editor directly.
