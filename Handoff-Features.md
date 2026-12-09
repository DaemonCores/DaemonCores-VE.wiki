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
  `create` records what a CT needs to be rebuilt (`<vmid>.pct` options and the
  compose source, kept with the stack registry on persistent storage), loads
  the images of the stack, and `redeploy <vmid>` recreates a destroyed CT from
  that record alone (same options, same mounts, env file `root:<service user>`
  `0640`). Limits: `/var` and PVE-allocated volumes come back empty, `create`
  starts then stops the CT to load images (`--no-load-images` skips it),
  `adopt` does not load images, `destroy` removes the registry. A runner
  stack whose smoke test needs bind mounts absent on the host is redeployed
  with `--no-test`.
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
 pvect-bootc CLI); ZFS pools created via API mount under `/mnt/<pool>` (the
 repack lives in the vanilla repository and reaches this image through the base).
- **kernel-pve lane**: MOVED to the vanilla repository with the split
 (R-804) — the 7-flavour lane builds and publishes there; see
 [kernel-nvidia-pve-host-plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan).

## Guest-type variant A (deliberated, gated)

- A true third guest type next to LXC/QEMU ("Bootc Containers"), not a CT
 filter. Implementation directive: copy the working LXC support surface
 from pve-container into proper `PVE::Bootc::*` files and adapt, never
 build from zero. Skeletons are gate-locked (`exit 8` without
 `DC_VARIANT_A_GO=1`); the plan page lives at
 `docs/compose-variant-a-plan.md`.