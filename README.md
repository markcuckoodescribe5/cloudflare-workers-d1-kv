# Cloudflare Workers D1 Kv

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-markcuckoodescribe5%2Fcloudflare-workers-d1-kv-0A66C2?logo=github)](https://skills.sh/markcuckoodescribe5/cloudflare-workers-d1-kv)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/markcuckoodescribe5/cloudflare-workers-d1-kv)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/markcuckoodescribe5/cloudflare-workers-d1-kv)

Production-ready AI coding agent skills for **Cloudflare Workers D1 Kv** (`cloudflare-edge-kit`, `cloudflare-workers`, `turso`, `webhooks`, `wasm`, `ai-video-gen-kit`, `claude-agent-kit`, `cursor-rules-hub`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@cloudflare-edge-kit -y && node .agents/skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv -y && node .agents/skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json
npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill cloudflare-edge-kit --skill cloudflare-workers -y && node .agents/skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md)** | Edge Computing & Serverless | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@cloudflare-edge-kit -y && node .agents/skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json` | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly cons... |
| 2 | **[`cloudflare-workers`](./skills/cloudflare-workers/SKILL.md)** | Edge & Serverless Cloud | [`check-cloudflare-workers.mjs`](./skills/cloudflare-workers/scripts/check-cloudflare-workers.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@cloudflare-workers -y && node .agents/skills/cloudflare-workers/scripts/check-cloudflare-workers.mjs --json` | Production Cloudflare Workers edge engineering using WinterCG Web Standards, Web Crypto HMAC verification, per-requ... |
| 3 | **[`turso`](./skills/turso/SKILL.md)** | Edge And Serverless Databases | [`check-turso.mjs`](./skills/turso/scripts/check-turso.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@turso -y && node .agents/skills/turso/scripts/check-turso.mjs --json` | Production Turso and libSQL engineering covering local embedded replicas with microsecond reads, explicit `client.s... |
| 4 | **[`webhooks`](./skills/webhooks/SKILL.md)** | Event-Driven API Patterns | [`check-webhooks.mjs`](./skills/webhooks/scripts/check-webhooks.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@webhooks -y && node .agents/skills/webhooks/scripts/check-webhooks.mjs --json` | Production webhook ingestion and delivery engineering covering raw-body HMAC-SHA256 verification, constant-time dua... |
| 5 | **[`wasm`](./skills/wasm/SKILL.md)** | Web Runtime & Build Tools | [`check-wasm.mjs`](./skills/wasm/scripts/check-wasm.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@wasm -y && node .agents/skills/wasm/scripts/check-wasm.mjs --json` | Production WebAssembly modules authored in Rust with `wasm-bindgen`, zero-copy `Uint8Array` linear-memory views, ov... |
| 6 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@ai-video-gen-kit -y && node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 7 | **[`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md)** | AI Agents & Tool Use | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@claude-agent-kit -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json` | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral pr... |
| 8 | **[`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md)** | AI Coding Workflows & Rules | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx -y skills add markcuckoodescribe5/cloudflare-workers-d1-kv@cursor-rules-hub -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json` | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enfo... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json
node skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
