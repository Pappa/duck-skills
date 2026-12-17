# duck-skills

Personal agent skills for software engineering — heavily influenced by (like, copied from) [Matt Pocock's skills](https://github.com/mattpocock/skills), rewritten for my workflow.

## Why "duck" skills?

The name comes from the practice of ["rubber ducking"](https://en.wikipedia.org/wiki/Rubber_duck_debugging) in Software Engineering, originally described in [The Pragmatic Programmer](https://en.wikipedia.org/wiki/The_Pragmatic_Programmer) by Andrew Hunt and David Thomas. It refers to solving problems by simply explaining the problem to another person (or originally an actual rubber duck). In the process of articulating the problem, we very often find the solution without any actual input from the "duck". In practice, people often use the term to also mean hashing out ideas together.

But mostly, I just needed to find some skill names that didn't clash with other commonly used skills.

## Installation

```bash
npx skills install Pappa/duck-skills -g -a cursor
```

## Setup

duck-skills expect `docs/agents/backlog.md` (and usually `domain.md`). Run once per repository:

```
/setup-duck-skills
```

Supports GitHub, GitLab, Azure DevOps Boards, local markdown, or a custom tracker.

## Skills

### User-invoked skills

| Skill               | Purpose |
|---------------------|---------|
| `setup-duck-skills` | Configure tracker, domain docs, ticket status vocabulary |
| `epic-duck`         | Large, unclear work → epic plan + children (`epic-duck:plan`, `epic-duck:decision`, `task`, `spike`) |
| `rubber-duck`       | Single-session outcomes: clarity, docs/code, backlog **`Type: task`** / **`Type: spike`** |
| `dev-duck`          | Implement a backlog **task** or user spec: TDD → review → fix (see pipeline below) |

### Model-invoked skills

Used by **epic-duck**, **rubber-duck**, or **dev-duck**:

| Skill            | Purpose |
|------------------|---------|
| `question-duck`  | Round-based design interview |
| `architect-duck` | System design (deep modules, boundaries), glossary, and ADRs |
| `test-duck`      | Red → green TDD at agreed test boundaries (**dev-duck** uses this skill) |
| `review-duck`    | Review: Standards + Spec (**dev-duck** uses this skill) |

### Other skills (model may invoke)

| Skill        | Purpose |
|--------------|---------|
| `amigo-duck` | Backlog ticket quality before publish |
| `spike-duck` | Time-boxed investigation; findings as Markdown |

## Typical workflows

```mermaid
flowchart LR
    bootstrap["Bootstrap (once per repo)"]
    setup[setup-duck-skills]
  
    bootstrap --> setup
    
    big[Large / unclear work]
    small[Single-session outcome]
    plan[Feature plans]
    decision[Decisions]
    dev_types[Tasks / Spikes]

    epic[epic-duck]
    rubber[rubber-duck]

    dev[dev-duck]

    big --> epic
    epic --> plan
    plan -->|resolve| decision
    plan -->|create| dev_types
    small --> rubber -->|create| dev_types
    empty:::hidden ~~~ dev -->|resolve| dev_types

    classDef hidden display: none;
```

- **epic-duck** — Plan a large or complex epic; resolve **decisions**; create **tasks** and **spikes** under the plan.
- **rubber-duck** — one session: form a shared understanding, domain docs, or backlog; create **tasks** and **spikes** under the plan.
- **dev-duck** — Implement **tasks** from the backlog.