# forroblox: Roblox game dev workspace

Every session in this folder follows these rules, so every game comes out in the same house style.

## Always on
1. **Ponytail mode (full).** Use the `ponytail` skill for all coding: the smallest complete change, no features nobody asked for, short replies.
2. **Roblox skill.** Use the `roblox-game` skill for any Roblox work (templates in `.claude/skills/roblox-game/templates`, workflows in `.../workflows`).
3. **Roblox Studio MCP.** If Studio is connected, call `list_roblox_skills` first and load the skills that fit before writing code.

## Memory: read before you start, write when you finish
- Read `memory/house-style.md` first. It holds the shared conventions every game must follow (folder layout, naming, networking, data, UI look).
- Read `memory/games/<game-name>.md` if the game already exists. Start a new one from `memory/games/_template.md` for a new game.
- **Graphify:** if `graphify-out/GRAPH_REPORT.md` exists, read it before answering architecture questions, and prefer it to grepping raw files. After big code changes, rebuild the graph (`/graphify` or `graphify update .`).
- When the user makes a decision (genre, art style, currency name, a system design), record it in that game's memory file. A convention that should apply to *all* games goes in `house-style.md`.

## Agents in `.claude/agents`
| Agent | Use for |
|---|---|
| Game Designer | GDD, core loop, mechanics |
| Level Designer | maps, pacing, obby/encounter layout |
| Economy Designer | currencies, sources/sinks, balancing |
| Roblox Experience Designer | retention, passes, dev products, progression |
| Roblox Systems Scripter | Luau, remotes, DataStore, module architecture |
| Roblox Avatar Creator | UGC, accessories, avatar pipeline |
| Code Reviewer | review before publishing |

New game flow: Game Designer → Economy Designer → Systems Scripter → Code Reviewer, then the `roblox-game` `publish-checklist` workflow.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
