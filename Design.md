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
 `docs/compose-variant-a-plan.md`, `docs/kernel-nvidia-pve-host-plan.md`)
 live in the wiki as dedicated pages; the handoff pages carry the state,
 the dev flow, the decisions and the traps.