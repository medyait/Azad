# Changelog

All notable AZAD changes are documented here. This project follows Semantic Versioning (`MAJOR.MINOR.PATCH`).

## [1.1.0] - 2026-12-18

### Added
- Cloudflare WARP management integration, including profile provisioning through the pinned `wgcf` utility.
- Xray WireGuard outbound support with per-inbound WARP routing controls.
- Independent system WireGuard management using an isolated `azad-warp` interface and explicit non-default routes.
- Additive SQLite migration for the inbound TLS fingerprint field, preserving existing records.
- Configurable TLS fingerprint selection for Reality links.
- Telegram polling startup handling that clears a previously configured webhook without dropping pending updates.

### Changed
- Updated project attribution to `Saeed`.

### Notes
- This release does not claim a completed x-ui-equivalent redesign of the client editor, plans editor, dashboard, or subscription-link sidebar. Those remain planned UI work and will be recorded in a later release when implemented and tested.
- Existing database, clients, plans, orders, and support records are intended to remain in place during upgrades; always retain a backup before upgrading.

[1.1.0]: https://github.com/medyait/azad/releases/tag/v1.1.0
