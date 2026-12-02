# The signed Tilanux APT repository

This repository is the **deployment host** of Tilanux's signed package
archive, served by GitHub Pages at:

**https://tilanux.github.io/apt**

It holds no source of its own. The archive — every package, index,
DEP-11 catalog, signature and manifest — is built, signed and verified
by the pipeline of the canonical repository,
[Tilanux/tilanux](https://github.com/Tilanux/tilanux), which publishes
here and to its versioned `packages-*` snapshot releases. The `gh-pages`
branch is the deployed artifact, replaced wholesale by each publication.

To use the archive on a Debian 13 (trixie) system, install the
`tilanux-archive-keyring` package and add the source, or use the
`tilanux-desktop` metapackage, which ships the configured source
itself. See the distribution's website for the current instructions.
