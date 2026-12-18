# 0033 — Remote Multi-Route Servers, Zero-Touch SSH Auto-Setup, Centralized Multi-Server Settings & Thread Snooze

- **Date**: 2026-12-18
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Implemented end-to-end remote `dive-server` connectivity from the GPUI desktop client (`dive-ui`) with **T3-style Multi-Route Environments**, **zero-touch SSH Auto-Setup** cleanly separated from **non-SSH Pair URI** onboarding, **centralized multi-server management** across local and all connected servers, and **thread snooze** with unified sidebar Settle/Snooze controls:

1. **Authenticated Remote Control Plane (`dive-proto`, `dive-auth`, `dive-server`, `dive-cli`)**: Added TCP IPC listening with mandatory constant-time bearer-token authentication (`dive up --remote` / `--listen` / `--remote-token`), Ocean P2P `RpcRequest::Control` forwarding gated by `Capability::Delegate`, and `dive-env://` base64url multi-route pairing bundles (`dive remote info` / `dive remote token`).
2. **T3-Style Multi-Route Environments & Automatic Failover (`dive-ui`)**: Added persistent multi-route `EnvironmentStore` (`0600` `environments.json`) supporting `LocalSocket`, `Tcp`, `SshTunnel` (managed `ssh -N -L` lifecycle with `Drop` cleanup), and `OceanP2p` routes per server, with parallel RTT probing, manual route pinning, and automatic priority failover for both batch RPCs and streaming prompt turns.
3. **Zero-Touch SSH Auto-Setup vs Non-SSH Pair URI (`dive-ui`)**: Split remote onboarding cleanly into two tabs:
   - **`SSH (Auto-Setup)`**: 4-step automated provisioning over SSH (`probe OS/arch/dive/cargo` → reuse existing `dive` / upload matching local binary / stream minimal ~550KB source tarball and compile headless `dive-cli` remotely with live Cargo progress → detach `dive up --listen` → fetch `dive-env://` bundle and register `LAN/Tailscale TCP → SSH Tunnel → Ocean P2P` routes).
   - **`Pair URI`**: Pure non-SSH pairing via `dive-env://...` bundle or direct `host:port` + token (plus optional SSH tunnel only if manually added later), performing zero remote setup.
4. **Centralized Multi-Server Settings (`dive-ui`)**: Added a `Managing Server` switcher bar inside Settings (`Providers`, `Execution`/`Projects`, `Mesh`, `Access`) so the desktop client can inspect and configure providers, models, ACP agents, sandbox defaults, projects, Ocean mesh, and ACL permissions for Local and every connected remote server, plus one-click **`Push to All Connected`** provider syncing across servers.
5. **Thread Snooze & Unified Sidebar Settle/Snooze Controls (`dive-proto`, `dive-store`, `dive-server`, `dive-ui`)**: Added persistent `snoozed_until` timestamps in SQLite with automatic wake-up on expiry or new prompts, a collapsible `Snoozed` sidebar shelf, quick preset snooze popover (`30m`, `1h`, `3h`, `Tomorrow 09:00`, `Next Week`), and a unified `[Clock]` + `[✓ Settle]` hover action pair on sidebar thread cards.

## Key Changes

1. **Layer 0 Contracts (`dive-proto`)**:
   - Added `environment.rs`: `RouteKind` (`LocalSocket`, `Tcp`, `SshTunnel`, `OceanP2p`), `EnvironmentRoute`, `EnvironmentConfig`, `EnvironmentPairingBundle`, `dive-env://` base64url encode/decode, `normalize_tcp_address`, and priority/pinned candidate ordering with unit tests.
   - Extended `rpc.rs`: `LocalIpcRequest::{Authenticate, Ping, GetRemotePairingInfo, SetThreadSnoozed}`, `LocalIpcResponse::{Pong, RemotePairingInfo}`, `Status.remote_listen_addr`, and `RpcRequest::Control` / `RpcResponse::Control`.
   - Extended `thread.rs`: `ThreadSummary::snoozed_until: Option<DateTime<Utc>>` and `is_snoozed(now)`.

2. **Layer 1 Security & Persistence (`dive-auth`, `dive-store`)**:
   - `dive-auth`: Added `generate_remote_token`, `load_or_generate_remote_token` (`0600` persisted token file), and `constant_time_eq` with unit tests.
   - `dive-store`: Added `snoozed_until TEXT` column + idempotent `ALTER TABLE` migration, `EventStore::set_thread_snoozed`, and automatic unsnooze when settling/pinning a thread (plus lifecycle unit tests).

3. **Layer 2 & Layer 3 Daemon (`dive-harness`, `dive-server`)**:
   - `dive-server/src/ipc.rs`: Generalized `handle_ipc_conn<S: AsyncRead + AsyncWrite + Unpin>` across Unix sockets and TCP streams; added `spawn_tcp_ipc_server` enforcing mandatory first-frame `Authenticate` handshake (10s deadline, constant-time token compare, audit logging, `TCP_NODELAY`) and full streaming `SendPromptStream` + disconnect cancellation over TCP; added `call_tcp_ipc`.
   - `dive-server/src/lib.rs`: Added `RemoteAccessInfo` and `remote_pairing_bundle()` auto-discovering LAN/Tailscale IPv4 addresses and Ocean P2P route metadata; added integration test `remote_tcp_requires_auth_and_manages_providers_and_p2p_control_acl`.
   - `dive-server/src/local_ipc.rs` & `rpc.rs`: Wired `Authenticate`, `Ping`, `GetRemotePairingInfo`, `SetThreadSnoozed` (with auto-unsnooze on incoming prompts), extended 300s timeout for `DialRemote` `Control` prompts/model discovery, and gated `RpcRequest::Control` behind `Capability::Delegate` in `PolicyGate`.

4. **Layer 4 CLI & GPUI Desktop App (`dive-cli`, `dive-ui`)**:
   - `dive-cli`: Added `dive up --remote`, `--listen <ADDR>`, `--remote-token <TOKEN>` (and `DIVE_REMOTE_TOKEN` env fallback), `dive remote info`, `dive remote token`, and remote listen address reporting in `dive status`.
   - `dive-ui/src/environments.rs`: Persistent `EnvironmentStore` (`0600` `environments.json`), live connection status & per-route RTT health tracking (`EnvironmentLiveState`, `RouteHealth`), `import_pairing_bundle`, explicit-only `import_ssh_setup` (strictly registers only the SSH route the user connected with — never auto-injecting unrequested LAN IPs or unconfigured Ocean P2P routes), and multi-route CRUD.
   - `dive-ui/src/ssh_setup.rs`: Zero-touch 4-step SSH setup engine supporting live progress reporting, cross-arch remote Cargo builds (`dive-cli` headless only), detached remote daemon startup, and explicit SSH tunnel registration.
   - `dive-ui/src/ipc_client.rs`: `SshTunnelManager` (`~` identity path expansion, `StrictHostKeyChecking=accept-new`, automatic process cleanup on `Drop`), `call_env_batch`, `call_env_streaming`, `probe_route`, and priority failover across routes (with mock TCP failover & auth tests).
   - `dive-ui/src/app/{env_actions.rs, settings_envs.rs, settings.rs, overlays.rs, sidebar.rs, workspace.rs, actions.rs, helpers.rs, mod.rs}`:
     - **Simultaneous Multi-Server Connections & Incremental Startup**: All enabled environments (`Local` + all enabled remote servers) connect and sync concurrently on startup (with immediate parallel local daemon startup, per-environment `syncing_envs` in-flight deduplication, and fast `1.2s` dead TCP route failover). Whichever server responds first immediately clears the sidebar skeleton and renders its sessions while slower servers merge in asynchronously; threads from every connected server merge into one unified sidebar list with transparent per-thread routing on select/settle/snooze/pin/rename/delete, and `⌘N` New Session / Project Picker aggregates projects across all connected servers.
     - **Clean Main Chrome & T3-Inspired Environments Settings**: Removed redundant main-page multi-server chrome (deleted the sidebar environment switcher box, topbar bordered route/latency pill, and `Use`/`Active` workspace switching buttons); kept only quiet per-card `[Server] hostname` metadata and a minimal remote prefix in the topbar. `Settings → Environments` uses a single hairline-divided `SettingsGroup` list, compact `EnvironmentRow` (on/off switch + floating `⋯` action menu), folded-by-default inline `Routes ▸` drawer (`↑`/`↓`/`×` + `+ Add route`), and focused `Add Environment` (`SSH` | `Remote link`) / `Add a route to …` / `Edit` modal dialog.
     - Quiet segmented `Environment` switcher strip across `Providers`, `Execution`/`Projects`, `Mesh`, and `Access` settings tabs (auto-hidden when only Local exists), plus `Push to All Connected` provider sync.
     - Unified `[Clock]` + `[✓ Settle]` hover action controls on thread cards, Snooze preset popover, collapsible `Snoozed` sidebar shelf, and automatic wake-up sweep.

## Verification

- `cargo test -p dive-server -p dive-ui` & `cargo test --workspace`: All unit and integration tests passing with 0 warnings, including:
  - `dive-proto`: `dive-env://` pairing URI round-trip & route ordering tests.
  - `dive-auth`: constant-time token comparison & persisted `0600` token tests.
  - `dive-store`: thread snooze persistence, migration & settle/pin unsnooze tests.
  - `dive-server`: `remote_tcp_requires_auth_and_manages_providers_and_p2p_control_acl` (verifying no unconfigured Ocean P2P route is emitted when `islands` is empty) + 3 `ocean_e2e` integration tests.
  - `dive-ui`: 26/26 passing (including `environments`, `import_ssh_setup_registers_only_explicit_ssh_route`, `ssh_setup`, and mock TCP multi-route failover/auth tests).
- `cargo build -p dive-cli -p dive-ui`: Compiled cleanly with 0 warnings.
