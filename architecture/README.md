# Architecture

Stashd keeps the Vault canonical. Broadcasts are disposable, rebuildable views
over preserved assets. Core owns persistence, provenance, fixity, filesystem
authority, jobs, and generic plugin lifecycle. Providers own provider protocols.

The language-neutral contract is maintained in
[`plugin-api`](https://github.com/Lost-and-Fonds/plugin-api), the PHP authoring
surface in [`stashd-php-sdk`](https://github.com/Lost-and-Fonds/stashd-php-sdk),
and provider implementations in their own repositories. The contract describes
more worlds than a particular host necessarily supports.
