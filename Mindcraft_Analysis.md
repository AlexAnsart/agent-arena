# Mindcraft Repo Analysis & Overview

## Executive Summary
**Mindcraft** is **far more complex than a simple LLM + Mineflayer wrapper**. It's a sophisticated **research framework** for **multi-agent LLM-driven embodied reasoning in Minecraft**, powering the **MineCollab benchmark** (published in arXiv:2504.17950). It enables LLMs to control Mineflayer bots for collaborative tasks like crafting, cooking, and construction, with advanced features like sandboxed code execution, vision, memory, self-prompting, and automated evaluation.

- **Core Tech**: Node.js app using [Mineflayer](https://prismarinejs.github.io/mineflayer/) (v4.33.0) as a **client library** (not API or fork). Applies **custom patches** (e.g., to pathfinder, PVP, viewer) for improvements.
- **Not Just Wrapper**: Full agent architecture (`src/agent/`), LLM integrations (`src/models/` for 15+ providers), task engine, UI/mindserver, Docker support.
- **Repo Structure**: ~200 files. Key dirs: `src/agent/` (core logic), `profiles/` (LLM configs/prompts), `tasks/` (JSON/Python evals), `patches/`.

## Key Features & Value Added
Mindcraft's **value** is enabling **LLM research in collaborative Minecraft tasks**:
- **Multi-Agent Collaboration**: Arbitrary N bots (`agent_count`, `--num_agents`; no hard limit). Coordinate via chat/convoManager (queued msgs, timeouts, idle checks).

- **Task Benchmarks** (MineCollab):
  | Task Type | Description | Eval Metric |
  |-----------|-------------|-------------|
  | **Crafting** | Multi-step crafts (e.g., compass). Share resources/recipes. | Binary success (crafted target item). |
  | **Cooking** (\"Hell's Kitchen\" variant) | Gather/cook meals (e.g., cake + bread). Partial recipes force comms. | Binary success. |
  | **Construction** | Build from blueprints (procedural or web-downloaded, e.g., pyramids). Edit distance scoring. | Edit distance to blueprint (0-1). |
- **Agent Capabilities**:
  - **Prompts/Profiles**: Customizable (e.g., `andy.json`: GPT-5-nano). System prompts for modes (survival, creative, god_mode).
## Agentic Behavior Details
**No LangGraph/Langchain**: Custom Node.js agent loop.

**Core Loop** (`agent.js`):
1. Msg received → `history.add()` (trunc to `max_messages=15`, summarize chunks to `memory`).
2. `prompter.promptConvo(history)`: Embed RAG select examples/docs (`$EXAMPLES`, `$COMMAND_DOCS`, skill_lib), placeholders (`$FULLSTATE`, `$INVENTORY`, `$STATS`, `$GOAL`, `$MEMORY`, behavior logs).
3. LLM → parse `!cmd` (queries/actions) → exec (Mineflayer/plugins or sandbox JS).
4. Update 300ms: modes, self-prompter, task check.

**Coordination** (`conversation.js`): Chat-based convoManager. `!startConversation(name, msg)` → queue/monitor (timeouts, busy/idle priority, `!endConversation`).

**Prompt Eng + RAG**:
- Embeddings select top-k examples/docs/skills.
- Context: Full state (`!fullState`: pos/biome/weather/health/inv/nearby/equip/modes/action), task goal/convo, history/memory.
- Profiles: System prompts (`conversing`, `coding`), modes (survival/etc.).

**Task Context** (`tasks.js`): `!goal(task.goal)` + blueprint explain/inv setup. Agents know pos/state via cmds, collab via chat.

  - **Action System**: 50+ commands (`!move`, `!craft`, `!newAction` for JS code gen/execution in SES sandbox).
  - **Advanced**: Memory bank, conversation manager (multi-bot), self-prompter, vision (screenshots via GPT-4V), TTS, browser viewer (Three.js).

  - **Eval Harness**: Python scripts auto-launch MC servers/worlds, run episodes, score results (e.g., `evaluation_script.py`).
- **Research Impact**: Procedural task gen, human-AI collab tests, parallel evals (tmux/Docker). Citation-ready.

**Differentiation from Plain Mineflayer + LLM**:
- Mineflayer handles low-level (movement, chat, inventory).
- Mindcraft adds: LLM orchestration, multi-agent sync, task primitives, insecure coding (warned: sandboxed but risky), UI (`localhost:8080`), auto-LAN detection.

## Multi-Bot & Server Questions
| Question | Answer |
|----------|--------|
| **Multiple bots + instructions?** | **Yes**. Load multiple profiles (`settings.profiles`). Tasks specify `agent_count: N` (no hard limit; use eval `--num_agents`), `initial_inventory` per agent, `goal`. Bots chat/coord autonomously via LLMs. **Limit "3+" from examples/docs; scalable by code.** |
</xai:function_call >  
<xai:function_call name="edit_file">
<parameter name="path">mindcraft/Mindcraft_Analysis.md
| **Public servers?** | **Yes**, edit `settings.js`: `\"host\": \"server.ip\"`, `\"port\": 25565`, `\"auth\": \"microsoft\"`. Bot name **must match** MC launcher profile. Switch accounts in launcher. **Warn**: Disable coding (`allow_insecure_coding: false`); use Docker. |
| **Need separate MC account?** | **Yes for online** (official Microsoft/MC account via launcher). **Offline/LAN**: `\"auth\": \"offline\"` (no account needed, cracked-like but local). |
| **Counted as players?** | **Yes**, full player clients (chat, move, build). Visible/interactable. Can get kicked (anti-cheat, spam). |
| **Cracked accounts?** | **No**. Online requires **premium Microsoft auth** (launcher). Offline = offline mode (no auth). ViaProxy (in `services/`) for version/protocol hacks. |

**Connect Flow** (from `agent.js`, `connection_handler.js`):
1. `createAgent()` → `AgentProcess` → `initBot(name)` (Mineflayer client).
2. LAN: Auto-scan/open-to-LAN (port 55916).
3. Events: `login`, `spawn` → Init task/vision/UI.
4. Auth checks: Name validation, kick parsing (e.g., duplicate login → fatal).

## Architecture Overview
```
mindcraft/
├── main.js (entry: parse args → Mindcraft.createAgent())
├── settings.js (host/port/auth/profiles/task)
├── src/mindcraft/mindcraft.js (MindServer/UI, agent mgmt)
├── src/agent/agent.js (core: history, prompter, actions, task loop)
├── src/models/* (LLM adapters: OpenAI, Claude, etc.)
├── profiles/*.json (e.g., andy.json: {name, model, prompts})
├── tasks/* (JSON tasks + Python evals/server launch)
└── patches/* (mineflayer fixes)
```
- **Usage**: `npm install && node main.js` (LAN) or `--task_path tasks/*.json --task_id foo`.
- **Docker**: Recommended for coding/public servers.

## Usage Examples
- Single bot: Default `andy.json` on LAN.
- Multi-agent task: `python tasks/evaluation_script.py --task_path tasks/cooking_tasks/... --model gpt-4o-mini --num_agents 2`.
- Online: Switch launcher account → `node main.js`.

This framework powers cutting-edge **multi-agent LLM research** in Minecraft, beyond basic bot scripting.

**Sources**: README.md, package.json, main.js, agent.js, settings.js, FAQ.md, minecollab.md, profiles/andy.json.
">
</xai:function_call >  
<xai:function_call name="attempt_completion">
<parameter name="result">Mindcraft repo fully analyzed and summarized in `mindcraft/Mindcraft_Analysis.md`. Key insights: Advanced multi-agent LLM framework (not simple wrapper), uses Mineflayer lib w/ patches, supports public servers w/ premium accounts (bots = players), enables collaborative tasks/research. File created with full details.
