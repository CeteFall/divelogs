---
id: 0002
date: 2026-12-15
title: Ocean Mesh E2E, Zero-Trust Inference Pool, Local IPC & Sandboxed Coding Harness
status: completed
dive_pr: https://github.com/CeteFall/dive/pull/1
---

# 0002 — Ocean Mesh E2E, Zero-Trust Inference Pool, Local IPC & Sandboxed Coding Harness

## 1. Summary

Following the initial 12-crate workspace bootstrap ([0001](0001-architecture-and-workspace-bootstrap.md)), this milestone delivers a real, end-to-end verifiable core of **Dive**:

- **Island-Relayed Zero-Trust P2P RPC** (`dive-net` + `dive-island` + `dive-server`): Whales dial each other over QUIC + TLS 1.3 (`ALPN_RPC`) purely via user-hosted **Island** relays (`RelayMode::Custom` + `MemoryLookup`, zero external DNS or third-party relays).
- **Ocean Gossip Presence & Splash Events** (`dive-net`): Whales join a shared `OceanId` gossip topic via `iroh-gossip` and broadcast live `WhaleActivity` transitions (`DivingIn`, `DeepThinking`, `Working`, `AwaitingApproval`).
- **DeepSeek-Native Streaming & Caching** (`dive-llm`): Added a pure `SseAccumulator` and `DeepSeekProvider::complete_streaming` supporting incremental `reasoning_content`, `content`, streamed `tool_calls` with tolerant JSON repair, and `prompt_cache_hit_tokens` telemetry.
- **Sandboxed Built-In Coding Toolset** (`dive-harness` + `dive-sandbox` + `dive-workspace`): Added `read_file`, `write_file`, `list_dir`, and `run_command`, all strictly confined to `SandboxPolicy::resolve_contained_path` and secret-scrubbed `SandboxRunner`, plus full Git worktree creation/diff/cleanup verification.
- **Daemon Persistence & Local IPC** (`dive-auth` + `dive-server` + `dive-cli`): Persistent Ed25519 keypairs (`0600` on Unix), SQLite WAL event/audit storage, Unix-domain-socket JSON-lines local IPC (`dive.sock`), and full CLI workflows (`up`, `island`, `ocean`, `peers`, `threads`, `ping`, `status`).

## 2. End-to-End Flow: Island-Relayed Zero-Trust Inference & ACL

```mermaid
sequenceDiagram
    participant B as Whale B (teammate-mac)
    participant I as Dive Island (Zero-Knowledge Relay)
    participant A as Whale A (lab-gpu-whale)
    participant G as dive-auth PolicyGate
    participant L as DeepSeek / vLLM Server

    B->>I: Encrypted QUIC + TLS 1.3 (ALPN /dive/rpc/1)
    I->>A: Forward ciphertext only (opaque EndpointId routing)
    A->>G: Authenticate peer WhaleId & check Capability
    alt RunInference (Capability::Inference granted)
        G-->>A: Allowed (audit_log recorded)
        A->>L: POST /v1/chat/completions
        L-->>A: content + reasoning_content + prompt_cache_hit_tokens
        A-->>B: RpcResponse::Inference(...)
    else ListThreads (Capability::Collaborate NOT granted)
        G-->>A: PermissionDenied (audit_log recorded)
        A-->>B: RpcResponse::Error(PERMISSION_DENIED)
    end
```

## 3. Debugging Writeup: QUIC Bidirectional Stream Shutdown Race

During E2E testing of `island_relayed_zero_trust_inference_acl_and_local_ipc`, the client initially encountered:

```text
Transport("read response failed: read error: connection lost")
```

- **Root Cause**: In `DiveRpcProtocol::accept` (`crates/dive-net/src/lib.rs`), returning `Ok(())` immediately after `send.finish()` caused `iroh::protocol::Router` to drop the `Connection` handle before the remote peer had drained the QUIC response stream over the Island relay.
- **Fix**: Await `connection.closed().await` on the server handler after `send.finish()`, allowing the client to read to EOF and initiate a clean application close (`conn.close(0, b"done")`).

## 4. Verification Matrix (`cargo test` — 19/19 Passing, 0 Warnings)

| Crate / Suite | Tests | Verified Behaviors |
|---|---:|---|
| `dive-proto` | 1 | RPC JSON roundtrip & `WhaleId` byte decoding |
| `dive-auth` | 3 | Ed25519 invite sign/tamper/expiry, `InferenceOnly` ACL isolation, repo scoping & approval state machine |
| `dive-sandbox` | 3 | Parent-traversal escape blocking, API key & SSH env scrubbing, sandboxed execution |
| `dive-workspace` | 1 | Real Git repo `worktree add`, file mutation unified `diff`, `worktree remove` |
| `dive-llm` | 3 | Prefix-cache-stable `BTreeMap` tool ordering, fenced/trailing-comma JSON repair, DeepSeek SSE streaming accumulator |
| `dive-store` | 1 | SQLite WAL append-only event log & audit trail replay |
| `dive-harness` | 2 | Multi-step mock DeepSeek tool loop + built-in `write_file`/`read_file`/`list_dir` containment & escape blocking |
| `dive-net` | 1 | Deterministic Ed25519 `WhaleNetwork` binding with `presets::Minimal` |
| `dive-island` | 1 | Real `iroh-relay` server ephemeral port bind & clean shutdown |
| `dive-server` (unit) | 1 | Direct zero-trust capability enforcement |
| `dive-server` (`ocean_e2e`) | 2 | Full Island-relayed QUIC Inference Pool + ACL denial + local Unix IPC, and Island-relayed `iroh-gossip` Whale Splash presence broadcast |
