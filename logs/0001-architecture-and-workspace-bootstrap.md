---
id: 0001
date: 2026-12-15
title: Architecture Design & Cargo Workspace Bootstrap
status: active
dive_pr: https://github.com/CeteFall/dive/pull/1
---

# 0001 — Architecture Design & Cargo Workspace Bootstrap

## 1. Context & Motivation

`dive` is an open-source, multiplayer-native coding agent harness inspired by T3 Code's clean daemon/UI separation, structured event streams, and worktree-first ergonomics, while targeting two distinct gaps in the ecosystem:

1. **Multiplayer Mesh-Native Collaboration ("Ocean")**:
   - Instead of a strictly single-machine or single-user-to-VPS model, multiple developers' local daemons and lab/GPU servers can join a shared encrypted network (**Ocean**).
   - Enables multiplayer threads (co-driving & reviewing a live agent thread), shared **Inference Pools** (exposing a lab vLLM/SGLang DeepSeek endpoint across the Ocean without exposing shell/file access), and explicitly approved cross-machine task delegation.
2. **DeepSeek-Native Open-Source Harness**:
   - First-class handling of DeepSeek's `reasoning_content` stream (including multi-turn reasoning stripping to preserve token budget and quality).
   - Prefix-cache-stable prompt & tool schema assembly to maximize DeepSeek prompt cache hits.
   - Tool-call JSON tolerance/repair for self-hosted open-weight servers (vLLM/SGLang/Ollama).
   - Low-cost multi-worktree parallel exploration ("Pod").
   - Subtle, cohesive **whale & ocean** identity: a pixel-art Ocean Pool where a whale dives in with a splash when a peer joins, dives and bubbles while DeepSeek is reasoning, and surfaces while executing tools or awaiting approval.

## 2. Core Terminology

| Term | Meaning |
|---|---|
| **Dive** | The product & CLI (`dive up`, `dive island`, `dive ocean create|join`) |
| **Ocean** | An E2E-encrypted peer-to-peer mesh network for a team, lab, or personal fleet |
| **Whale** | A running `dive-server` daemon instance identified by an Ed25519 `WhaleId` |
| **Island** | A user-deployable relay node (`dive-island`) that forwards encrypted traffic across NATs without visibility into plaintext payloads |
| **Pod** | Coordinated parallel agents / worktrees or collaborators working on a shared task |

Standard engineering nouns (`Thread`, `Turn`, `Worktree`, `Diff`, `Tool`, `MCP`) remain unchanged to avoid unnecessary cognitive overhead.

## 3. Key Architectural Decisions

### ADR-1: Networking via `iroh` + `iroh-gossip` + Custom `Island` Relays
- **Decision**: Use `iroh` (QUIC + TLS 1.3 + NAT hole-punching) and `iroh-gossip` instead of kernel-space WireGuard.
- **Rationale**:
  - Pure userspace: zero `root` / `CAP_NET_ADMIN` requirement and no host routing table mutation.
  - Custom relays ("Islands") plug directly into `iroh-relay` via `RelayMode::Custom`.
  - Zero-knowledge relay: TLS 1.3 terminates on the peer Whales; Islands only see destination `EndpointId`s and ciphertext.
  - Application-layer ALPN routing shrinks attack surface compared to an L3 VPN.

### ADR-2: Zero-Trust Capability Boundary (`dive-net` → `dive-auth` → Services)
- **Decision**: Network membership in an Ocean NEVER implies shell or filesystem execution rights.
- **Capability Tiers**:
  - `Presence`: View Ocean roster, online status, and whale animation states (default).
  - `Inference`: Call shared LLM endpoints exposed by an Inference Whale (physically isolated from workspace/sandbox).
  - `Collaborate`: View and co-drive shared Threads; local tool execution still requires host approval.
  - `Delegate`: Run scoped commands/tasks inside an isolated Git worktree and `dive-sandbox` with host policy & approval gates.

### ADR-3: Full-Stack Rust with Independent GPUI Desktop Client
- **Decision**: Build the entire workspace in Rust, with `dive-ui` using Zed's standalone `gpui` crate.
- **Rationale**:
  - Shared `dive-proto` Rust types across daemon, CLI, and UI with zero schema drift.
  - 120 FPS GPU-accelerated `canvas` rendering makes pixel-art Ocean Pool animations crisp and lightweight.
  - `dive-ui` is strictly isolated in Layer 4 as a thin RPC client so core crates never compile or depend on GPUI.

## 4. Layered Cargo Workspace Topology (DAG)

```text
Layer 4 (Thin Clients):   dive-cli, dive-ui (GPUI)
                                │
Layer 3 (Binaries/Host):  dive-server, dive-island
                                │
Layer 2 (Orchestration):  dive-harness (pure logic, trait-injected)
                                │
Layer 1 (Primitives):     dive-net | dive-auth | dive-sandbox | dive-workspace | dive-llm | dive-store
                                │
Layer 0 (Contracts):      dive-proto
```

Strict dependency rules:
1. Layer 0 (`dive-proto`) has only lightweight serialization/ID/time dependencies.
2. Layer 1 crates depend ONLY on `dive-proto` (never on each other).
3. Layer 2 (`dive-harness`) depends only on `dive-proto` and traits defined for LLM/Sandbox/Workspace/Store — never directly on OS processes or sockets.
4. Layer 3 (`dive-server`) wires all layers together and enforces `dive-auth` on every remote `dive-net` request.
5. Layer 4 (`dive-cli`, `dive-ui`) communicates with `dive-server` solely through `dive-proto` contracts.

## 5. Bootstrap Deliverables (Milestone 0)

- [x] Establish cross-repo devlogs & PR referencing rules (`AGENTS.md` in both `dive` and `divelogs`).
- [x] Scaffold the 12-crate DAG Cargo Workspace in `CeteFall/dive`.
- [x] Implement initial working foundations and unit tests for Layers 0–2 (`dive-proto`, `dive-auth`, `dive-sandbox`, `dive-workspace`, `dive-llm`, `dive-store`, `dive-net`, `dive-harness`).
- [x] Implement Layer 3–4 entrypoints (`dive-island`, `dive-server`, `dive-cli`, and initial `dive-ui` GPUI Ocean Pool prototype).
- [x] Verify clean compilation and passing `cargo test` across all 11 core/daemon/CLI crates (`14/14` unit tests passing, 0 warnings).

## 6. Engineering Notes from Bootstrap Verification

1. **Self-Sovereign Iroh 1.7 Networking**:
   - Using `Endpoint::builder(presets::Minimal)` installs the TLS crypto provider (`ring`) without binding to third-party Number 0 DNS/relay infrastructure when custom **Islands** (`RelayMode::Custom`) or local-only mode (`RelayMode::Disabled`) are selected.
2. **GPUI 0.3.0 Isolation & Toolchain Requirements**:
   - `gpui 0.3.0` splits platform entry into `gpui_platform 0.3.0`.
   - On macOS, compiling `dive-ui` requires:
     - Xcode Metal Toolchain (`xcodebuild -downloadComponent MetalToolchain`) for `gpui_platform_apple` Metal shaders.
     - A Rust toolchain with `str::trim_prefix` stabilized (used by `gpui-macros 0.3.0`).
   - Because `dive-ui` is strictly isolated in Layer 4 and omitted from Cargo `default-members`, all 11 core/daemon/CLI crates (`cargo test`) build and run cleanly on headless Linux GPU servers, macOS without MetalToolchain, and CI.
