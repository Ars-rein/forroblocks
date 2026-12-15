# forroblocks

A ready-made Claude Code workspace for building Roblox games. Open it in Claude Code and you get game-dev agents, a Roblox skill, "ponytail" lean-coding mode, and a shared memory, so every game you make follows the same house style instead of coming out random.

## What's inside

| Path | What it is |
|---|---|
| `CLAUDE.md` | Rules every session follows: ponytail on, use the Roblox skill, read memory first, use graphify |
| `.claude/agents/` | Game Designer, Level Designer, Economy Designer, Roblox Experience Designer, Roblox Systems Scripter, Roblox Avatar Creator, Code Reviewer |
| `.claude/skills/roblox-game/` | Luau and Studio guidance, genre templates (obby, tycoon, simulator, RPG, horror, battle royale), audit and publish workflows |
| `.claude/skills/ponytail/` | Smallest-change-that-works coding mode |
| `.claude/settings.json` | Graphify hooks (check the code graph before searching files) |
| `memory/house-style.md` | Shared conventions for every game. **Fill in the UI and art style lines.** |
| `memory/games/_template.md` | Copy per game to record its decisions |

## Setup

1. Install [Claude Code](https://claude.com/claude-code).
2. Install [graphify](https://github.com/Graphify-Labs/graphify) (Python 3.11.5+):
   ```bash
   pip install graphifyy      # or: uv tool install graphifyy
   graphify install
   ```
   Make sure `graphify` is on your PATH. The hooks in `.claude/settings.json` call it by name.
3. Clone this repo and start Claude Code inside it:
   ```bash
   git clone https://github.com/Ars-rein/forroblocks.git
   cd forroblocks
   claude
   ```
4. Optional: connect Roblox Studio's MCP server so Claude can edit your place directly.
5. Once you have game code in the folder, run `/graphify .` once to build the code graph.

## Usage

- "Make a new tycoon game called X." Claude copies the game template, then runs the flow Game Designer → Economy Designer → Systems Scripter → Code Reviewer.
- Edit `memory/house-style.md` to change the defaults for all games.

## Credits

- `ponytail` skill: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), MIT license.
- Graphify: [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify), Apache-2.0 (installed separately, not included here).
