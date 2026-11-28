# starjj

A fast [jujutsu](https://github.com/jj-vcs/jj) prompt segment for
[Starship](https://starship.rs). Shows ancestor bookmarks (with `⇡N`
ahead-counts), state warnings (`(CONFLICT)`, `(DIVERGENT)`, `(HIDDEN)`,
`(IMMUTABLE)`, `(EMPTY)`), and diff metrics (`[changed +added-removed]`).

## Install

With [mise](https://mise.jdx.dev/):

```sh
mise use -g github:dfontana/starjj
```

Prebuilt binaries are available for x86-64 and ARM64 Linux (static musl) and
Apple Silicon macOS.

## Usage

Add to `starship.toml`:

```toml
[custom.jj]
command = "prompt"
format = "$output"
ignore_timeout = true
shell = ["starjj"]
use_stdin = false
when = true
```

## Builds

The [release workflow](.github/workflows/release.yml) tests and builds all
three targets on native GitHub Actions runners with `Cargo.lock` enforced.
Pull requests and manual runs produce artifacts without publishing a release.

## Releasing

1. Update `Cargo.toml` and `Cargo.lock` and land the reviewed change on `main`.
2. From the repository owner's account, push a lightweight `vX.Y.Z` tag on that
   commit to `dfontana/starjj`. The tag must match the Cargo package version
   exactly. Do not move or reuse tags.
3. After all builds pass, the publisher creates a draft, uploads the three
   archives, and publishes only after verifying the asset set.

If publishing fails after creating a draft, inspect the failed run and the
release page. The workflow will not resume an existing draft or overwrite an
existing release. If the release is still a draft, delete **only the draft**
(leave the tag intact), then re-run the failed jobs while the build artifacts
are still available. Do not edit the draft or tag while the publisher is running.
