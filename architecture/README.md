# Architecture

Stashd keeps the Vault canonical. Broadcasts are disposable, rebuildable views
over preserved assets. Core owns persistence, provenance, fixity, filesystem
authority, jobs, and generic plugin lifecycle. Providers own provider protocols.

The language-neutral contract is maintained in
[`plugin-api`](https://github.com/Lost-and-Fonds/plugin-api). The shared Rust
wire types and codecs live in
[`stashd-rust-protocol`](https://github.com/Lost-and-Fonds/stashd-rust-protocol);
they are not a plugin runtime or an authoring SDK. The PHP authoring surface
and provider implementations live in their own repositories.

The contract describes more worlds than a particular host necessarily
supports. Consult the Rust Core
[Input profile](https://github.com/Lost-and-Fonds/stashd/blob/main/docs/acquisition-v020.md)
for implemented protocol coverage and its proof limits. Native Filesystem
Broadcast evidence does not establish external Broadcast plugin hosting.
