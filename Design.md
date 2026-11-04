# Design — DaemonCores-VE

## Architecture

DaemonCores-VE turns Proxmox VE into a bootc image: the base layers come
from `debian-bootc` (Debian 13, bootc, ostree, composefs, bootupd,
installer infrastructure) and this repository adds the Proxmox VE
packaging, the bootc-aware guest tooling, and the CI recipe.

```
debian-bootc OCI (published)
 │ Containerfile.base (FROM debian-bootc:latest)
 ▼
DaemonCores-VE image
 ├── debs repacked/patched by workflows/bootc-debs-builder
 │ (provisioned by DaemonCores-CI workflows + deb_helpers)
 ├── compose2bootc / pvect-ostree (patched toolchain)
 ├── pve-manager / qemu-server / libpve-storage-perl overlays
 │ (mirrored .patch trees + patches.lock.json)
 ▼
boot-tested under QEMU (image-tests) → published (release.yml)
```

## The two invariants that shape everything

1. **Immutability.** The root system is read-only bootc; any feature that
 in the past meant "apt install on the host" becomes a package in the
 image, and kernel choices must be baked as separate OCI variants —
 first-boot switching does not exist.
2. **Guests are built, not installed.** A compose stack becomes a podman
 quadlet set inside a bootc guest seeded by pvect-ostree; secrets live
 outside the image (`EnvironmentFile`), and the guest is created
 through the standard PVE path (`pct create` on the ostree storage),
 never by hand-rolled datasets.

## Docs conventions

- The wiki IS the documentation: repository `docs/` is a symlink to
 `../DaemonCores-VE.wiki`. English, British spelling, dated
 `Handoff-Changes.md` entries. The long-form plan documents
 (`docs/ci-catchup-plan.md`, `docs/compose-lxc-proposal.md`,
 `docs/compose-variant-a-plan.md`) live in the wiki as dedicated pages;
 the kernel plan lives in the vanilla wiki
 ([kernel-nvidia-pve-host-plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan));
 the handoff pages carry the state,
 the dev flow, the decisions and the traps.

## The fork image layer

The base layers come from the vanilla [`proxmox-ve-bootc`](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture)
image (`Containerfile.base FROM ghcr.io/daemoncores/proxmox-ve-bootc:latest_${ARCH}`,
upstream chain `debian-bootc → proxmox-ve-bootc → DaemonCores-VE`): the standard PVE
packaging, the repacks (+bootc1), the kernel-pve lane and the pve-cluster fix build all
live in the vanilla repository — the fork consumes them through the base image without
rebuilding a single deb. What this repository adds on top:

- **Packages** (`workflows/bootc-debs-builder/packages.yml`): `pve-manager +dcve2`
 (the vanilla fix set PLUS the fork Bootc API modules and the pvect payload),
 the `ifupdown2 +bootc5` overlay (autoconf + domain-set, the hosts.tpl rendering
 and the networking.service drop-ins), `pvect-ostree` and `compose2bootc`, and
 the `dc-*` host tools: `dc-zramctl` (zram-only swap), `dc-config-zfs` (opt-in:
 the pmxcfs database on a configured ZFS dataset, so host configuration is not
 tied to the operating-system disk), `dc-firewall-seed` (waits for pmxcfs, then
 copies the packaged cluster and node firewall templates into `/etc/pve` — they
 cannot be baked at that path because it becomes a FUSE mount), `dc-gpu-lxc`
 and `fanctl`/`powerctl` (hardware control: they detect available control
 backends, read `/etc/fanctl/` and `/etc/powerctl/`, and must keep unsupported
 write paths disabled).

- **THP profiles (ruling R-804)**: the vanilla images boot
 `transparent_hugepage=never`; the fork ships thin `Containerfile.thpalways-<flavour>`
 twins that remove that karg alone (same kernel and debs — no second build,
 [always] restored).

- **Immutable container workloads.** `pvect-ostree` deploys bootc/OCI content
 through OSTree and composefs for use as an unprivileged Proxmox container root;
 `compose2bootc` converts Compose service definitions into quadlet sets. Every
 container volume is a standard PVE volume allocated through the storage API,
 never a host bind directory: the rootfs and the writable layers (`mp0=/etc`,
 `mp1=/var`, `mp2=/usr/lib/bootc`) are rootdir volumes on the same storage
 (`pvect-ostree migrate` moves legacy binds, gated on a GO for production vmids).
 The per-CT composefs sysroot lives inside the rootfs volume under
 `pvect-ostree/sysroot` and is jetable: `publish`/re-deploy rebuilds it. Seed
 templates are published to `local-btrfs:vztmpl/<stack>.tar.gz` through the
 storage API; the legacy `ostree` plugin storage is retired
 (`pvect-ostree retire`), the plugin type stays installed only for migration reads.