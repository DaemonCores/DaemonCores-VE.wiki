## 2026-12-21 - zfsdir: per-storage ZFS dataset properties (zfsprops), tuned as a setting

- New optional storage property `zfsprops`: a comma-separated `key=value`
  list (e.g. `sync=standard,recordsize=64K`) that the plugin applies to its
  volume datasets at creation, so ZFS tuning is a setting of the storage
  instead of a manual `zfs set`.
- Accept list, fail closed: `sync` (standard|always|disabled), `recordsize`
  (a power of two from 512 to 1M, optional K/M suffix), `logbias`
  (latency|throughput), `primarycache` and `secondarycache`
  (all|none|metadata), `atime` (on|off), `compression` (on|off|lz4|zstd),
  `redundant_metadata` (all|some|most), `dnodesize` (legacy|auto or a power
  of two from 1K to 16K). An unknown key, an unknown value, a malformed pair
  (including a trailing comma), a duplicate key or shell metacharacters die
  before any zfs command runs; the pairs travel in the argv of
  `zfs create -o`, never inside a shell. Without `zfsprops` nothing is read
  and nothing is written: the commands stay byte-for-byte what they were.
- Durability warning: `sync=disabled` makes ZFS lose the last seconds of
  acknowledged writes on a host crash (measured on gab-srv-a 2026-12-08:
  an ostree commit takes 246 s with `sync=standard` against 2.7 s with
  `sync=disabled`, 0.98 s on an ext4 image). It stays accepted on demand,
  never shipped as a default. The built-in ZFSPool plugin is not used on
  these hosts; zfsdir is.
- The plugin also keeps the zfsroot dataset itself in sync at activation
  (`zfs set`, one log line per change, only when the effective value really
  differs): the parents `zfs create -p` makes under it inherit the values,
  which is how the tuning reaches every future volume. Existing volume
  datasets are never rewritten: a volume whose local value differs from
  the configuration is reported by `zfsprops_report` (root, volumes,
  warnings; sources shown as local|inherited) and the volume list entries
  carry a `zfsprops` field; no dataset outside the stanza's zfsroot is
  ever touched.
- Two stanzas on one pool is the documented way to give a workload its own
  tuning: a second `zfsdir` storage with its own `zfsroot` and `zfsprops`
  (e.g. `zfsroot DATA/build`, `sync=disabled,recordsize=64K`) coexists with
  the existing one; register the stanza, have the dataset mounted, and the
  plugin sets the values at the next activation. The web UI has no field
  for it yet: the storage edit window shows zfsdir through the shared dir
  panel (`pvemanagerlib.js.patch` registers `ipanel: DirInputPanel`), a
  dedicated panel would be a patch of that file, tracked on the ticket.
- Plugin spec tests: 131 assertions, red (missing report) then green; the
  two stanzas are proven side by side (MAIN and BUILD) in the sandbox.
## 2026-12-17 - compose2bootc: the transpiler ignores the working directories on sys.path

- Any `*.py` dropped in `/tmp` broke every generation on a host that had one:
  the transpiler is a temp script there, so Python's `sys.path[0]` was `/tmp`
  and a stray `/tmp/re.py` shadowed the standard `re` module
  (`AttributeError: module 're' has no attribute 'compile'`). Measured on ia
  with an unrelated root-owned `/tmp/re.py` dated 16 Dec.
- Every Python call now runs with `-I`: the transpiler (`python3 -I <script>`)
  and the seven inline `-c` helpers whose path entry is the current directory.
  No environment variable can alter the run either. Selftest passes on both
  hosts with the offending file still in place.

## 2026-12-17 - forge: sshd back on 22, Forgejo's git over ssh on 2222

- CI/CD needs a real sshd in the forge guest; the Forgejo container used to
  hold host port 22, so sshd had been masked. The container now publishes
  `2222:2222` (the compose2bootc `--remap-port 22=2222` result) and sshd
  is unmasked, enabled and listening on 22 again.
- The guest's `/usr` is the read-only composefs view, so the Quadlet is
  not edited in place: the corrected copy lives at
  `/etc/containers/systemd/server.container` (the generator reads /etc
  first) and the image copy stays untouched. `Environment=` and
  `app.ini` both carry `SSH_PORT = 2222` so clone URLs show the real port;
  backups `*.bak-remap-2222`.
- Gateway: `/var/lib/compose2bootc/traefik/dynamic/forgejo-ssh.yml` now
  forwards the `ssh` entrypoint to `forgejo.iartistique:2222`.
- Verified: guest 22 answers `SSH-2.0-OpenSSH_10.0p2`, `10.10.10.154:2222`
  answers `SSH-2.0-Go` and `ssh -p 2222 git@…` returns
  `Permission denied (publickey)`, forge web 200.
- Open: public `net.gabriel-guillou.fr:2222` is refused (the box forwards
  only 22, which now belongs to the guest sshd): git over ssh from outside
  needs a 2222 forward to the forge guest. LAN and VPN work as they are.

## 2026-12-17 - compose2bootc: --remap-port frees a host port the guest needs

- A stack that publishes host port 22 (Forgejo's git over ssh) collides with
  the guest's own sshd, which CI/CD needs. `--remap-port HOST=NEW` (repeatable,
  or `COMPOSE2BOOTC_PORT_REMAP="22=2222"`) rewrites only the host side of a
  `[ip:]host:container[/proto]` publish; the container port, other host
  ports and ranges are untouched. `install-timer` stores the remap in
  `C2B_FLAGS` so the weekly rebuild keeps it. With `22=2222` the forge unit
  publishes `2222:2222` and sshd keeps 22; the stack's `SSH_PORT` setting
  must then advertise 2222. Selftest covers the remap; a generate run on the
  forgejo fixture shows `PublishPort=2222:2222` with it and `22:2222` without.

## 2026-12-17 - zfsdir: the storage size comes from ZFS, not from df

- The storage list reported a ZFS-backed storage from `df` on the dataset
  mountpoint, and a dataset with no quota answers "0 used, quota-sized total":
  the test host's `SSD-600G` showed 168 GiB / 0 % while the pool held 479 GiB.
  `status()` now reads `used` (which includes every descendant volume and
  snapshot) and `avail` from ZFS for the storage's own `zfsroot`; `total` is
  their sum. Measured after the fix: `SSD-600G` 646 GiB / 479 GiB (74 %),
  `HDD-4T` 3.6 TiB / 379 GiB (10.6 %), `DATA` 1.8 TiB / 480 GiB (26.5 %).
  `df` stays as the fallback for a plain directory. Plugin spec tests: 54.
- Personal services (Nod, n8n) left the wg1/friends exposure: their routers on
  the guest notes now use the standard `websecure` entrypoint without the
  `wg1-only` allow-list, and `NOD_PUBLIC_URL` / `N8N_EDITOR_BASE_URL` carry
  no port suffix. Both answer 200 on the public host name; the friends
  entrypoint answers 404 for them.

## 2026-12-17 - zfsdir: shared volumes listed for their guest, vzdump snapshot mode, backups on the pool

- A shared volume (`share/share-<name>.subvol`) has no owning guest by
  design, so the volume list showed it without a VMID and Proxmox could not
  tell which container mounts it. `list_volumes` now reads the container
  configs of every node (`/etc/pve/nodes/*/lxc/*.conf`) and reports the
  lowest guest that mounts the volume; a listing filtered by guest never
  carries a share, so no per-guest cleanup can free one.
- `filesystem_path` returned `<mountpoint>@<snapshot>`, the Solaris form,
  which OpenZFS on Linux does not resolve (verified: `ls` fails). It now
  returns `<mountpoint>/.zfs/snapshot/<snapshot>`, the path `vzdump --mode
  snapshot` reads a container's volumes through.
- `activate_storage` creates the plain-file subdirectories of the dir layout
  (`dump`, `template/iso`, `template/cache`, `private`, `snippets`,
  `images`), so a freshly registered zfsdir can receive backups: the first
  `vzdump` used to die writing into a missing `dump/`.
- Verified on the test host: `vzdump 102 --mode snapshot --storage SSD-600G`
  finishes ("Finished Backup of VM 102"), the container keeps running and the
  temporary `vzdump` snapshot is removed; the `backup` content is declared on
  the zfsdir storages. Plugin spec tests: 51 assertions.
- iartistique converted like the other node: CT 102, 103, 104, 131, 140 and
  300 hold their mp/rootfs volumes as zfsdir subvols, every container running
  with the same listening ports as before. The romm library and Steam home
  were renamed into the share namespace (`SSD-600G/share/share-romm-*.subvol`)
  without copying data, and the container mounts them through the store.
- The old directory storages (`SSD-600G-VM-DISKS`, `HDD-4T-VM-DISKS`) and the
  `vm-disks` datasets of both hosts were destroyed on the owner's order.

## 2026-12-16 - zfsdir on the existing DATA storage, and two host-side traps

Owner correction (verbatim intent): the plugin's storage is the storage that
already exists, `DATA` (ZFS pool `DATA`, mountpoint `/mnt/DATA`) - no
`DATA-ZFS` stanza, no new dataset for the storage itself. The stanza is
`zfsdir: DATA` (path `/mnt/DATA`, zfsroot `DATA`, content rootdir,images);
each container volume becomes `DATA/images/<vmid>/<name>`. `DATA-VM-DISKS`
is retired once every volume has moved.

Two traps met while converting the live containers:

- **AppArmor**: the lxc-start pre-start hook runs under `/usr/bin/lxc-start`,
  and that profile denies mounting a ZFS filesystem
  (`DENIED ... comm="zfs" fstype="zfs" flags="rw, noatime"`). `activate_volume`
  therefore never mounts: it reports an unmounted volume. Datasets are mounted
  by `zfs create` and `zfs-mount.service` at boot.
- **The ZFS `mounted` property is per mount namespace**: the pre-start hook
  lives in the container's namespace, where the inherited mount is visible in
  `/proc/self/mountinfo` while ZFS still answers `no`. The plugin reads the
  mount state from mountinfo.
- **`pvect-ostree unstage_mp_dir` unmounted every passthrough directory** after
  seeding the writable layers. A passthrough IS a plain directory, and with
  the plugin it is the dataset's mountpoint: the umount detached all mp
  volumes and the next `pct start` failed. It now releases only what
  `stage_mp_dir` mounted (a loop device or a `/var/tmp/pvect-mp-stage.*`
  directory). Test: "unstage_mp_dir leaves a passthrough directory mounted".

Live state: `DATA` reports as `zfsdir active` in `pvesm status`, a per-volume
`refquota` is set from the `size=` of each conf line, and the conversion runs
container by container (`/root/zfsdir-convert.sh <vmid>`, log
`/root/zfsdir-convert.log`) with the original conf copied to
`/root/<vmid>.conf.pre-zfsconv-*`.

## 2026-12-16 - zfsdir: one ZFS dataset per container volume

Owner order ("c'est valide go"). `dir` volumes are plain directories: PVE
reports 0 B for them, they carry no quota (`pct resize` refuses subvol on a
dir storage) and cannot be snapshotted one by one (ZFS snapshots a dataset,
never a subdirectory). New storage plugin `zfsdir`
(`workflows/bootc-debs-builder/zfsdir/`, ticket tk-ee638c): the volumes keep
the exact paths and names of `dir`
(`<path>/images/<vmid>/subvol-<vmid>-disk-N.subvol`), but each one is a ZFS
dataset `<zfsroot>/images/<vmid>/<name>`. Everything that reads those paths
today (`pvect-ostree`, the CT confs, the volume IDs) keeps working.

- `alloc_image` -> `zfs create [-o refquota=<size>]`; `free_image` ->
  `zfs destroy -r -f`; `volume_size_info` -> `zfs get used` (real bytes, no
  more 0 B); `volume_resize` -> `zfs set refquota=` (size 0 removes it; a
  quota below the used data is refused).
- Snapshots through the standard PVE hooks, per volume: `zfs snapshot`,
  `zfs destroy <ds>@<snap>`, `zfs rollback -r`; `volume_snapshot_info` reads
  `zfs list -t snapshot`. So `pct snapshot` / `pct rollback` work from the UI
  on one container's volume - impossible on a directory inside a dataset.
- `activate_storage` refuses when the path is missing or `zfsroot` is not a
  ZFS filesystem: a missing dataset must never write volumes onto the root
  filesystem. `activate_volume` mounts the dataset when it is not mounted.
- Nothing is preallocated. A dataset has no fixed size, so deleting files
  returns the blocks at once and "shrinking" is just lowering `refquota` -
  the zvol "volsize cannot shrink" problem (the reason the directory model
  existed) does not apply.
- Format `subvol` only (a VM disk is refused here; VM disks have their own
  model, see [qcowbind-design](qcowbind-design)); no `clone`. Manifest entry
  `zfsdir` in the `custom` class, and the `dirsize` plugin (the live 0 B fix
  on both hosts) now ships in the tree too.

Owner decisions recorded the same day: data paths at `/srv/<stack>` (private
state `/var/lib/<stack>`), never `/data` (not FHS); sharing a volume between
several stacks is an explicit opt-in, never a default; `DATA-VM-DISKS` is
retired once every volume has moved (`pvect-ostree retire`).

Migration of an existing volume, guest stopped: `mv <dir> <dir>.old`,
`zfs create <ds>` (mountpoint inherited from the parent, so it mounts exactly
at the old path), `rsync -aHAX --numeric-ids <dir>.old/ <dir>/`,
`rm -rf <dir>.old`, optional `zfs set refquota=...`. Volume names and CT
confs do not change; only the storeid prefix in the volume IDs is rewritten.

The conversion has its own helper, `usr/sbin/zfsdir-migrate`
(`check` / `migrate <storeid> <volname> [--quota <size>]`): it moves the
directory aside, creates the dataset at the same path, `rsync -aHAX` the data
in, compares the file and byte counts, and never deletes the source tree -
removal stays an explicit act. Refused: a volume that is not a
`<vmid>/subvol-....subvol` name, a stanza that is not `zfsdir`, a missing
volume, an existing dataset, a path that is already a dataset.

Perf measured on gab-srv-a (HDD pool, `fio direct=1`), plain directory vs
child dataset: sequential write of 1 GiB with fsync 9.2 vs 8.8 MiB/s (the
disk is the limit), random 4k qd32 write 86 836 vs 80 028 iops, 2000 file
creations 0.12 s both. No regression from the extra layer; the bench dataset
was destroyed, no residue left on the pool.

The migration helper's spec tests run in the same `t/run-tests.sh`.

- **proof**: `workflows/bootc-debs-builder/zfsdir/t/run-tests.sh` - 31
  sandboxed assertions PASSED, plugin compiles (the `zfs` CLI is emulated by
  the `PVE::Tools` stub the qcowbind tests already carry).
- **open**: register the storage on gab-srv-a, measure the extra-layer gain,
  migrate the 21 subvols, then retire `DATA-VM-DISKS`.

## 2026-12-15 - wg1 gateway presents one fixed source to the proxy

Owner demand (ticket L20): the proxy path for nod, n8n and agentic-browser
must serve wg1 clients only. The gateway used to MASQUERADE client traffic to
its DHCP address, which forced the proxy to admit the whole production bridge
`10.10.10.0/24`; any other CT could reach those two services on `:8443`.

- **gateway**: the wg1 stack config (`wg1/wg1.conf.head` in the infra repo)
  adds a second `/32`, `10.10.10.50`, on the interface that routes to the proxy
  (`ip addr replace ... dev "$(ip -4 route get 10.10.10.254 ...)"`, retried for
  five seconds at start), and replaces the MASQUERADE rule with
  `SNAT --to-source 10.10.10.50` for `10.200.200.0/24 -> 10.10.10.254:8443`.
  The address is additive: the CT keeps its DHCP lease untouched.
- **proxy**: `dynamic/wg1-only.yml` (CT102) now admits `10.200.200.0/24` and
  `10.10.10.50/32` only; `10.10.10.0/24` is gone.
- **proof**: from CT106 on the production bridge, `n8n.lan:8443` answered 200
  before and 403 after, `agentic-browser.lan:8443` 403; from a temporary wg1
  peer (10.200.200.102, netns) proxmox/mail/romm/steam 401, nod 200, n8n 200,
  agentic-browser 302, direct pve and proxy:80 blocked; from the LAN and from
  the proxy loopback `:8443` 403. Test peer and netns removed.
- **revert**: `CT104:/root/wg1.conf.pre-snat` and
  `CT102:/root/wg1-only.yml.pre-snat`, then `systemctl restart wg1.service`.
- **open**: the portfolio (CT125) still authorizes on a Forgejo admin check
  (`${FORGEJO_OIDC_ISSUER}/api/v1/user`, `is_admin`), which Pocket ID answers
  404, so its Pocket ID login ends in 502; the fix needs the portfolio source
  repo, absent from both hosts.

## 2026-12-09 - pvect-ostree redeploy, configurable base image, installed copies

Owner goal: a fresh host rebuilds its CTs from the persistent sources alone.

- **`pvect-ostree redeploy <vmid>`** recreates a destroyed CT from the record `create` keeps (`<vmid>.pct` options, compose source, stack registry on persistent storage), loads the stack images and restores the env file as `root:<service user>` `0640`. Real test on host B, 2026-12-08: `redeploy --no-test 101` rc=0 in 4m31, runner container up and `Listening for Jobs`. Limits: `/var` and PVE-allocated volumes come back empty; `create` starts then stops the CT to load images (`--no-load-images`); `adopt` does not load images; `destroy` removes the registry; a stack whose smoke test needs absent bind mounts uses `--no-test`.
- **Base image**: `compose2bootc` reads `BASE=` from `/etc/compose2bootc/compose2bootc.conf` (or `COMPOSE2BOOTC_BASE`) instead of a hardcoded image. Host B carries a test `BASE=` line (image with quadlet) to remove once the published base ships quadlet.
- **Installed on host B (manual copy, sha256 note)**: `/usr/sbin/pvect-ostree` `7ef9b935986ccbc1715683b8f78f98c1cc73af9de10396ca401816722cc9dcc5`, `/usr/sbin/compose2bootc` `4cef1e37f561accdbe19b263672987d79340dd31952250e9060980db7dce84d6`; backups `*.bak-f71dd74` and `*.bak-tk6fec89` beside them. Revert: copy a backup back over the binary.

## 2026-11-28 - compose2bootc: services rootless by default, root as an option

Owner order: a normal user by default, root only on request. Podman runs rootless
inside an unprivileged CT, so the generated stack no longer needs root.

- **flags**: `--user NAME` / `--uid N` choose the service account (default
  `app`/`1500`); `--root` keeps the historical rootful system Quadlets.
- **layout**: rootless units land in `systemd/users/<uid>/` and are bound into
  `bound-images.d` from there; they drop the root `additionalimagestore`, which
  a user cannot write.
- **data**: tmpfiles own the stack data and the per-host env file as the account,
  and drop the lingering marker that starts its user manager at boot.
- **image**: creates the account, gives it subordinate-id ranges inside the CT's
  0-65535 window (the conventional 100000+ range is written outside it and
  `newuidmap` fails with EPERM), filters any such line `useradd` added from
  `login.defs`, and points its storage at fuse-overlayfs.
- **pvect-ostree**: `create` hands the CT `/dev/fuse` and `/dev/net/tun` when
  the host has them (`mknod` inside an unprivileged CT is EPERM).

Proven on an own unprivileged Debian 13 CT: with these exact image steps and a
user Quadlet, podman reports `rootless=true`, overlay, and runs a container as
uid 1500; the 100000+ subuid range fails with "newuidmap: write to uid_map
failed: Operation not permitted".

## 2026-11-14 - the bootc guest runtime: a real LXC guest, network keys, WebUI listing

The `bootc` guest type was a declaration without a runtime: `start` only mounted
the composefs view and wrote `status: running`, the seed publish wrote its payload
only into pvect-ostree's own bookkeeping directory, and no guest could ever be
listed because pmxcfs never registers a `bootc` conf (its vmlist scanner only
walks `nodes/<node>/lxc` and `nodes/<node>/qemu-server`).

- **Runtime** (`pvect-bootc`): `start` now boots a real LXC container from a config
  generated at each start (`/var/lib/pvect-ostree/guests/<vmid>/lxc.conf`): the
  composefs view (bind-mounted to a plain directory) as rootfs, the writable layers
  (`<storage>/images/<vmid>/bootc-<vmid>/layers/{etc,var,bootc}`) bound in, tmpfs
  `/run` + `/tmp`, `apparmor=unconfined`, the PVE id-map and one `lxc.net.N` stanza
  per `netN` key. Every one of those binds/tmpfs is mounted HOST-SIDE before
  `lxc-start`: LXC performs its `lxc.mount.entry` mounts from inside the container's
  user namespace and the idmapped composefs view belongs to pvect-ostree's namespace,
  so each entry failed with EACCES (`safe_mount: Permission denied`). `status`
  reports the live LXC state, `stop` is `lxc-stop -k`, `shutdown` signals the guest's
  own systemd first. The guest stays a `bootc` guest: no `/etc/pve/lxc/<vmid>.conf`
  is ever written, so PVE does not double-list it as an LXC container.
- **Network config** in the guest conf, pct key names: `net0:`/`net1:`/`net2:` with
  `name=`, `bridge=`, `ip=CIDR|dhcp`, `gw=`, `hwaddr=`, `mtu=`. `ip=CIDR` is applied
  by LXC itself inside the container netns (same semantics as `pct`), `ip=dhcp`
  leaves the interface up for the guest's own client. The MAC is generated once at
  create (`BC:24:11:` prefix) and kept, so it survives restarts.
- **Publish payload** (`pvect-ostree publish`): the seed metadata is written twice -
  `$COMPOSE_DIR/<stack>/<stack>.payload.env` (pvect-ostree's record) and
  `/var/lib/compose2bootc/<stack>/<stack>.payload.env`, next to the compose source it
  derives from. The template itself lands in the resolved vztmpl storage
  (`local-btrfs:vztmpl/<stack>.tar.gz` here).
- **Listing** (`PVE::Bootc::guests_list`): the union of the vmlist entries (if a
  future pve-cluster learns the type) and the conf files actually present under
  `/etc/pve/nodes/<node>/bootc/`; `load_config` locates the owning node the same
  way. `conf_networks` exposes the parsed `netN` stanzas to the API.
- **Guest mode in pvect-ostree**: `guest-adopt` / `guest-mount` / `guest-umount` /
  `guest-destroy` drive the composefs machinery from an explicit rootfs directory
  (no pct config), through `PVECT_ROOTFS_DIR` / `PVECT_LAYER_DIR`. A guest does NOT
  get an ostree repository: the image is exported to a scratch tree and turned into
  `image.cfs` + a digest store (mkcomposefs), installed in a sibling state directory
  `<storage>/images/<vmid>/bootc-<vmid>/` because the volume root is covered by the
  mount. The digest store must live OUTSIDE the exported tree (with
  `--digest-store` inside it, mkcomposefs moves source files into the store and then
  dies with "cannot fill store: No such file or directory"), and the writable layers
  are seeded from the mounted view itself (`PVECT_SEED_ROOT`) since there is no
  deployment tree. The per-guest ostree commit the CT path uses was dropped: on this
  host `ostree commit` of a 63k-file image stalls in `zfs_link -> txg_wait_synced`
  for many minutes per attempt, which made `create` unusable.
- **Create fixes paid on device**: the archive argument was consumed by an extra
  `shift` (every `--name` was parsed as the archive), `pvesm alloc` needs
  `--format subvol` plus an unsized fallback on storages without subvol quotas, the
  volume id is `<store>:<vmid>/subvol-<vmid>-disk-0.subvol` and must be resolved by
  asking pvesm (dir and btrfs storages namespace differently), and the rootfs volume
  resolves to a rootdir-capable storage instead of assuming the template's storeid,
  and the guest conf records the volid pvesm resolves (`<store>:<vmid>/subvol-...`),
  not the bare volume name (start could not find the rootfs afterwards).
- **compose2bootc Containerfile**: the generated image now prunes
  `/usr/lib/modules`, `/lib/modules`, `/usr/lib/locale` and the `/initrd.img*` +
  `/vmlinuz*` symlinks before the lint stage. The base OS tree carries those links
  with pruned targets; `ostree commit` walks with fstatat and died on the first one
  (`fstatat(pretimeout_noop.ko.xz): No such file or directory`), so no compose stack
  could ever be deployed. A container never loads modules and never boots a kernel.
- **Export path**: `podman create` for the throwaway export container runs
  `--security-opt seccomp=unconfined` (this host's podman build has no seccomp
  profile, and the default profile aborted every export), and `ostree commit`
  runs `--disable-fsync` (the sysroot repo is rebuildable; fsync-per-object turns a
  2.4 GB deploy into a multi-minute ZFS stall).

## 2026-11-10 - the -thpalways twins ship the THP=always profile as an added karg

First VE chain attempt on a published vanilla manifest (rerun 4, debs and publish green)
surfaced the twins in boot tests: they booted [madvise] instead of [always]. Cause: the twins
only removed the vanilla never karg and rested on the shared-fragment ALWAYS compile - but the
boot kernel is the upstream proxmox-kernel package whose compiled default is madvise, so
removing the karg restored the kernel default, not always. Fix (dd0bae2): each twin Containerfile
additionally writes /usr/lib/bootc/kargs.d/20-thp-always.toml with
transparent_hugepage=always; the removal of 20-thp-never.toml stays (alphabetical order would
make the never karg land last and win).

The kernel-pve lane entries (engine export, rolling anchor, GPU kconfig
fragments, packaging fallback, strict dry-run) MOVED with the lane to the
vanilla wiki: [kernel-nvidia-pve-host-plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan)
— built and published in the vanilla repository since the split (R-804).

## 2026-11-04 (soir) — dc-gpu-lxc 1.1.0: the NVIDIA runtime knobs ride the deb

`dc-gpu-lxc` gains `usr/sbin/dc-gpu-nvidia-tune` (idempotent host-side knob
applier: persistence mode on, factory-max power limit per GPU, the MPS control
daemon) and its oneshot unit `dc-gpu-nvidia-mps.service`
(`ConditionPathExists=/usr/bin/nvidia-smi`, RemainAfterExit). The unit is
registered Debian-policy style by a `DEBIAN/postinst`
(`deb-systemd-helper enable`, shape ported from `fanctl`). The knobs were
validated live on the PVE host first; shipping them in the deb means every
re-install re-asserts them. The GSP-off conf knob itself
(`NVreg_EnableGpuFirmware=0`) lives on the debian-bootc side with the gpu-set
conf files (owner 04/11).

## 2026-11-04 — the ifupdown2 overlay ships its domain-set templates again

The fork's ifupdown2 overlay carried `domain-set`, whose `setdomaine` renders
`/etc/issue` from `/etc/issue.tpl` — but the overlay tree shipped only
`etc/hosts.tpl`. Under `set -euo pipefail` the missing template made
networking.service ExecStartPost (domain-set) fail on the first boot.
`issue.tpl` lands as a plain overlay file (form identical to debian-bootc —
PRETTY_NAME + `IP: {{ IP }}`); the image test manifest demands both templates
on the booted image and a unit test extracts every `/etc/*.tpl` reference from
the overlay script and requires the matching overlay file. hosts.tpl was
already present and untouched (same form as the debian postinstall bootstrap).

## 2026-11-04 02:5x — separation: the fork layer only (R-804)
- packages.yml: repacked = pve-manager +dcve2 only; overlay-tree = ifupdown2 (+bootc5, the fork exec
  tools); custom + pve-cluster source build unchanged; upstream-all, chrony, openipmi, kernel-pve and
  the other repacks move to proxmox-ve-bootc (the vanilla +bootc1 set is consumed through the base).
  (Follow-up `68709e4` the same evening: the pve-cluster source-build fix also moved to the vanilla
  repo — SRC_VER re-suffixed 9.1.7.1+bootc1; see Handoff-Current-State.)
- Containerfile.base FROM the vanilla published image; the product Containerfile installs the fork
  debs only. Thin `Containerfile.thpalways-*` (one per flavour) replace the `-thpnever` twins; the
  old `Containerfile.thpnever-*`, the kernel-pve lane and the vanilla-fix overlay dirs are retired
  from this repository.
- Boot proofs: pve-manager expect +dcve; THP test marker default never / twins `always`; the
  GPU-positioning citation follows the repo name (docs-check green again).

## 2026-11-03 13:05 arbitration — THP flips to ALWAYS by default; the never profile becomes 7 thin twins; 7 kernel flavours
- Owner arbitration (supersedes the 12:14/12:55 THP pins): the DEFAULT
  profile is THP ALWAYS on both lanes (full-LXC prime). VE `24f077f` revokes
  the lane-side never pin (packages.yml merge changed: the lane sur-ride
  tree is OPTIONAL — `kernel-pve/kconfig/sur-rides.cfg` is documentation-only,
  no CONFIG line), `bfcb1aa` empties the sur-ride file, `a344d86` replaces
  the `-thpalways` twin with SEVEN thin `-thpnever-<flavour>` twins (x64v1..v4
  amd64, armv8.0 / armv8.2-lse / armv9-sve2 arm64): each carries the bootc
  kargs.d karg `transparent_hugepage=never`, a systemd-tmpfiles `w!` rule and
  the `/usr/share/dc-ve-thp-profile` marker; `0514db8` flips the boot proof
  (default [always], twins [never]). DaemonCores-CI `5cafab2`/`e3f91ec`:
  bore is series-gated off 7.0 (`exclude-series` filter in kernel_patch_list —
  no CachyOS 7.0 sibling, run 41628726241).
- 7 kernel flavours BOTH lanes: VE `24f077f` adds x64v4 + the three arm64
  flavour variants (arm64 stays coded-disabled, `kernel-arm=yes` gate);
  the arm64 lane now merges the engine flavour fragments
  (`kconfig-shared/{x64v1..v4,armv8.0,armv8.2-lse,armv9-sve2}.cfg`).
  debian-bootc: the linux-image entry carries the same 7-flavour matrix
  (variant keys `-x64v2/-x64v3/-x64v4`, `-armv8.0/-armv8.2-lse/-armv9-sve2`
  plus the plain variant = x64v1/amd64 baseline); the engine
  `upstream-track` gains `require-patches: engine` (series probed against the
  engine's shared set: 7.3 without a CachyOS bore sibling auto-falls back to
  7.2).
- debian-bootc patch data moved OUT of the production manifest (owner
  precision): the rocknix-btrtl module carrier lives in the engine's
  patches-shared.yml (stage arm64, class module) — packages.yml carries NO
  native `patches:` list anymore.

## 2026-11-03 — kernel-PVE GPU kconfig fragments (moved to the vanilla lane)

- The GPU kconfig fragment reference arbitration (VE fetching each
 `kernel-pve/kconfig/gpu/{amd,intel,nvidia}.cfg` from debian-bootc by
 pinned commit and sha256) moved with the kernel lane to the vanilla
 repository — see [kernel-nvidia-pve-host-plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan)
 and the GPU model in [GPU-Support](GPU-Support). The fork keeps no
 kernel kconfig data (GPU = the debian-bootc APT repo; the VE PVE kernel
 debs never compile GPU drivers — the vanilla sur-ride turns DRM_V3D off).

## 2026-11-02 — Lint gate green: hadolint ignores aligned with the template

- `Containerfile.base` (VE): `FROM ghcr.io/daemoncores/debian-bootc:latest` is the derived-repo base contract (DL3007 ignore, like the template), and the keyring-derived RUN keeps its `sha256sum` pipe (DL4006). The first Lint run (41541502399/41541519079) died on these; `make check` (hadolint + yamllint + shared checks) is green locally.

## 2026-11-02 — Alignment: APT-key pin derived by CI, quality gates ported from the template

- `c4235fd` (G1/V3): the product `Containerfile` consumes the CI-derived `BOOTC_GPG_SHA256` / `BOOTC_APT_URL` build-args (hashed from the `APT_GPG_KEY` secret by the `apt_key` job of the shared pipeline, passed by `bootc-build.yml`); the committed pin serves local builds only, and `Containerfile.base` provisions the keyring from the same derived values when they are provided (`ARG BOOTC_APT_URL/BOOTC_GPG_SHA256`, no-op when empty — sources stanza stays owned by the product so the repository is never declared twice).
- `5358de9` (V1/V2/V4-V6): `lint.yml` (shared-lint caller, `workflow_dispatch`, `make-targets: check`), minimal `Makefile` (`check` = hadolint + yamllint + shared DaemonCores-CI checks) and the `.yamllint.yml` / `.hadolint.yaml` / `.editorconfig` gate configs, copied from the template; the two pre-existing YAML files missing their final newline fixed (`release.yml`, `kernel-pve/patches.yml`).
- `7352137` (V8): `reboot_timeout` 300 -> 60, the R-780 calibration value (the harness calibrates and caps at 600 s for slow arm64 boots); `boot_timeout` unchanged.
- G2 (nvidia twin) and G7 (inline kernel prune) are deliberately NOT changed: nvidia moved to debian-bootc (VE installs from that APT repo), and the inline VE prune stays (the delayed side is debian-bootc's bootc-finalize).

## 2026-11-02 — HA/pve daemons start timeout whack-a-mole closed fleet-wide

- VE run 41473422898 (arm64): `pve-firewall` now settles (TimeoutStartUSec=50min after the TCG ×5 scaling — the ×5 factor comes from boot-calibration, not the drop-in); the boot then failed on `pve-ha-crm.service: start operation timed out` (started 15:55:24, terminated 15:56:54, +90s default) while pve-ha-lrm sat right behind it — same slow-perl-stack class. The new boot test `pve-firewall start timeout raised...` also failed its own regex: `systemctl show -p TimeoutStartUSec` renders the TCG-scaled value (`50min`), not the raw `10min`.
- Fix: overlay drop-ins `TimeoutStartSec=600` for every slow-start daemon without one — `pve-ha-crm`, `pve-ha-lrm`, `pvescheduler`, `spiceproxy` (image overlay, TCG scaling applied automatically by image-test/install-fs.sh `zz-ci-tcg-timeout.conf`); boot test generalized to `Proxmox daemons start past the arm64 TCG window` — converts `TimeoutStartUSec` (`*min`/`*s`) to seconds and asserts ≥600s for pveproxy, pvestatd, pve-firewall, pve-ha-crm, pve-ha-lrm, pvescheduler, spiceproxy.

## 2026-11-02 — Remaining Proxmox daemons get the generous start timeout

- Run 41473422898: on slow arm64 guests pve-ha-crm hit the systemd default 90s start timeout while waiting for quorum (pve-firewall was already covered by its drop-in). Drop-ins (`src/pvepostinstall/...service.d/timeout.conf`) now carry the generous start timeout for pve-ha-crm, pve-ha-lrm, pvescheduler and spiceproxy, and the boot suite gates every Proxmox daemon for `TimeoutStartUSec >= 600s` (TCG-scaled value included). Repo commits follow the pvefw-logger fix (`e566948`) and the pve-firewall raise (`368d502`).
## 2026-11-02 — pve-firewall start timeout on slow arm64 guests

- VE run 41468495678 (arm64): the extended mount diag proved `/var` and `/var/log` are mounted rw (`findmnt` + `mountinfo` + journal of `var.mount`/`var-log.mount`: both `Mounted` at boot), so the pvefw-logger EROFS is not a mount failure — but the boot then failed on `pve-firewall.service: start operation timed out` (started 15:19:32, systemd terminated at 15:21:09, past the 90s default): same class as the pvestatd/pveproxy arm64 timeouts (run 41447423140), the perl firewall stack loads slowly under QEMU TCG.
- Fix `e566948` (first half): image overlay drop-in `pvefw-logger.service.d/var-log.conf` (`RequiresMountsFor=/var/log`) + boot test `pvefw-logger requires the /var/log mount` — PASS on both arches in 41468495678.
- Fix second half: image overlay drop-in `pve-firewall.service.d/timeout.conf` (`TimeoutStartSec=600`, the pvestatd/pveproxy pattern; the unit ships in the `pve-firewall` deb with the 90s default) + boot test `pve-firewall start timeout raised past the arm64 TCG window`.
- Note: the mount diag also shows journald created `/var/log/journal/.../system.journal` on btrfs with CoW — cosmetic slow-journal warning, not the EROFS.

## 2026-11-02 — Forced DNS removed from the VE ifupdown2-autoconf overlay

- The VE copy of `workflows/bootc-debs-builder/ifupdown2/usr/sbin/ifupdown2-autoconf` still carried hard-coded `dns-nameservers` (Mullvad IPv4 and Cloudflare IPv6) in the DHCP and DHCPv6 stanzas. Standing rule: images never force DNS on the user; DHCP provides the resolvers. Both stanzas cleaned (repo commit `ae3fa97`); the local dnsmasq chain (resolv-file=/run/dnsmasq/resolv.conf) is unaffected and forwards the DHCP-provided upstreams.
## 2026-11-02 — pvefw-logger ordered after the /var/log mount (EROFS float)

- Root cause read of `unable to open file '/var/log/pve-firewall.log': Read-only file system` (both arches, floating over runs 41451549641/41455682594): the upstream `pvefw-logger.service` is `DefaultDependencies=no` and orders only `After=local-fs.target`; `local-fs.target` does not require its mount units to succeed, so when the `/var/log` btrfs mount (fstab `subvol=varlog`, written by image-test/install-fs.sh) does not come up, the file open falls on the read-only composefs layer under /var/log. `pvefw-logger` ships in the `pve-firewall` deb — the unit is not in the repacked `pve-manager` deb (checked `pve-manager_9.2.24+bootc1_all.deb`).
- Fix: image overlay drop-in `src/pvepostinstall/usr/lib/systemd/system/pvefw-logger.service.d/var-log.conf` (`RequiresMountsFor=/var/log`) — the mount becomes required and the ordering explicit; a failing mount now fails the unit with its name instead of an EROFS from the layer below. New boot test `pvefw-logger requires the /var/log mount` asserts the dependency on the booted image.
- Same session: the image content hash no longer floats on a rebuilt base (DaemonCores-CI `dd933b5`), and the `no failed systemd units` diag dumps `/var` `/var/log` mount state, mountinfo, a write probe, mount/flush unit journals and btrfs kernel messages. Image lane fully green on VE run 41464214562 (amd64 45 PASS, arm64 44 PASS, manifest lists success); the run only fails `Build ISO` (P-757, osbuild has no apt/deb stage).

- The `no failed systemd units` diagnostic now captures the mount state behind the pvefw-logger EROFS (`unable to open /var/log/pve-firewall.log: Read-only file system`, floating between runs 41451549641/41455682594 on both arches): `findmnt -T /var /var/log`, the `/proc/self/mountinfo` lines, a live write probe into `/var/log`, the journal of `var.mount`/`var-log.mount`/`ostree-remount`/`systemd-journal-flush` for this boot, btrfs/read-only kernel messages, and `systemctl cat` of every failed unit alongside its journal. Previous diag printed only the journals of the failed units — the earlier failure (tick 47) had already been undiagnosable for the same reason.
- The image content hash drifted because the base input was the manifest digest of a rebuilt `:latest` (see DaemonCores-CI `dd933b5`); the EROFS floated inside that churn.

## 2026-11-02 — boot test diagnostics: failed units' journals, first pmxcfs messages

- VE run 41400689425 boots the right kernel (`vmlinuz-7.0.14-26-pve`, after the debian-bootc `bootc-finalize` fix that drops module-less kernel directories) and `dc-zramctl`/zram pass; `networking.service` and `pve-cluster` still fail and the diagnostics did not show why (the `pve-cluster` journal tail was only restart noise).
- `workflows/tests.yml`: the `no failed systemd units` diagnostic now prints `ip -br addr`, `ip route` and the first journal entries of every failed unit; the `pmxcfs mounted` diagnostic filters the restart noise to show the first pmxcfs messages.

## 2026-11-01 — pipeline caller: removed input gpu_driver_images

- `full-pipeline.yml` no longer declares `gpu_driver_images` (renamed away by DaemonCores-CI `2bb3b58`), so the caller passing it made every VE pipeline run end in `startup_failure`. The checkbox and its pass-through are removed from `.github/workflows/pipeline.yml`.

## 2026-10-31 — HELPERS_VER 5: upstream .deb glob resolved outside the quotes

- A glob inside double quotes never expands: `dpkg-deb -R "/tmp/${pkg}_*.deb"`
 received the literal asterisk and every rebuild of the repack/overlay-tree
 classes failed once the APT cache had no prior deb to fall back to
 (full-pipeline run 41007054390, all four overlay-tree jobs). Fixed in
 DaemonCores-CI 7807d47 (`deb_repack` + `deb_overlay_tree` now resolve the
 glob outside the quotes, capture the exec list before the `set --`, and die
 loud when the download leaves no deb); revalidated end-to-end in a trixie
 container. Both `packages.yml` manifest bumped (debian-bootc 4, VE 5) so
 the helper change is hash-visible and the next builds rebuild for real —
 the failing jobs fall back to nothing until then.

## 2026-10-30 — cross-references re-anchored after the docs/ fold

- Audit of every file deleted from the tracked `docs/` tree (commit 2c78886)
 against this wiki: content fully covered — `docs/architecture.md` in
 [Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture), `docs/justifications.md` in
 [Handoff-Decisions](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Decisions), the plan documents as wiki pages.
- Gaps found were stale narrations, not missing content: the
 [Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture) header no longer claims the plan
 documents "remain at `docs/`" (they are wiki pages reached through the
 `docs -> ../DaemonCores-VE.wiki` symlink), and the
 [kernel nvidia PVE host plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan) note about
 `docs/kernel-patches.md` now states that this page lives in the
 **debian-bootc** wiki, not in this one.

## 2026-10-31 — pvect-ostree: all container volumes via the PVE storage API

- The writable layers (mp0=/etc, mp1=/var, mp2=/usr/lib/bootc) are now PVE
 mp VOLUMES on SSD-600G-VM-DISKS allocated by `create`/`normalise`/`migrate`;
 the hard host-path binds under /var/lib/pvect-ostree (invisible to PVE: no
 vzdump/move/quota/UI) are a retired model, moved by the gated `migrate`
 subcommand (refuses production vmids without PVECT_MIGRATE_GO=1).
- The per-CT composefs sysroot lives INSIDE the rootfs volume
 (pvect-ostree/sysroot): re-pullable, jetable, no global host sysroot —
 deploy/rollback/destroy/adopt are per-CT; the pre-mount wipe spares it.
- publish uploads the seed template to local-btrfs:vztmpl/<stack>.tar.gz
 through the storage API; payload/relocation sidecars now live beside the
 recorded compose source. The legacy plugin storage 'ostree' is removed by
 the new `retire` subcommand (refuses while volumes remain); the plugin type
 stays installed for migration reads only.
- Verified live on the test host after the prototype phase (list in the state
 file ~/.hermes/plans/lxc-migration-state.md; this entry finalised at the
 end of that phase).

## 2026-10-30 — pvect-ostree: publish --no-test + PVE 9 upload staging

- `pvect-ostree publish <compose.yml> ... --no-test` builds without the
 healthcheck smoke gate (compose2bootc `convert --no-test`, promote ungated);
 `build` alone keeps the gate. Needed for stacks that hold the single Forgejo
 Actions connection: a smoke-test runner would register against the same
 Forgejo and conflict with a production runner.
- publish now stages the seed tar at /var/tmp/pveupload-<hex> and passes it as
 -tmpfilename to the storage upload API: PVE 9 rejects a plain -filename
 path ("missing temporary file name"). NO_TEST is a top-level global so the
 cmd_build re-parse keeps publish's choice.
- Verified live on the test host: local-btrfs:vztmpl/forgejo-runner-r2.tar.gz
 and local-btrfs:vztmpl/forgejo-runner-gpu-r2.tar.gz published with --no-test
 (compose sources + payload/RELOCATIONS sidecars under
 /var/lib/pvect-ostree/compose/forgejo-runner{-gpu,}-r2/; secrets under
 /etc/compose2bootc/forgejo-runner{-gpu,}-r2.env, chmod 600).
- pvect-ostree and compose2bootc on the test host updated in place
 (pre-change copies kept as *.bak-no-test).

## 2026-10-29 — standard kernel helper + production kernel entry in packages.yml

- DaemonCores-CI scripts/kernel_helpers.sh: the kernel build primitives of
 BOTH modes (kernel.org for debian-bootc, PVE packaging for the VE
 kernel-pve) standardised — fetch, canonical patches consumption
 (patches.yml file OR the native PATCHES_JSON export of an entry's
 `patches:` key), kconfig merge, flavour KCFLAGS, deb-pkg build; sourced
 by deb_helpers.sh so the builds call them implicitly. HELPERS_VER → 3
 in every consuming entry of both manifests.
- DaemonCores-VE: the kernel-pve class entry in packages.yml is now THE
 production path (class-variants x64v1/v2/v3, arm64 coded and disabled
 via the kernel-arm manifest-expand flag; debs published to the APT repo
 like any other package, installable in the bootc images from it). The
 dedicated kernel-pve workflows (CI reusable + VE caller) are DEPRECATED
 (cron removed, dispatch only) and will be removed when the in-flight
 kernel lane lands. details: [the vanilla kernel plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan).
- debian-bootc: linux-image + linux-modules-arm-device converted to the
 helper; lib/kernel-source.sh and lib/kernel-patches.sh retired
 (kernel-signing.sh and kernel-prepare.sh stay repo-local); pytest green
 (75 passed on 69 test functions, parametrized, incl.
 tests/test_kernel_helpers.py).

## 2026-10-30 — bootc-installer lane: GPU detection + NVIDIA EULA flow


- The install-time EULA flow of [GPU-Support](GPU-Support) is implemented in
 the debian-bootc installer lane: `gen-recipe.py` now emits the
 `<tag>-nvidia_<arch>` twins of every Containerfile carrying
 `LABEL org.daemoncores.nvidia-image` (marked `"nvidia": true`), and the new
 `nvidia-eula-stage` helper does `probe` (lspci NVIDIA), `text`/`consent`
 (only the exact word `ACCEPT` records the flag) and `select`
 (the twin requires a detected GPU AND the flag, the public image never
 does; it rewrites `recipe["imgref"]` in place).
- The EULA text ships as
 `/usr/share/debian-bootc/nvidia-eula.txt`, verbatim-pinned to the
 GPU-Support consent paragraph by a unit test (skipped without the wiki
 clone); the ISO adds `pciutils` for `lspci` and the polkit rule lets the
 live user run the helper.
- Validated by unit tests only (13 new tests + the gen-recipe twin tests, the
 new helper measured at 96% line coverage) — no real ISO run yet: the GUI
 wizard consent page and a live ISO validation remain PENDING.

## 2026-10-29 — generic GPU support: two images, every vendor

- The arbitration (lead, corrections 30/10 session, ADOPTED): TWO images
 per microarch on CI, VE and debian-bootc — the public image carries every
 vendor (kernel modules in the merged build + firmware + mesa/vulkan +
 rocm/oneAPI), the `<tag>-nvidia` twin adds the proprietary NVIDIA driver
 (DKMS against the in-image kernel) and is built only with the
 `gpu_driver_images` input, EULA accepted at install time by the
 bootc-installer (variant frozen after install, `bootc upgrade` follows).
 New [GPU-Support](GPU-Support) page holds the vendor × level matrix, the
 EULA flow and the consent text to pin before any public `-nvidia` build.
- Kernel: vendor configs live as transverse modules in the single kernel
 build — `kernel-pve/kconfig/gpu/{amd,intel,nvidia}.cfg`, merged by the new
 `KERNEL_GPU` env (kernel-pve.build script, default `all`), plumbed as a
 `gpu-sets` input of the CI `kernel-pve.yml` job. Arbitration: merged
 config, not a build matrix.
- Deb lane: manifest-expand gained `when.gpu-driver` (CI `eb7cc60`,
 mirroring the unsigned-kernel twins) so the EULA-restricted proprietary
 NVIDIA libraries stay out of public plans and ship only on a private,
 dispatch-only opt-in build; credentials would ride `secret-env`, never
 hashed.
- LXC glue: new `dc-gpu-lxc` custom deb (probes the host nodes live:
 /dev/dri for AMD/Intel, /dev/nvidia* + the user-space libs for NVIDIA;
 groups video/render/compute; --apply is idempotent and GO-gated) —
 registered as a `custom` variant and installed by the Containerfile,
 same device-bind pattern as the verified portail-runner-gpu config.
- Firmware: verified inherited, not added again — the published debian-bootc
 base already installs `firmware-linux-free firmware-linux
 firmware-misc-nonfree` (amd64 adds the microcode packages), covering
 AMD/Intel GPU blobs by default.
- Everything build-only: no host install, no live GPU touch (PENDING GO;
 the VM 100 idle window keeps the GPU free for the later driver lane).

## 2026-10-29 — docs/ tree folded into this wiki

- The repository `docs/` directory is gone: it became a direct
 `docs -> ../DaemonCores-VE.wiki` symlink. The former
 `docs/architecture.md` is now [Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture),
 the long-form trade-offs of `docs/justifications.md` are merged into
 [Handoff-Decisions](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Decisions), the four plan documents landed as
 dedicated pages (`ci-catchup-plan`, `compose-lxc-proposal`,
 `compose-variant-a-plan`, `kernel-nvidia-pve-host-plan`) linked from
 Home and _Sidebar. All repository references were re-pointed and the
 obsolete docs-wiki-sync workflow removed.

# Handoff — changes

## 2026-10-30 — qcowbind prototype to v2: qcow/share formats, virtiofs VM face

- The qcowbind prototype
 (`workflows/bootc-debs-builder/qcowbind/`, commits `c0edc05` + `29fc449`,
 wiki [qcowbind-design](qcowbind-design)) moved to the v2 volume model with
 neutral naming only: format `qcow` (`<name>.qcow`, per-CT, size in the CT
 conf, `pct resize` standard path) and format `share` (`<name>.share`,
 bound by N CTs AND KVM VMs through virtiofs on the one host-side mount,
 size NEVER in a consumer conf — one resize point through the new
 `qcowbind-resize` helper; `pct resize` on a share is refused by the
 plugin).
- Guards: one CT per `qcow`; VM-disk attach of the qcow2 permanently
 refused (`_vm_refs` classifies a disk attach against a sanctioned
 `virtiofsN:` line); share CT-conf `size=` refused by the bind helper;
 the mount-consistency audit stays (dies loudly on divergence).
- compose2bootc emits the `.share` grammar for `x-shared` volumes
 (selftest green); plugin spec tests: 50 sandboxed assertions with
 stubbed PVE (`t/run-tests.sh` all green), nothing touched on the hosts —
 deployment (storage registration, plugin install, virtiofsd
 verification on the custom PVE) remains a separate the project GO lane.

## 2026-10-30 — LXC portail cutover, runners, kernel lane drafted

- Cutover realised: VM 100 stopped, CT 120 `portail` validated as the
 sole carrier; official guest naming applied (traefik=110, portail=120,
 portail-runner=121, portail-runner-gpu=122, synapmail=130); test guests
 9990/9995/9998 destroyed together with their stateroots and refs.
- Runners : CT 121/122 up with writable `/data` (image derived from
 `data.forgejo.org/forgejo/runner:13`), ZFS datasets `SSD-600G/ia-ssd` and
 `ia-hdd` created and bind-mounted into both; runners re-pointed to the new
 forgejo at <lan-ip> (no re-register — the restored DB already held the
 runner rows; heartbeats verified in the CT 120 database).
- The kernel plan (`docs/kernel-nvidia-pve-host-plan.md`) drafted, committed
 and pushed: VE `aea3293`, CI `ca995e0`. Verified first: the Debian bootc
 kernel pipeline is NOT the CI blocker; the PVE kernel + XanMod route is
 retained as a separate CI job.
- Overlay restructure lane finished and pushed (mirror-tree patches for
 pve-manager, qemu-server, libpve-storage-perl, libtemplate-perl; fixes to
 the S8 status placeholder, a perl `@_;` regex bug, the S7 `PVE/PVE/`
 staging bug, two perl syntax errors in Bootc.pm/Status.pm, 9.2.9
 re-anchors).

## 2026-10-30 — Full Pipeline startup failures repaired

- The VE thin caller lost `actions: write` when the reusable CI workflows
 migrated; the shared pipeline's apt-key rotation job and the stale-deb
 artifact cleanup (`wave0`) request `actions: write`, so GitHub rejected
 every push run at startup since early August (chronic `startup_failure`,
 empty jobs). Fixed: `actions: write` restored on the caller
 (DaemonCores-Phone carried the same defect and was fixed the same way).
- `gpu_driver_images` was the only `boolean` input in the
 full-pipeline/bootc-build chain, against the house rule that dispatch
 knobs stay strings so an empty value on push/schedule is tolerated; a
 boolean input rejects `''` and kills the run at startup. Both declarations
 are now `string` with quoted `'false'` defaults; the shell gate
 (`GPU_DRIVER_IMAGES == "true"`) is unchanged.
- debian-bootc was never affected (its caller neither grants the missing
 permission chain differently nor forwards the gpu image knob).
- The first real VE pipeline in months then failed `wave0` at the
 "Delete old artifacts" step: `gh` was not installed in the repo's buildenv
 image (`workflows/env.yml` never carried the section debian-bootc has had
 since the reusable build-one-deb started calling `gh api DELETE` inside the
 container). Ported verbatim (§5, sha256-pinned, arch-aware); the next run
 rebuilds the buildenv hash and wave0 clears.
- Follow-up on the same env.yml: the VE yq download was still hardcoded to
 `yq_linux_amd64` (a wrong-arch exec error killed the arm64 buildenv build as
 soon as a content check executed it). Replaced by debian-bootc's
 arch-aware, sha256-pinned download (v4.54.1, content-checked).
- Same diagnosis, deeper: the VE buildenv carried no packaging toolchain at all
 (repack overlay dry-runs died on `patch: command not found`; source-build and
 kernel classes would never have built). Ported the full debian-bootc phase-2
 kit (dpkg-dev/binutils/autotools/meson/bison/flex/...) extended with the
 kernel needs (bc, libelf-dev, dwarves, kmod, debhelper, patch).
- The multiarch triplet translation had to land in BOTH overlay paths: the
 packages.yml overlay classes run `deb_overlay_apply` from deb_helpers.sh
 (its own dry-run sees the patch copy before apply_overlays.sh is reached),
 so deb_overlay_apply translates the .patch copies in its scratch dir when
 BUILD_ARCH=arm64 (DaemonCores-CI f29a01a; validated 41035730544: libtemplate
 arm64 now builds).
- proxmox-kernel-helper arm64 stays red by design: the PVE arm64 mirror still
 serves 9.2.0 while amd64 serves 9.2.1, and the regenerated 9.2.1
 pre-images cannot apply on 9.2.0. The drift path keeps the last-good deb
 and the cache hash (broken-build warning + issue). Heals when the mirror
 catches up, or with an explicit version pin in the manifest (arbitrage).
- First-run residue fixed in the same night: the kernel-pve entry consumed the
 PVE mirror over https (the runners' https path to download.proxmox.com trips
 a CDN SNI mismatch — the deb classes already use http) and its key fallback
 could not use the sha-pinned keyring baked into the buildenv; the overlay
 directory names did not match their package names yet (`ifupdown2` against
 `ifupdown2postinstall` on disk, chrony/openipmi alike); and
 `usr/sbin/ifupdown2-autoconf` had lost its executable bit (same defect
 debian-bootc fixed in `954c21b`).
- STILL OPEN (recorded for arbitration, not silently redesigned):
 1. kernel-pve resolves its version from `apt-cache policy proxmox-kernel-7.0`
 — that package does not exist in the PVE trixie repo (6.14-era kernels).
 The declared base is mainline 7.3, so the correct path is the helper's
 kernel.org source mode (`kernel_fetch_source`) or an explicit version
 arbitration.
 2. source-build-pve-cluster: dpkg-checkbuilddeps cannot install the PVE build
 deps in the bare buildenv container (corosync dev libs, libpve-common-perl,
 rrdtool tooling...). Needs a real build-deps lane for the pmxcfs source
 build.

## 2026-10-29 — pvect-ostree deploy rewrite and build-model refactor

- `d3cbf13` deploy rewritten without `ostree container` builtins (way (c)):
 export→flatten→`ostree commit` → manual deployment_write → composefs.
- `9fcee2f` standalone `normalise` subcommand, digest-store composefs,
 deploy path by mtime, os-release seeded as a file, registry/policy shipped
 for nested podman (`b556cd2`), writable `/usr/lib/bootc` shadow
 (`34701ce`), resolver seed (`b0439ab`), default policy (`21306f9`).
- Packaging model refactor on the house shape: packages.yml variant dedup
 (`f88ad30`), helpers imported implicitly by the builder (`f3a337e`,
 `8aa24c1`), deb-overlays lib (`d557609`, `62a3774`), image/env/tests stage
 repair on the shared CI contract (`aee6baa`), zfs mountpoint repack
 (`3f370de`), pct compose publication (`b331d14`), variant A plan drafted
 (`275b7d7`).
- `c7ce948` compose `PublishPort=${VAR}` placeholders resolved through
 systemd drop-ins (the generator does not interpolate from
 EnvironmentFile).

## 2026-10-24 and before

- Overlay patches moved to the mirrored file paths (`cf58250`, with
 DaemonCores-CI `5a2d300`), validated by real application on
 `dpkg-deb -R` trees plus `patch_guard.py`.
- `reboot_timeout: 300` declared in `workflows/tests.yml` (`77d0db9`): the shared
 tests-manifest check requires it. Estimate, not yet calibrated by a real run.

- `domain-set` (ExecStartPost of `networking.service`) no longer calls `dhcpcd`
 (not installed; the image uses ISC `dhclient`). The DHCP domain is read from
 the `dhclient` lease of the interface holding the first global IPv4 address,
 falling back to `local`. Previously the script died with status 127, so
 `/etc/hosts` kept only the loopback bootstrap entry and `pve-cluster`
 (pmxcfs) refused to start. Validated in a container with a fixture lease
 (domain rendered / `local` fallback, exit 0); the old script exits 127 there.

- `PVE/Bootc.pm` called `get_vmlist` through an import that `PVE::Cluster` does
 not export (`@EXPORT_OK` holds only the `cfs_*` helpers), which broke every
 PVE daemon at `require` time. It now calls `PVE::Cluster::get_vmlist()`
 fully qualified, like `API2/Bootc.pm`.

- `PVE/API2/Bootc/Status.pm`: the shutdown `timeout` parameter used a standard
 option (`timeout-schema`) that Proxmox does not define, so `PVE::API2::Bootc`
 failed to compile and pveproxy/pvedaemon could not start. It is now an inline
 integer schema like the one in qemu-server.
- `PVE/API2/Bootc.pm` / `PVE/API2/Bootc/Stacks.pm`: Proxmox forbids a regex path item (`{vmid}`) next to fixed items at the same level, so `PVE::API2::Bootc` failed to compile and pveproxy could not start. The stack and template endpoints now live under `nodes/{node}/bootc-stacks`; the web UI uses the new paths.

## 2026-11-04 (nuit) — nvidia-tune: pcie_aspm.policy=performance cross-brand knob

`dc-gpu-nvidia-tune` forces `pcie_aspm.policy=performance` (idempotent sysfs
write, skip when the node is absent) — the PCIe L1 exit-latency knob costs
dense decode dispatches on every GPU brand (measured ~+10% on Radeon dense,
owner-ordered 04/11 sweep). Conf knobs stay split by profile on the
debian-bootc side: the IA set carries the VRAM-reserve `RMInstLoc2` knob,
the gaming set keeps the stock reserve (display path stability).


## 2026-12-15 - shared rootfs conversion, real sizes, stack update, CT safety

- Every CT of both hosts runs on the shared ostree sysroot: 10 on gab-srv-a (100, 101, 106, 107, 121, 122, 123, 124, 125, 130) and 5 on iartistique (102, 103, 104, 131, 140); each rootfs volume is a fresh empty subvol on the `ostree` storage and the old one is freed only after the CT runs.
- The storage plugin lists those rootfs volumes with their real size (sidecar file next to the volume), so Proxmox no longer shows 0 B.
- `update-stack` redeploys every CT of a stack after a promoted rebuild; an unchanged image id skips the redeploy entirely.
- One operation per CT at a time (per-CT flock): two concurrent deploys used to leave the CT stopped with a stale /etc view. An update that fails past the shutdown restarts the CT on its previous deployment.
- The allocation seed template is generated locally (`pvect-ostree create` no longer downloads a Debian template).
- Commits: 68ff28c and the safety commit that follows it, branch feature/tk-6fec89-persistent-sources; 80 tests PASS, shellcheck clean.

- Commit d512792 (same branch, 80 tests PASS): one operation per CT at a time (per-CT flock on `/run/lock/pvect-ostree-<vmid>.lock`), and an update that fails after the shutdown restarts the CT on its previous deployment instead of leaving it down.

## 2026-12-16 - zfsdir: volumes from pct and the UI, whole-container snapshot

- `PVE::LXC` allocates a `zfsdir` volume as a subvol carrying its quota. This adds a
  `pve-container` overlay (`pve-container/usr/share/perl5/PVE/LXC.pm.patch`, +dcve1) and
  supersedes the "pve-container is not patched" invariant of compose-variant-a-plan.
- The pvect-ostree rootfs supports snapshots: the immutable view is pinned to the
  deployment commit the container ran (`pvect-ostree snapshot*`), so containers sharing
  an image are not affected by one rollback. `update` drops the pin.
- A composefs view reports source `composefs`, type `overlay`: the mounted test now
  reads both, and unmount removes every stacked layer.
- Validated on a PVE host with a throwaway container through `perl -T /usr/sbin/pct`:
  create with quotas, snapshot, vzdump in snapshot mode, rollback (also across an image
  update), resize, destroy.

## 2026-12-16 - zfsdir: VM disks, one dataset per VM

- VM disks (qcow2/raw/vmdk) are image files handled by the dir code inside
  `<zfsroot>/images/<vmid>`, created with the first disk and destroyed with the last.
- zfs error text now reaches the caller (it was collected and dropped, so the
  "does not exist" answer was never recognised).
- Validated with `qm`: create, list, live snapshot with RAM, rollback, resize, destroy.
- Seen on the way, outside zfsdir: with qemu-server 1:9.2.1+bootc1 a VM without an
  explicit `machine` fails to start (`Bus 'pci.0' not found`), with or without a disk.

## 2026-12-16 - zfsdir: shared volumes

- Option per volume, never a default: `pvesm alloc <store> <vmid> share-<name>.subvol <size>`
  creates `<store>:share/share-<name>.subvol`, attached to each container with
  `pct set <vmid> -mpN <volid>,mp=/srv/<name>`.
- Owned by no guest: destroying a container keeps it; `pvesm free` removes it.
- Like a bind mount, it stays out of container snapshots and rollbacks, so one
  container cannot rewind what the others see. Not covered: VM access.
- Validated with two containers: write in one, read in the other, rollback, destroy.

## 2026-12-16 - zfsdir: old directory storage retired

- Container writable layers now default to the zfsdir storage through
  `MP0_STORAGE`, `MP1_STORAGE` and `MP2_STORAGE` on the host; the old directory
  storage is removed from `storage.cfg`. Its dataset is kept until the owner
  destroys it.
- Validated: `pvect-ostree create` without storage flags, start, destroy.
- This supersedes the "no change to pve-container" non-goal of
  compose-variant-a-plan: `PVE/LXC.pm` is now patched for zfsdir volumes.
- Open, unrelated to storage: with qemu-server 9.2.1+bootc1 a VM without an
  explicit `machine` fails to start (`Bus 'pci.0' not found`); `q35` starts.

## 2026-12-17 - zfsdir: POSIX ACLs on container volumes

- Container volumes are now created with `acltype=posixacl` and `xattr=sa`, as
  PVE does for its own ZFS subvolumes. Without it a volume inherits the pool
  setting; on a pool with ACLs off, copying a container filesystem fails on
  `/var/log/journal` (rsync exit 23).
- Datasets created before this change need `zfs set acltype=posixacl`.

