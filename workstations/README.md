# Workstations

One workstation per area of life or work. Each is a folder with a scoped `CLAUDE.md`. The root `CLAUDE.md` is the router: it picks the workstation(s) a request needs and loads their context before work starts.

Pattern adapted from the free Cowork Academy lesson "What Your AI Command Center Is". Contents here are original.

## Rules

- Workstations do not read each other by default. Cross-talk happens only when the co-load map below says so, or when the root rules force it for a request.
- Evergreen preferences and rules live in the workstation's `CLAUDE.md`. Time-bound work lives in `projects/<project-name>/` inside the workstation, with its own short status note and next step.
- Close a project by moving it to `archives/`. Do not delete.
- Facts that change (balances, positions, deadlines) are never copied here. Link to the canonical source.
- Add a workstation only if you will use it 3+ times in a month (see `EXPANSIONS.md`). Start with the three below.
- Source of truth: the Obsidian vault holds canonical knowledge. A workstation points to vault paths instead of copying them. Fill the `Sources` section with `/link`.

## Routing table

| Request is about | Workstation | Entry point |
|---|---|---|
| Email, messages, replies, scheduling | `comms/` | `workstations/comms/CLAUDE.md` |
| Portfolio, market brief, investment research | `investing/` | `workstations/investing/CLAUDE.md` |
| Job search, applications, hospitality career | `career/` | `workstations/career/CLAUDE.md` |

## Co-load map

| When the request mixes | Load together | Why |
|---|---|---|
| Replying to a recruiter or employer | `comms/` + `career/` | Comms knows tone and channel. Career knows the target role. |
| Emailing about an investment topic | `comms/` + `investing/` | Comms drafts. Investing supplies verified facts. |

Add a row only after a real request needed it.

## Adding a workstation

1. Copy `workstations/comms/CLAUDE.md` to `workstations/<name>/CLAUDE.md`.
2. Fill every section. Delete none.
3. Add one row to the routing table, and to the co-load map if needed.
4. Log the decision in `decisions/log.md`.
