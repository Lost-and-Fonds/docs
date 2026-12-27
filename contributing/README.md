# Contributing

Keep changes in the repository that owns the behavior. Run that repository's
focused checks first and follow its current agent/contributor instructions.

- Rust Core: [verification journal and reproduction commands](https://github.com/Lost-and-Fonds/stashd/blob/main/docs/verification.md),
  [current Input acceptance](https://github.com/Lost-and-Fonds/stashd/blob/main/docs/acquisition-v020.md)
  and [CI gates](https://github.com/Lost-and-Fonds/stashd/blob/main/docs/acquisition-ci.md).
- Maintained PHP application: start from the
  [PHP repository](https://github.com/Lost-and-Fonds/stashd-core-php) and use
  the testing procedure for the release or branch being changed. PHP test
  results are reference evidence, not evidence that a Rust change works.
- Contracts, SDKs and providers: use their own conformance and fixture
  checks, then verify interoperability against the exact target host profile.
