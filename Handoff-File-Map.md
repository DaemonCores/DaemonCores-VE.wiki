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
- `kernel-pve/` — `kconfig/` data (x86-common, per-flavour levels and the
 transverse GPU config sets, consumed by the native `patches:` key of the
 kernel-pve entry; the former `patches.yml` mirror file is gone —
 owner order 2026-11-03).
- Per-package directories: overlay trees mirroring the deb tree; modified
 upstream files as git `.patch` at the mirrored path of the patched file;
 removed upstream files as empty `<mirror path>.delete` markers (still
 drift-guarded). `patches.lock.json` is git-ignored lane metadata — build
 input only for `deb_source_build` (`pve-cluster-src`, kept by explicit
 exception in `.gitignore`).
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
- [Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture) — standing architecture
 reference (former `docs/architecture.md`).
- [Handoff-Decisions](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Decisions) — decisions plus the long-form
 standing trade-offs (former `docs/justifications.md`).

## Sister repositories

- `DaemonCores-CI` — reusable workflows and `scripts/deb_helpers.sh`,
 `scripts/apply_overlays.sh` (the CI side of this repo's builder).
- `debian-bootc` — the base image this repository builds upon.