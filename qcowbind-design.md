# qcowbind — shared and per-CT LXC/KVM volumes as qcow2 images (design, v2)

## Decision (lead, 2026-10-30 — v2 arbitration)

Volumes needed by one or several LXC containers (and, since the 30/10
complementary arbitration, by KVM VMs) live as **qcow2 images on a Proxmox
dataset-backed storage**:

- the **qcow2 IS the volume** — it is the only format where a shrink really
 returns space to the pool (`qemu-img convert --sparse` / `qemu-img
 sparsify`); a ZFS **refquota never reclaims** anything even after deletions;
- the **ZFS dataset is only the container**: pool-level compression and
 pool-level snapshots keep applying (SSD-600G-VM-DISKS pool, recordsize=64k);
- the mount model is **host-side**: the qcow2 is mounted on the host
 (`qemu-nbd`), then bind-mounted into **N** containers (and exposed to VMs
 through virtiofs). Never mounted inside a single container.

## Two volume formats (v2, neutral naming)

No workload suffix (`-ia`, `-gaming`, …) in any format, plugin, volume or
storage name. Two formats only:

| | `qcow` | `share` |
|---|---|---|
| Volume file | `<name>.qcow` (content: qcow2) | `<name>.share` (content: qcow2) |
| Consumer | exactly ONE LXC | N LXCs **and** N KVM VMs (virtiofs) |
| Size source | the CT configuration (`rootfs`/`mpX: …,size=`) | the VOLUME (sidecar) — **never** a CT or VM conf |
| Resize | standard `pct resize`; shrink = plugin-side convert+swap when unmounted/unbound | once, plugin-side (`qcowbind-resize`) — the single resize point applies to every consumer |
| Multi-writer | no (one-CT bind guard) | yes, by design (shared CI scratch: the point) |

Rationale: a shared volume whose size were written in every consumer's
configuration would diverge the moment two consumers resized it. A share
therefore carries its size ONCE, at the volume level; `pct resize` on a
share is refused by the plugin, and the bind helper refuses any
CT-conf `size=` for one.

The v1 single grammar (`qb-<name>.qcow2`) is refused: both v2 formats are
neutral and self-describing.

## Why a storage plugin

Native UI, no CLI choreography: every lifecycle operation runs through the
standard PVE storage plugin hooks. Prototype:
`PVE::Storage::Custom::QcowBindPlugin` (type `qcowbind`, content
`images`+`rootdir`, formats `qcow`+`share`), shipped in the DaemonCores-VE
deb lane at `workflows/bootc-debs-builder/qcowbind/`, with sandboxed spec
tests (`t/run-tests.sh`, stubbed PVE — nothing touches a real host).

## Hook mapping (native UI)

| UI action | Plugin hook | Behaviour |
|---|---|---|
| Create volume | `alloc_image` | `qemu-img create -f qcow2` + sidecar `<name>.qbind.json` (records format, size, owner, bind list, VM shares) |
| Destroy volume | `free_image` | refuses while bound to a CT or attached as a VM disk; unmounts, disconnects the nbd, removes the file |
| Resize volume | `resize_volume` | **grow**: `qemu-img resize` (safe while mounted). **shrink**: FS shrunk inside, all CTs unbound, volume unmounted, then `qemu-img convert -O qcow2 --sparse` + `resize` + swap — the only path that actually returns blocks |
| CT start / attach | `activate_volume` | `qemu-nbd --connect=/dev/nbdX --read-only=off` + FS mount at `mountdir/<vol>` |
| CT stop | `deactivate_volume` | best-effort umount + `qemu-nbd --disconnect` (only when nothing is bound) |

Volume grammar: `<name>.qcow` / `<name>.share`, **no vmid embedded** —
`path()` exposes the host MOUNTPOINT (like dir storages: this is what PVE
binds natively for mp volumes); the raw image path stays internal
(`_image_path`), used by alloc/resize/sidecar/guards only. vmid-scoped
listing and vzdump do not apply (deliberate, documented deviation).

## Multi-CT attach

The plugin owns the host-side mount and exposes the mountpoint. Attaching
into containers:

```
qcowbind-bind add 121 qco:data.share /var/data
qcowbind-bind add 122 qco:data.share /var/data
qcowbind-bind drop 121 /var/data
# per-CT volume with its size in the CT conf:
qcowbind-bind add 121 qco:ci-tmp.qcow /var/tmp 5G # → mp0: qco:ci-tmp.qcow,mp=/var/tmp,size=5G
```

`lxc.mount.entry` line written for binds without size; an mp line with the
size for per-CT qcow volumes (PVE then binds from the plugin mountpoint —
no double bind). `pct resize` drives the size of qcow volumes; the one
resize point of a share is `qcowbind-resize <storeid>:<name>.share <size>`
(the helper marks the call with `QCOWBIND_DIRECT_RESIZE=1`; the plugin
refuses any other caller).

## VM face — virtiofs (v2 arbitration)

A share is consumable by KVM VMs **without** the qcow2 ever being a VM
disk: the VM mounts the SAME host kernel filesystem via virtiofs.

```
qcowbind-bind vm-add 201 qco:data.share data-share
# → qm set 201 -virtiofs0 data-share=/mnt/qcowbind/data
qcowbind-bind vm-drop 201 data-share
```

- one host-side mount (qemu-nbd + FS mount) feeds every consumer — VM and
 CTs see the same content; coherent by construction;
- deployment note (GO-gated): requires `virtiofsd` on the PVE host and a
 qemu-server build carrying the virtiofs VM attribute — to verify on the
 custom PVE at deployment; the guest mounts the tag
 (`mount -t virtiofs data-share /data`).

## Guards

1. **No VM-disk attach, ever; virtiofs only for VMs.**
 `_vm_refs()` scans `/etc/pve/qemu-server/*.conf` and classifies
 references: a `scsi/virtio/sata/ide` line carrying the volid or the raw
 image path is a direct attach — activation and free **die**. A
 `virtiofsN:` line pointing at the plugin mountpoint is the sanctioned
 VM sharing path. A VM plus N CTs on one share is fine; a VM disk attach
 is never fine.
2. **One CT per `qcow`.** `binder_add_ct` refuses a second CT on a per-CT
 volume; shares accept any number (multi-writer by design — NOT guarded).
3. **Share resize policy.** `pct resize`/any caller without the plugin-side
 marker dies for a share (the size never lives in a CT conf, and the
 bind helper refuses conf lines already carrying a `size=` for a share).
 Shrink preconditions enforced for both formats: unmounted, unbound, FS
 shrunk inside.
4. **Mount-consistency audit.** The sidecar records `mounted`, `nbd`,
 `mount`, `bound_cts`, `format`, `size`; `_audit_state()` cross-checks at
 every activation (mounted-but-unrecorded, stale sidecar, recorded nbd no
 longer held — pid read from the nbd sysfs entry —, live nbd with a dead
 mount). Any divergence **dies loudly**, never silently repaired.

## Storage registration

```
qcowbind: qco
 path /SSD-600G/qcowbind
 mountdir /mnt/qcowbind
 content rootdir,images
```

`path` sits on the prepared dataset so pool compression/snapshots cover the
images; `mountdir` is where volumes appear for the bind layer.

## compose2bootc integration (stacks bind shared volumes)

A compose stack declares a shared volume on its top-level `volumes:` entry
with the compose extension key `x-shared` (plain docker ignores it); the
generator EMITS the `share` format:

```yaml
services:
 service:
 image: ...
 volumes: [data:/var/data]
volumes:
 data:
 x-shared:
 volume: qco:data.share # storage:volid in the share grammar, required
 mountdir: /mnt/qcowbind # optional (plugin mountdir)
```

The generator binds the service from the plugin mounttree
(`/mnt/qcowbind/data`) instead of a `/var/lib/compose2bootc` local, writes
a `SHARED-VOLUMES.txt` sidecar (one `qcowbind-bind add <vmid>
<storage>:<vol>.share <ct-path>` command per bind, to be replayed on every
container created from the seed template) and ships no tmpfiles `d` line
for it (only the plugin creates the mountpoint). Invalid shared
declarations fail the transpile loudly.

## Volume-class matrix

| | classic rootdir (subvol/dir) | **qcowbind `qcow`** | **qcowbind `share`** | qcow2 as VM disk (KVM) |
|---|---|---|---|---|
| Consumer | ONE LXC | ONE LXC | N LXCs + N VMs (virtiofs) | ONE KVM VM |
| Size source | CT conf | CT conf | volume only (sidecar) | VM conf |
| Shrink reclaims | NO (ZFS refquota/trim only) | YES (convert/sparsify) | YES (single resize point) | only via in-guest FS shrink + convert offline |
| Multi-consumer | no | no | yes (multi-writer) | no |
| Snapshots | dataset/pool level | dataset/pool level | dataset/pool level | storage chain |
| UI path | native | native (plugin hooks) | native (plugin hooks) + qcowbind helpers | native |

## Prototype status and boundary

- `t/run-tests.sh` all green (50 plugin assertions, helper spec checks,
 compile gates; sandboxed stubs — nothing touches a real CT/VM/nbd/dataset);
- `compose2bootc` selftest covers the `.share` emission;
- NOT yet exercised on a real disposable CT and never on 120/121/122/130
 nor the proxy VM; no migration of the real data; deployment (storage
 registration, plugin install, virtiofsd verification) requires a the project
 GO in a separate reboot/driver lane.