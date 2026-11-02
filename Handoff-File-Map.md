# Handoff — file map

## Top level

- `Containerfile` / `Containerfile.base` — the PVE-over-bootc image recipe
 (base built FROM the published `debian-bootc` image).
- `workflows/` — the GitHub Actions callers and the local builder payloads.
- `docs/` — symlink to the sibling wiki clone (`../DaemonCores-VE.wiki`):
 the handoff pages and the tracked engineering plans live there, there is
 no separate tracked docs tree any more.
- `src/`, `assets/` — image payloads and branding.

## workflows/bootc-debs-builder/

- `packages.yml` — the house manifest: one entry per package class
 (`repacked` / `overlay-tree` / `custom`), `variant-env`
 + `variant-source` + `deb-glob` for dedup, `build: |` blocks holding
 pure function calls and data only (no sourcing line, no `set -euo` —
 the builder inherits strict mode).
- `kernel-pve/` — `patches.yml` (XanMod patch URLs for 7.3), `lib/`
 (`kernel-pve-patches.sh` dry-run-first, `kernel-pve-build.sh` variants
 + arm64 cross).
- Per-package directories: overlay trees mirroring the deb tree; modified
 upstream files as git `.patch` at the mirrored path of the patched file;
 `patches.lock.json` at the package root (never shipped).
- `compose2bootc/usr/sbin/`, `pvect-ostree/usr/sbin/` — the patched
 toolchain binaries.
- `pve-cluster/`, `libpve-cluster-api-perl/` — S4 / S3-Perl overlay dirs
 (mirrors of the 9.1.7 debs).
- `pve-cluster-src/` — the pmxcfs C source lane (S1-S3 hunks against the
 upstream git tree, NOT an overlay dir; see its README).

## docs/ (= this wiki, read with the handoff)

- `compose-lxc-proposal.md` — the compose→LXC proposal and the
 pvect-ostree deploy documentation.
- `compose-variant-a-plan.md` — third guest type plan (gated).
- `ci-catchup-plan.md` — image/env/tests stage repair plan.
- `kernel-nvidia-pve-host-plan.md` — PVE kernel + XanMod + host-side
 nvidia lane plan (GO-gated).
- [Handoff-Architecture](Handoff-Architecture) — standing architecture
 reference (former `docs/architecture.md`).
- [Handoff-Decisions](Handoff-Decisions) — decisions plus the long-form
 standing trade-offs (former `docs/justifications.md`).

## Sister repositories

- `DaemonCores-CI` — reusable workflows and `scripts/deb_helpers.sh`,
 `scripts/apply_overlays.sh` (the CI side of this repo's builder).
- `debian-bootc` — the base image this repository builds upon.