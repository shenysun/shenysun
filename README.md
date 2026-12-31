### Hi, I'm shenysun

Full-stack & AI Agent engineer based in Beijing (7 years across **TypeScript**, **Go**, **Node.js**, and **Electron**).  
Currently focused on agent runtimes, deterministic harnesses, context & cost engineering, and reliable long-running task execution.

### Selected Work

- **[skills-manager](https://github.com/shenysun/skills-manager)** (`225★` · `npx skills-manager-cli`)  
  Local-first hub to manage and distribute agent skills across 70+ coding agents (Claude Code, Cursor, Codex, etc.). Tracks resident token cost, detects subdirectory updates, and runs zero-LLM offline CI trigger tests. *Store many skills. Wire few. Don't flood the context.*

- **[bots](https://github.com/shenysun/bots)** (`TypeScript` · `Fastify` · `Drizzle / MySQL` · `Electron` · `5 ADRs`)  
  Multi-bot AI workspace decoupling cloud reasoning (`@anthropic-ai/claude-agent-sdk`) from remote execution targets (E2B cloud sandbox & local desktop host via a reverse Machine Bridge). Built on a multiplexed WebSocket gateway with cursor replay, cross-device in-band approval for side-effect tools, and zero-parser multimodal attachment handoff.

- **[geometry-for-agents](https://github.com/shenysun/geometry-for-agents)** ([Live Demo](https://shenysun.github.io/geometry-for-agents/))  
  Open-source 2D/3D geometry spec editor separating deterministic structure from LLM generation. Authors structured JSON specs as the source of truth so downstream agents generate interactive courseware without geometric distortion.

- **Open Source**  
  Merged custom response language support in [eyaltoledano/claude-task-master#510](https://github.com/eyaltoledano/claude-task-master/pull/510) (`28.6k★`).

### Engineering Principles

- **Harness over hand-patching** — encode conventions, static checks, and verification scripts into the repo so coding agents fail fast and stay reliable on real codebases.
- **Explicit deterministic boundaries** — let models handle reasoning and synthesis; keep state machines, schemas, permissions, and verification assertions deterministic.
- **Honest verification** — single-entry E2E and state verification that records skipped paths explicitly and never allows relaxed assertions to mask failures.

---

Previously worked on large-scale interactive classroom clients and HTML5 game engines (Electron, Vue 3, Cocos, Egret).  
Site: [shenysun.top](https://shenysun.top) · Email: `shenysun@163.com`
