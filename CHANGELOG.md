# Changelog

## Unreleased

- Added `npins add github --asset` for pinning files attached to GitHub releases (#44). Run `npins upgrade` to update existing pins to format version 9.
- Changed default channel to `nixos-unstable` from `nixpkgs-unstable` to nudge new users into using a better tested unstable branch.

## 0.5.1

- Added `import-lon` to import lockfiles from Lon. (https://github.com/andir/npins/pull/251)
- `import-niv` now supports file/tarball pins. (https://github.com/andir/npins/pull/251)
- `import-flake` now supports file pins. (https://github.com/andir/npins/pull/251)
- Updating container pins no longer downloads the image twice (https://github.com/andir/npins/pull/251)
- Newly created/upgraded [default.nix](https://github.com/andir/npins/blob/0.5.1/libnpins/src/default.nix) will no longer error on mutable `url` pins having long store paths (https://github.com/andir/npins/pull/245 https://github.com/andir/npins/pull/257)
- Updating once again writes resulting changes to stderr even if not from a terminal (https://github.com/andir/npins/issues/254)

## 0.4.2

- Updating once again writes resulting changes to stderr even if not from a terminal (https://github.com/andir/npins/issues/254)

## 0.5.0

- **[Breaking] Support for the "Lockable HTTP Tarball Protocol" has been removed.**
  Instead of checking some HTTP headers, the user must now explicitly specify `--mutable` when adding `tarball` pins.
  Existing locked tarball pins should remain functional just the same as before, no action required.
- Added `npins add url` for pinning plain URLs (files that should not be unpacked as tarballs). Same semantics as `tarball` pins. (https://github.com/andir/npins/pull/223)
- `npins add channel` now takes `--artifact` to pin something other than `nixexprs.tar.xz`, for example `latest-nixos-graphical-x86_64-linux.iso`. (https://github.com/andir/npins/pull/223)
- Added `--plain` to `npins show` display a newline delimated list of pin names (https://github.com/andir/npins/pull/203)
- Added `--exclude` to `npins show` to invert the provided entries to exclude from the complete list (https://github.com/andir/npins/pull/203)
- Basic completions for bash, fish and zsh are now included (https://github.com/andir/npins/pull/203)
- Fish completions will complete pin names where applicable (https://github.com/andir/npins/pull/203)
- `npins` will no longer spawn multiple threads for its runtime (https://github.com/andir/npins/pull/232)
- `npins update` will now error if all the pins it tried to update were non-existent or frozen (https://github.com/andir/npins/pull/191)

## 0.4.1

- `npins show` now accepts a list of pin entries to show instead of always showing the complete list (https://github.com/andir/npins/pull/190)
- Tweaked forge auto-detection for `add git` (https://github.com/andir/npins/pull/202)
- `npins remove` now accepts a list of pin entries to remove instead of just one (https://github.com/andir/npins/pull/203)
- Calls to `nix` when verbosely logging now more concisely and accurately display the command being ran (https://github.com/andir/npins/pull/221)
- `freeze`/`unfreeze` documentation was clarified to indicate more clearly what they do (https://github.com/andir/npins/pull/209)
- Errors from external commands with http request checks will be now shown in the error output (https://github.com/andir/npins/pull/228)
- `import-flake` now shows the name of the pin that caused a error in importing (https://github.com/andir/npins/pull/208)
- Fixed visual glitch where status text was not being cleared properly in `update` and `verify` outputs (https://github.com/andir/npins/pull/187)
- Newly created/upgraded [default.nix](https://github.com/andir/npins/blob/0.4.1/libnpins/src/default.nix) will pass hash to `dockerTools.pullImage` for containers (https://github.com/andir/npins/pull/201)
- Minor comment and help changes (https://github.com/andir/npins/pull/194 https://github.com/andir/npins/pull/212)

## 0.4.0

- Changed the hashes to use the SRI format (https://github.com/andir/npins/pull/139)
- Added Nixpkgs support for fetching pins as proper derivations (https://github.com/andir/npins/pull/153)
  - **[BREAKING] while this was intended to be a backwards-compatible feature, several unfixable regressions have been found since**
- Added `npins get-path`, which is a convenience wrapper around `nix-instantiate --eval -E '(import ./npins).$pin.outPath'` and especially useful for scripting and in lockfile mode. (https://github.com/andir/npins/pull/153)
- Added `npins verify`, which will check that all pins still properly work (https://github.com/andir/npins/pull/182)
- Added `npins add container`, which allows pinning OCI containers (https://github.com/andir/npins/pull/145)
- `npins add git` now automatically detects GitHub, GitLab and Forgejo repositories, including self-hosted ones (https://github.com/andir/npins/pull/179)
- Many many bugfixes

## 0.3.1

- Fixed `npins update` looking weird when having many pins (https://github.com/andir/npins/pull/138)
- Fixed `npins update` touching the lock file even if there were no updates (https://github.com/andir/npins/issues/101)
- Fixed some bugs with lockfile mode where it would still look for a "sources.json"
- Fixed a regression in the CLI argument parsing with `--name` (https://github.com/andir/npins/issues/128, https://github.com/andir/npins/pull/129)
- Fixed the caching for git prefetching, so it won't download twice anymore (https://github.com/andir/npins/pull/132)
- Fixed another CLI glitch (https://github.com/andir/npins/issues/75)

## 0.3.0

- Pins can now be "frozen", which will skip updating them (https://github.com/andir/npins/pull/78)
- `update` command now fetches in parallel (https://github.com/andir/npins/pull/112)
- Added support for fetching git submodules (https://github.com/andir/npins/pull/46)
- Added Forgejo as a supported git forge (https://github.com/andir/npins/pull/95)
- Added support for local development overrides (https://github.com/andir/npins/pull/99)
- Added `tarball` pins (https://github.com/andir/npins/pull/119)
- Added `--lockfile-mode` which will only use the JSON lock file and ignore the `default.nix` (https://github.com/andir/npins/pull/120)
- Fixed `import-flake` command not recognizing default branches (https://github.com/andir/npins/pull/114)

## 0.2.4

- Added `import-flake` command
- Added `--release-prefix` option to filter tags e.g. in monorepos with separately tagged releases
- Fetching git dependencies only downloads them once instead of twice

## 0.2.0 - 0.2.3

- Added support for private GitLab repositories

## 0.1.0

Initial release
