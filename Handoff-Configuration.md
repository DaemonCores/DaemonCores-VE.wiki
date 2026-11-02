# Handoff — configuration

## Build and CI

- The image stages are repaired onto the shared DaemonCores-CI contract:
 `Containerfile.base` FROM the published `debian-bootc:latest`, the main
 Containerfile rewired on `ARG BASE_IMAGE=localhost/debian-bootc-base`;
 `env.yml` lives under `workflows/env.yml`, image tests under
 `workflows/tests.yml`, with a thin `release.yml` caller (edge push /
 stable dispatch).
- `packages.yml` builder: `CI_SCRIPTS` is exported by the DaemonCores-CI
 `build-deb.sh` and points at the shared helpers and `apply_overlays.sh`.
- `HELPERS_VER` env is bumped across entries when a CI-side helper
 changes its shape (the content hash of build-deb does not cover the
 helpers).

## Host toolchain (compose2bootc / pvect-ostree)

- Chain: `compose.yml --[compose2bootc convert/build]--> bootc OCI
 (--smoke test) --> pvect-ostree publish (template on the ostree
 storage) --> pct create <vmid> ostree:vztmpl/<stack>.tar.gz`.
- Secrets stay on the host: `/etc/compose2bootc/<stack>.env` (chmod 600,
 26 keys for the portail stack, never printed).
- Smoke test runtime facts: dedicated `--subnet` with `--disable-dns` and
 static `--ip`/`--add-host` (aardvark-dns fails on the default 10.89.x
 on this host); `pkill aardvark-dns` before a test cycle; AppArmor
 unconfined; `additionalimagestore` `/usr/lib/bootc/storage` seeded with
 the images loaded through the CT store.
- pvect-ostree conf on the host (`/etc/pvect-ostree/pvect-ostree.conf`,
 backup kept): ALLOC_TEMPLATE_MATCH=alpine-.*amd64; the storage targets
 (STORAGE, ROOTFS_STORAGE, TEMPLATE_STORAGE) are now empty by default and
 resolved at runtime from `/etc/pve/storage.cfg` + pvesm/pveam:
 ROOTFS_STORAGE = first ACTIVE storage with 'content rootdir'; STORAGE
 follows it; TEMPLATE_STORAGE = the vztmpl-capable storage that already
 holds templates (pveam), else the first ACTIVE one with 'content vztmpl'.
 An explicit value in the conf (or per-volume CLI flags for create) still
 wins over the resolution. At creation the writable layers are selectable
 per volume: conf keys MP0_STORAGE / MP1_STORAGE / MP2_STORAGE
 (`--mp0-storage S` style flags on `pvect-ostree create`) override the
 resolved ROOTFS_STORAGE for /etc, /var and /usr/lib/bootc individually;
 `--rootfs-storage S` re-targets the rootfs alone, and every explicit
 storeid is validated against the storage.cfg 'content rootdir'
 declarations (unknown storeid = hard error, never a silent fallback).
 normalise_conf and migrate allocate mp volumes on the same resolved
 target. Unit tests: `pvect-ostree/tests/run-tests.sh` (stubbed
 pvesm/pct + synthetic storage.cfg).
- ostree storage registered with `pvesm set ostree --path
 /var/lib/pvect-ostree/sysroot/volumes` (the path is required, without
 it PVE routes rootdir as raw+mkfs).

## Guests (naming and provisioning)

- Official naming: traefik=110, portail=120, portail-runner=121,
 portail-runner-gpu=122, synapmail=130; test guests 999x are throwaway.
- Runner CTs: unprivileged, rootfs SSD-600G-VM-DISKS, nesting+keyctl
 features, `/dev/net/tun` allowed (cgroup device 10:200), writable
 `/data` (mp3), AI scratch datasets bound at `/data/ia-ssd` and
 `/data/ia-hdd`, GPU libraries at `/data/gpu` (mp4, CT 122 only).
- Runners are registered against the forgejo DB restored with the CT —
 never re-register: the uuid equals the hex-ascii of the DB token; a
 fresh `action_runner.last_online` heartbeat is the validation.