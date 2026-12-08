# Stashd repository transition

The maintained PHP implementation is now at
[Lost-and-Fonds/stashd-core-php](https://github.com/Lost-and-Fonds/stashd-core-php).
Its history, issues, pull requests and releases remain in that repository.
The PHP repository remains public during the transition.

The primary Rust development application is now public at
[Lost-and-Fonds/stashd](https://github.com/Lost-and-Fonds/stashd). This
does not migrate existing PHP installations or certify Rust for production
deployment.

Existing PHP installations should keep their PHP configuration, data and
release artifacts. The `ghcr.io/lost-and-fonds/stashd` image remains PHP. If
your Git remote, deployment script, Composer lockfile or source download
references PHP at `Lost-and-Fonds/stashd`, use `Lost-and-Fonds/stashd-core-php`
for PHP. Contact the maintainers if your installation needs anonymous GitHub
source or release access after the planned PHP visibility change.

The original `Lost-and-Fonds/stashd` URL now points to Rust. Old PHP issue
and pull request links can point to unrelated records with the same number.
For historical PHP issues, PRs, commits and releases, use the PHP repository
explicitly and check the title or commit identity.
