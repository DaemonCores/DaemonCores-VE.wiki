# Handoff — file map

## Top level

- `Containerfile` / `Containerfile.base` — the fork image recipe
 (base FROM the published vanilla `proxmox-ve-bootc` image).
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
- Per-package directories: overlay trees mirroring the deb tree; modified
 upstream files as git `.patch` at the mirrored path of the patched file;
 removed upstream files as empty `<mirror path>.delete` markers (still
 drift-guarded). `patches.lock.json` is git-ignored lane metadata — build
 input only for `deb_source_build` (`pve-cluster-src`, kept by explicit
 exception in `.gitignore`).
- `compose2bootc/usr/sbin/`, `pvect-ostree/usr/sbin/` — the patched
 toolchain binaries.
- `pve-manager/`, `ifupdown2/`, `preinstall/` — the fork overlay trees.
 The vanilla repacks, the kernel-pve lane and the pve-cluster fix build
 (source-build class) live in the vanilla `proxmox-ve-bootc` repository.

## docs/ (= this wiki, read with the handoff)

- `compose-lxc-proposal.md` — the compose→LXC proposal and the
 pvect-ostree deploy documentation.
- `compose-variant-a-plan.md` — third guest type plan (gated).
- `ci-catchup-plan.md` — image/env/tests stage repair plan.
- [kernel-nvidia-pve-host-plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan)
 — the PVE kernel + XanMod lane plan (built and published in the vanilla
 repository).
- [Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture) — standing architecture
 reference (former `docs/architecture.md`).
- [Handoff-Decisions](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Decisions) — decisions plus the long-form
 standing trade-offs (former `docs/justifications.md`).

## Sister repositories

- `DaemonCores-CI` — reusable workflows and `scripts/deb_helpers.sh`,
 `scripts/apply_overlays.sh` (the CI side of this repo's builder).
- `proxmox-ve-bootc` — the vanilla base image this repository builds upon
 (which itself builds on `debian-bootc`).