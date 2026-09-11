# Releasing

How a release of the whole AOSP cuttlefish riscv64 stack is cut, versioned, and recorded,
with the purpose to balance solo-dev efficiency (don't rebuild what didn't change) with
release clarity (one authoritative answer to "what is in release X?").

The authority for project basics is the umbrella repo:
<https://github.com/monkey-jsun/aosp-cuttlefish-riscv64>.

## Components

Grouped by how they are versioned, not by importance.

### Ship a versioned binary (with `cf-k3-vX.Y.Z` tag + GitHub release; guest image: plain `vX.Y.Z`)
| component | repo | branch |
|---|---|---|
| K3 host kernel | [linux-6.18-k3](https://github.com/monkey-jsun/linux-6.18-k3) | `cuttlefish-on-k3` |
| u-boot | [u-boot](https://github.com/monkey-jsun/u-boot) | `riscv64` |
| crosvm | [crosvm](https://github.com/monkey-jsun/crosvm) | `riscv64` |
| cuttlefish host tools (`cuttlefish-base` deb) | [android-cuttlefish](https://github.com/monkey-jsun/android-cuttlefish) | `dev/riscv64` |
| cvd host package (`cvd_host_package_riscv64.tar.gz`) | [android-cuttlefish](https://github.com/monkey-jsun/android-cuttlefish) (synthesized from the deb) | `dev/riscv64` |
| AOSP guest image zip | [aosp-cuttlefish-riscv64-addons](https://github.com/monkey-jsun/aosp-cuttlefish-riscv64-addons) (manifest, product, releases; v1.2 and earlier on the umbrella) | `main` |

### Tagged by reference (no binary; tag marks "this state was tested & released")
| component | repo |
|---|---|
| cuttlefish host container | [cuttlefish-host-container](https://github.com/monkey-jsun/cuttlefish-host-container) |
| umbrella (this repo, holds the release BOM) | [aosp-cuttlefish-riscv64](https://github.com/monkey-jsun/aosp-cuttlefish-riscv64) |

### Also published
- Container images to [ghcr.io/monkey-jsun/aosp-cuttlefish-riscv64](https://github.com/monkey-jsun/aosp-cuttlefish-riscv64/pkgs/container/aosp-cuttlefish-riscv64) (URL documented in the umbrella README).

## Versioning — `major.minor.revision` (post v1.2)

- **major** — milestone / breaking change (e.g. the v2 pivot).
- **minor** (`X.Y`) — the **release train / family**. A capability step. Backward-
  referencing (below) operates at this granularity.
- **revision** (`.Z`) — a bug-fix cut. **Per component, independent.** crosvm's
  `.Z` and the deb's `.Z` are separate counters that happen to share the `X.Y`
  family; they are not ranked against each other.

Component tags are `cf-k3-vX.Y.Z`. The umbrella and the add-on repo are single-purpose
and tag plain `vX.Y.Z`. The umbrella release is the single human-facing version and names
a set of component tags (the BOM, below). The guest image's `BUILD_NUMBER` is the add-on
tag, so `ro.build.fingerprint` shows the add-on version, not the umbrella's; the BOM maps
one to the other.

## The release is the umbrella BOM

A "release" = an **umbrella tag** = a **bill of materials** pinning the exact tag
of every component. This is the one authoritative answer to "what is in v1.2.1?"
and makes a release reproducible from a single file.

- Guest side: the manifest already does this —
  [`manifests/aosp-cf-js-baseline.xml`](https://github.com/monkey-jsun/aosp-cuttlefish-riscv64-addons/tree/main/manifests)
  in the add-on repo pins every AOSP + add-on project; the add-on tag selects the version.
  (v1.2 and earlier: [umbrella `manifests/` at the `v1.2` tag](https://github.com/monkey-jsun/aosp-cuttlefish-riscv64/tree/v1.2/manifests).)
- Host side: record the component tags in a companion BOM next to it, e.g.
  `manifests/components-vX.Y.Z.txt`:
  ```
  umbrella      vX.Y.Z
  kernel        cf-k3-vA.B.C
  u-boot        cf-k3-vA.B.C
  crosvm        cf-k3-vA.B.C
  cf deb        cf-k3-vA.B.C
  cvd-host      cf-k3-vA.B.C
  container     vA.B.C
  addons        vA.B.C
  ```

A bug fix is a new component `.Z` + a BOM re-pin + a new umbrella `.Z`. Nothing is
mutated in place.

## Tagging rules

- **Tags are immutable.** A released tag is never re-pointed. Any fix — even one
  line — bumps the affected component's `.Z`; the umbrella re-pins it and cuts a
  new umbrella `.Z`. (Bumping a patch tag is free; mutating a published tag
  destroys traceability.)
- **Backward-referencing is a *minor*-level rule.** The umbrella may pin a
  component from the **same or an older minor**, never a newer one — this is how
  we reuse unchanged, already-built components.
  - OK: umbrella `v1.2` pins kernel `cf-k3-v1.0` (older minor).
  - OK: cf deb `cf-k3-v1.2.1` used to build cvd-host `cf-k3-v1.2.x` (same minor).
  - Not OK: umbrella `v1.2` pinning crosvm `cf-k3-v1.3.0` (newer minor).
- **Within a minor, `.Z`s float independently.** umbrella `v1.2.1` pinning crosvm
  `cf-k3-v1.2.2` is fine — same `v1.2` family, independent patch counters. The BOM
  records the exact `.Z`; no ordering is implied between umbrella and component
  `.Z`.

## Release branches

`.Z` tags are cut on a per-minor **release branch `cf-k3-vX.Y`**, forked from the
component's dev branch. The branch isolates a patch from ongoing dev: `v1.2.5` is
"the `v1.2` line + fixes," not a slice of in-flight `v1.3`.

Create the branch **lazily** — the first time a `.Z` patch is needed *after dev has
diverged* from the release, forking from the `vX.Y.0` tag. If dev has not moved
past what the minor needs, tag on dev until it does. So the active components
(cf deb, cvd-host, container) get release branches when a real patch requires
isolation; rarely-patched ones (kernel, u-boot, crosvm) usually just roll to a new
minor and never branch.

## Build / test / release / tag order

Dependency order for a from-scratch cut. **Build only what changed; otherwise
re-pin the existing tag** (backward-referencing).

1. K3 host kernel — tag + release deb
2. u-boot — tag + release
3. crosvm — tag + release
4. cf deb — tag + release
5. cvd host package — tag + release (synthesized from the cf deb)
6. AOSP guest image zip — build from the add-on repo; commit the product changes, then
   commit the `repo manifest -r` snapshot (the manifest cannot pin the commit that
   contains it); tag that second commit `vX.Y.Z` and release the zip on it
7. test + tag the cuttlefish host container
8. publish container images to ghcr
9. write the BOM + release notes, tag the umbrella

## Pre-release testing

TODO. Needs a real process for validating a release while neighboring components
are themselves still pre-release — i.e. building/testing WIP components against
each other before any of them is tagged (the "fancy flags" workflow). Write this
up separately.
