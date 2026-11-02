# Handoff — features

## What this repository adds on top of debian-bootc

- **bootc-debs-builder** (`workflows/bootc-debs-builder/`): repacked and
 patched Proxmox/Debian packages required by the OSTree runtime, with the
 house manifest model (variants, mirrored overlay trees, patch locks).
 Packages currently covered include pve-manager, qemu-server,
 libpve-storage-perl, libtemplate-perl, ifupdown2, systemd-timesyncd,
 compose2bootc and pvect-ostree payloads.
- **pvect-ostree** (`usr/sbin/pvect-ostree`): publish compose stacks as LXC
 templates on the ostree storage and create bootc guests on the standard
 PVE path — deploy (without `ostree container` builtins), create
 (template alloc + rootfs retarget + composefs mount), `normalise`
 (mp0/mp1/mp2 mapping, ostype unmanaged, network seed),
 `adopt`, `destroy`. Runs on ostree ≥ 2026 where the builtins were
 removed.
- **compose2bootc** (`usr/sbin/compose2bootc`): compose files → quadlets.
 Secrets via `EnvironmentFile=/etc/compose2bootc/<stack>.env` (never
 inline), `entrypoint:` → `Exec=`, smoke test honouring env files,
 volumes, static test-network addresses, AppArmor unconfined, timer
 based auto-updates (watchtower removed by design).
 Shared multi-CT volumes: a top-level volume declared with
 `x-shared: '<storage>:<vol>.qcow2'` binds from the qcowbind plugin
 mounttree (`/mnt/qcowbind/<vol>`) instead of a `/var` local; the
 `SHARED-VOLUMES.txt` sidecar carries the `qcowbind-bind add` commands to
 replay on every CT running the stack (see qcowbind-design.md).
- **Proxmox VE packaging**: bootc-aware ifupdown2 configuration, first-boot
 bridge generation, bootc-status instrumentation of the VE UI/Perl
 surface (pve-manager overlay with Bootc.pm, API2/Bootc{,Status}.pm,
 pvect-bootc CLI), ZFS pools created via API mounted under `/mnt/<pool>`
 (libpve-storage-perl repack).
- **kernel-pve lane** (drafted, not executed): PVE kernel 7.0 sources +
 XanMod patch set (`kernel-pve-patches.sh`, 22 URLs verified live),
 build helper (one tree, successive deb-pkg variants, arm64 cross
 build) behind the DaemonCores-CI reusable `kernel-pve.yml`; debs are
 CI artifacts only — never auto-installed.

## Guest-type variant A (deliberated, gated)

- A true third guest type next to LXC/QEMU ("Bootc Containers"), not a CT
 filter. Implementation directive: copy the working LXC support surface
 from pve-container into proper `PVE::Bootc::*` files and adapt, never
 build from zero. Skeletons are gate-locked (`exit 8` without
 `DC_VARIANT_A_GO=1`); the plan page lives at
 `docs/compose-variant-a-plan.md`.