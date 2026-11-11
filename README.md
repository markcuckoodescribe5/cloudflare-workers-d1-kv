# Edge-Native APIs on Cloudflare Workers with Turso, Webhooks & WASM

Edge-Native APIs on Cloudflare Workers with Turso, Webhooks & WASM — production Agent Skills (cloudflare-edge-kit, cloudflare-workers, turso, webhooks, wasm) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `markcuckoodescribe5/cloudflare-workers-d1-kv`
- **Skills**: 8 domain-native Agent Skills
- **Stacks**: Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), TypeScript / @libsql/client Embedded Replicas, Read-Your-Writes Sync & Atomic Batches (1), TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets (1), TypeScript / Cloudflare Workers Runtime (`ExportedHandler`, Web Crypto, Cache API & KV) (1), TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil (1), TypeScript / Raw-Body HMAC-SHA256 Signatures, Replay Windows & Idempotent Deduplication (1), WebAssembly / Rust `wasm-bindgen`, Zero-Copy Linear Memory Buffers & Checked Bounds (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv
```

List available skills or install specific skills selectively:

```bash
npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --list
npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill cloudflare-edge-kit
npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill cloudflare-edge-kit --skill cloudflare-workers
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Cloudflare Edge Kit | Edge Computing & Serverless | TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill cloudflare-edge-kit` |
| 2 | [`cloudflare-workers`](./skills/cloudflare-workers/SKILL.md) | Cloudflare Workers | Edge & Serverless Cloud | TypeScript / Cloudflare Workers Runtime (`ExportedHandler`, Web Crypto, Cache API & KV) | [`check-cloudflare-workers.mjs`](./skills/cloudflare-workers/scripts/check-cloudflare-workers.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill cloudflare-workers` |
| 3 | [`turso`](./skills/turso/SKILL.md) | Turso | Edge And Serverless Databases | TypeScript / @libsql/client Embedded Replicas, Read-Your-Writes Sync & Atomic Batches | [`check-turso.mjs`](./skills/turso/scripts/check-turso.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill turso` |
| 4 | [`webhooks`](./skills/webhooks/SKILL.md) | Webhooks | Event-Driven API Patterns | TypeScript / Raw-Body HMAC-SHA256 Signatures, Replay Windows & Idempotent Deduplication | [`check-webhooks.mjs`](./skills/webhooks/scripts/check-webhooks.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill webhooks` |
| 5 | [`wasm`](./skills/wasm/SKILL.md) | WebAssembly | Web Runtime & Build Tools | WebAssembly / Rust `wasm-bindgen`, Zero-Copy Linear Memory Buffers & Checked Bounds | [`check-wasm.mjs`](./skills/wasm/scripts/check-wasm.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill wasm` |
| 6 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill ai-video-gen-kit` |
| 7 | [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Claude Agent Kit | AI Agents & Tool Use | TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill claude-agent-kit` |
| 8 | [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Cursor Rules Hub | AI Coding Workflows & Rules | Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx skills add markcuckoodescribe5/cloudflare-workers-d1-kv --skill cursor-rules-hub` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly consistent rate limiting, Cache API edge caching, and non-blocking `ctx.waitUntil` telemetry. | [Architecture](./skills/cloudflare-edge-kit/references/architecture-rules.md) · [Checklist](./skills/cloudflare-edge-kit/references/verification-checklist.md) |
| [`cloudflare-workers`](./skills/cloudflare-workers/SKILL.md) | Production Cloudflare Workers edge engineering using WinterCG Web Standards, Web Crypto HMAC verification, per-request Env bindings, normalized Cache API keys, bounded upstream timeouts, and `ctx.waitUntil` telemetry. | [Architecture](./skills/cloudflare-workers/references/architecture-rules.md) · [Checklist](./skills/cloudflare-workers/references/verification-checklist.md) |
| [`turso`](./skills/turso/SKILL.md) | Production Turso and libSQL engineering covering local embedded replicas with microsecond reads, explicit `client.sync()` watermarks, parameterized queries, and atomic multi-statement write batches. | [Architecture](./skills/turso/references/architecture-rules.md) · [Checklist](./skills/turso/references/verification-checklist.md) |
| [`webhooks`](./skills/webhooks/SKILL.md) | Production webhook ingestion and delivery engineering covering raw-body HMAC-SHA256 verification, constant-time dual-secret rotation, replay-timestamp windows, and atomic idempotent queueing. | [Architecture](./skills/webhooks/references/architecture-rules.md) · [Checklist](./skills/webhooks/references/verification-checklist.md) |
| [`wasm`](./skills/wasm/SKILL.md) | Production WebAssembly modules authored in Rust with `wasm-bindgen`, zero-copy `Uint8Array` linear-memory views, overflow-checked dimension guards, explicit lifetime teardown, and lean `.wasm` binary budgets. | [Architecture](./skills/wasm/references/architecture-rules.md) · [Checklist](./skills/wasm/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral prompt caching, strict tool allowlists, and token/iteration circuit breakers. | [Architecture](./skills/claude-agent-kit/references/architecture-rules.md) · [Checklist](./skills/claude-agent-kit/references/verification-checklist.md) |
| [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enforceable architectural invariants, and deterministic post-edit verification gates. | [Architecture](./skills/cursor-rules-hub/references/architecture-rules.md) · [Checklist](./skills/cursor-rules-hub/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
cloudflare-workers-d1-kv/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── cloudflare-edge-kit/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-cloudflare-edge-kit.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs
node skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json --cwd .
node skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Mark Cuckoo Describe. See [LICENSE](./LICENSE).
