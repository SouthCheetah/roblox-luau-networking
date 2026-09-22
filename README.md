# Roblox Client-Server Replication, Luau Scripting & Game Systems

Roblox Client-Server Replication, Luau Scripting & Game Systems — production Agent Skills (roblox, game-dev, animation, shaders, ai-video-gen-kit) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `SouthCheetah/roblox-luau-networking`
- **Skills**: 7 domain-native Agent Skills
- **Stacks**: C++20 / Real-Time Fixed-Timestep Simulation Engine (1), CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines (1), GLSL 450 / HLSL Physically Based Rendering (Cook-Torrance GGX & Specular AA) (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), Roblox Luau / --!strict Server Authority, RemoteEvent Validation & UpdateAsync (1), TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets (1), TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add SouthCheetah/roblox-luau-networking
```

List available skills or install specific skills selectively:

```bash
npx skills add SouthCheetah/roblox-luau-networking --list
npx skills add SouthCheetah/roblox-luau-networking --skill roblox
npx skills add SouthCheetah/roblox-luau-networking --skill roblox --skill game-dev
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`roblox`](./skills/roblox/SKILL.md) | Roblox | Game Development & Luau | Roblox Luau / --!strict Server Authority, RemoteEvent Validation & UpdateAsync | [`check-roblox.mjs`](./skills/roblox/scripts/check-roblox.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill roblox` |
| 2 | [`game-dev`](./skills/game-dev/SKILL.md) | Game Dev | Game Engines & Dev | C++20 / Real-Time Fixed-Timestep Simulation Engine | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill game-dev` |
| 3 | [`animation`](./skills/animation/SKILL.md) | Animation | Motion And Animation | CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill animation` |
| 4 | [`shaders`](./skills/shaders/SKILL.md) | Shaders | Web 3d And Shaders | GLSL 450 / HLSL Physically Based Rendering (Cook-Torrance GGX & Specular AA) | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill shaders` |
| 5 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill ai-video-gen-kit` |
| 6 | [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Claude Agent Kit | AI Agents & Tool Use | TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill claude-agent-kit` |
| 7 | [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Cloudflare Edge Kit | Edge Computing & Serverless | TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx skills add SouthCheetah/roblox-luau-networking --skill cloudflare-edge-kit` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`roblox`](./skills/roblox/SKILL.md) | Production Roblox Luau server engineering enforcing `--!strict` typing, server-authoritative `RemoteEvent` validation, per-player rate limiting, and atomic `DataStoreService:UpdateAsync` saves. | [Architecture](./skills/roblox/references/architecture-rules.md) · [Checklist](./skills/roblox/references/verification-checklist.md) |
| [`game-dev`](./skills/game-dev/SKILL.md) | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clamping, decoupled render interpolation, and zero-allocation hot loops. | [Architecture](./skills/game-dev/references/architecture-rules.md) · [Checklist](./skills/game-dev/references/verification-checklist.md) |
| [`animation`](./skills/animation/SKILL.md) | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, physics-calibrated `linear()` spring curves, scroll-driven timelines, and reduced-motion accessibility. | [Architecture](./skills/animation/references/architecture-rules.md) · [Checklist](./skills/animation/references/verification-checklist.md) |
| [`shaders`](./skills/shaders/SKILL.md) | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`dFdy` geometric specular anti-aliasing, NaN-safe denominators, and low-divergence math. | [Architecture](./skills/shaders/references/architecture-rules.md) · [Checklist](./skills/shaders/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral prompt caching, strict tool allowlists, and token/iteration circuit breakers. | [Architecture](./skills/claude-agent-kit/references/architecture-rules.md) · [Checklist](./skills/claude-agent-kit/references/verification-checklist.md) |
| [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly consistent rate limiting, Cache API edge caching, and non-blocking `ctx.waitUntil` telemetry. | [Architecture](./skills/cloudflare-edge-kit/references/architecture-rules.md) · [Checklist](./skills/cloudflare-edge-kit/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
roblox-luau-networking/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── roblox/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-roblox.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/roblox/scripts/check-roblox.mjs
node skills/roblox/scripts/check-roblox.mjs --json --cwd .
node skills/roblox/scripts/check-roblox.mjs --schema --cwd .
```

## License

MIT — Copyright (c) South Cheetah. See [LICENSE](./LICENSE).
