# agent-harness

A minimal, agent-agnostic structure for work done by people and coding agents together: three buckets, one page of principles, eight workflows, and seams for everything that is taste. Plain Markdown skills in the [Agent Skills](https://agentskills.io) format, plus one small script that loads them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/environment-dark.svg">
  <img alt="Knowledge, Tasks and Source around the agentic session. distill writes Knowledge, scope writes Tasks, implement writes Source in a change request a person accepts, verify loops on implement. Loops: retro on the session, garden on Knowledge, triage on Tasks, audit on Source." src=".github/environment-light.svg">
</picture>

## The buckets

| Bucket | Holds | Lifetime |
| --- | --- | --- |
| Knowledge | what is known: references and pages | matures by revision |
| Tasks | what is planned: tickets with acceptance criteria | transient; retired once what lasts has moved |
| Source | what is built and versioned: code, docs, manuscripts, data | changes through change requests a person accepts |

The rules for all three are in [`skills/harness/principles.md`](skills/harness/principles.md).

## The skills

| Skill | Does |
| --- | --- |
| `scope` | Grill the intent until it is clear, then cut it into tickets, one per outcome, each criterion with its check. |
| `implement` | Build one ready ticket in its own change request, checks first, and hand it over with a verdict. |
| `verify` | Check a change request against its ticket, the principles and the standards: one verdict per version. |
| `distill` | Move what lasts from tickets, the conversation or a source into Knowledge; retire the tickets. |
| `triage` | Tidy the tickets and decide what comes next. |
| `garden` | Tend Knowledge: reachability, links, claims. |
| `audit` | Review part of Source: requirements first, then what is unmet, unrequested or too complex, then standards. |
| `retro` | Look back at a session and send each lesson to its home. |
| `harness` | Not called: the principles, the loop `triage`, `garden` and `audit` share, the `load` script and `setup.md`. |

## Three layers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/layers-dark.svg">
  <img alt="The instance pins agent-base, which pins agent-harness. load prints the harness's principles and steps, the seams of agent-base and the instance, and the instance's Buckets block picks the bucket seams." src=".github/layers-light.svg">
</picture>

Where a line belongs depends on what makes it change:

- **Nothing** (the same for everyone): this harness.
- **The person**: a base package of seams and extras, such as `agent-base`.
- **The project**: its `AGENTS.md`, with the Buckets block (where each bucket lives and which seams it uses), people, hosts and conventions.

## Seams

A seam is an ordinary skill that says *how* a core step is done here: test-first in `implement`, how Linear maps the ticket states, how Git carries a change request. Core skills decide what happens; seams decide how. A seam never adds or skips a step.

- A **workflow seam** names the core skill it extends: `metadata.extends: implement`.
- A **bucket seam** is picked by the project's Buckets block: `- Tasks: team DEV (seams: linear)`. It fills the slots the principles list for its bucket, such as `## Operation: close`.
- No skill takes a core skill's name.

## How it loads

`skills/harness/load.mjs` (Node, no dependencies, no state) runs from the agent's hooks:

- at every fresh context (session start, subagent start, after compaction): the principles and the project's bucket seams;
- when a skill is called, typed or read: that skill's seams, and what its `metadata.uses` names (the shared refactor loop for `triage`, `garden`, `audit`; `implement`'s seams for `verify`).

Output comes in tagged blocks, warnings first. Until setup is confirmed, each output ends with a code word, which is how the self-test proves every path.

Tested in Claude Code and Codex. Any agent whose hooks add a command's output to the context at those moments can run it.

## Install

The tested route is npm plus the [skills CLI](https://github.com/vercel-labs/skills). A project lists the harness as a dependency at a release tag; `skills sync` finds the skills of each direct dependency:

```json
{
  "devDependencies": { "agent-harness": "github:luca-bettermann/agent-harness#v0.2.0" }
}
```

```sh
npm install
npx skills@1.11.0 sync -y
```

A base package that brings the harness along lists it as a dependency and adds `"skills": ["npm:agent-harness"]` to its own `package.json`, so projects that depend on the base get both.

Commit `package-lock.json` (it pins the commit) and `skills-lock.json` (it pins the content). Reproduce with `npm ci` and a frozen sync. npm 12 needs `allow-git` for Git dependencies.

Then ask your agent to read `.agents/skills/harness/setup.md`. It registers the hooks, writes the Buckets block and the bucket seams with you, and runs the self-test.

## Develop

```sh
npm test
```

runs the `load` tests against recorded Claude Code and Codex hook payloads.

## Concepts and sources

The harness builds on the [Agent Skills specification](https://agentskills.io); Andrej Karpathy's LLM wiki and his notes on LLM coding pitfalls; Fred Brooks, *No Silver Bullet*; digital gardens; Matt Pocock's [skills](https://github.com/mattpocock/skills), from which `scope`, `implement`, `triage`, `audit` and `retro` are built (his licence travels with them); Architecture Decision Records; and the skills CLI.

## Licence

MIT. See [LICENSE](LICENSE) and, for the skills built from Matt Pocock's, `LICENSE-mattpocock-skills`.
