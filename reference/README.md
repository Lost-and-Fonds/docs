# Reference

The current repository map is:

| Area | Repository |
|---|---|
| Primary Rust development application | [stashd](https://github.com/Lost-and-Fonds/stashd) |
| Maintained PHP application | [stashd-core-php](https://github.com/Lost-and-Fonds/stashd-core-php) |
| Contract | [plugin-api](https://github.com/Lost-and-Fonds/plugin-api) |
| Shared Rust wire types/codecs | [stashd-rust-protocol](https://github.com/Lost-and-Fonds/stashd-rust-protocol) |
| PHP SDK | [stashd-php-sdk](https://github.com/Lost-and-Fonds/stashd-php-sdk) |
| Plugin packaging tools | [stashd-packaging](https://github.com/Lost-and-Fonds/stashd-packaging) |
| Jellyfin Broadcast | [jellyfin](https://github.com/Lost-and-Fonds/jellyfin) |
| Plex Broadcast | [plex](https://github.com/Lost-and-Fonds/plex) |
| Podcast Broadcast | [podcast](https://github.com/Lost-and-Fonds/podcast) |
| YouTube Input | [youtube](https://github.com/Lost-and-Fonds/youtube) |

These are ownership links, not a compatibility matrix. Check the selected
release/branch and package manifest against the target host's supported
profile. Existing first-party provider repositories do not imply that their
packages run against Rust Core. See [plugin development](../plugin-development/).

The [historical Wasmtime/Wasm reference](https://github.com/Lost-and-Fonds/stashd-core-php/tree/2f1240ca65034d6aa363bf6090161140c8544e32/reference/wasmtime)
is outside the supported production runtime.
