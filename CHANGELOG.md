# Changelog

All notable changes to familiar are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this crate's pre-1.0 versioning treats minor bumps as the breaking-change signal.

## [Unreleased] - 2026-08-14

### Security

- Network/feed-originated queries now use an untooled, privacy-reduced model turn; trusted daemon code validates and publishes the bounded response.
- `task_offer` handling now binds the claimed servitor identity to the signing feed author.
- Automatic task assignment now fails closed unless `[agent].trusted_servitors` is non-empty and contains the offering servitor. Published-profile and planner-basis verification is mandatory, and the `verify_servitor_profile` opt-out has been removed.
- Discord guild admission now fails closed: an empty `guild_allowlist` admits no guilds and produces a startup warning.
- `rusqlite` 0.31 → 0.43 (same `bundled-sqlcipher-vendored-openssl` linkage, plus `fallible_uint`) moves the bundled SQLCipher from 4.5.3 (SQLite 3.39.4) to 4.20.0 (SQLite 3.54.1), clearing RUSTSEC-2026-0459. Encrypted databases written by the 0.31 build open, read and accept writes in the new one, and the reverse held in a throwaway-database test.

### Changed

- Automatic assignment publishes the RFC 0003 `AssignTaskV1` command (content type `assign_task`) in place of `task_assign`, binding task hash, offer hash, executor, assigner, predecessor, `command_id`, `attempt_id`, and `expires_at`. The daemon tracks the executor's `assign_task_result` and reopens the task when the command is rejected or superseded.

### Fixed

- `published_metadata` now handles SQL `NULL` metadata rows instead of failing during mandatory task-offer verification.

## [0.5.0] - 2026-04-27

### ⚠ Breaking

- **Familiar no longer owns its own signing identity.** The `[identity]` section of `~/.familiar/familiar.toml` and the `IdentityConfig` struct have been removed. Public feed authorship now comes from the local Egregore node, which is the sole network signing principal in the post-reconciliation contract. Existing config files containing an `[identity]` block continue to parse — the section is silently ignored — but the `secret_key` path it pointed at is no longer consulted.
- **`pub mod identity` removed from the crate.** Code that imported `familiar::identity::Identity` should switch to `thallus_core::identity::Identity`. Within familiar's own code paths, the daemon now obtains its routing identifier by calling `EgregoreClient::get_public_id()` against the local node's `GET /v1/identity`.

### Added

- `EgregoreClient::get_public_id()` queries `GET /v1/identity` on the local Egregore node and returns the node's canonical public ID for routing / correlation.
- `README.md`, `CONTRIBUTING.md`, dual `LICENSE-APACHE` / `LICENSE-MIT`, and `.github/workflows/ci.yml`.

### Changed

- `egregore_publish` tool description now reads "publish through the local node. Public feed authorship comes from the local egregore node identity" instead of "Content is signed under your person's identity."
- `familiar init`'s emitted example config no longer contains an `[identity]` block.
- `tests/smoke.rs` no longer generates Ed25519 keypair files during config setup.
- `cargo fmt` sweep across the daemon, channels, hooks, profile, and conversation paths. No semantic changes beyond what's listed above.

## [0.4.0] - prior

Earlier history is preserved in `git log`. Highlights: streaming, hooks, cost tracking, smart compaction, agent communication; runtime depth via profile wiring, heartbeat triggers, and session lifecycle; store schema updates for profile and published task tracking.
