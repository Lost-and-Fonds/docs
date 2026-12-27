# Plugin development

Start with the [`plugin-api`](https://github.com/Lost-and-Fonds/plugin-api)
contract for the version you target and the host's supported profile. Rust
Core documents its current Input support in the
[v0.20 profile](https://github.com/Lost-and-Fonds/stashd/blob/main/docs/acquisition-v020.md).

Canonical native packages use a root `stashd-plugin.json`; follow the
[package contract](https://github.com/Lost-and-Fonds/plugin-api/blob/v0.20.0/protocol/plugin-package.md)
for the complete layout. Older providers use `stashd-plugin/plugin.json`
and older SDK/API versions. Packing either layout does not convert it to
the other contract or establish compatibility with Rust Core.

The published [PHP SDK v0.4.0](https://github.com/Lost-and-Fonds/stashd-php-sdk/releases/tag/v0.4.0)
provides the independent v0.19 Input fixture used by Core. Its default
branch and older provider dependencies must not be assumed to target the
current v0.20 host profile. The shared
[Rust protocol crate](https://github.com/Lost-and-Fonds/stashd-rust-protocol)
supplies wire types/codecs, not a complete Rust authoring SDK.

Providers remain independent of Core source. Their own fixtures and focused
tests belong in their repositories; host lifecycle, persistence and real
plugin-process interoperability checks belong in Core. Verify the exact
contract, SDK version, package revision and host capability together.
