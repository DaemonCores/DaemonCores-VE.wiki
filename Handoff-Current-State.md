# Handoff — current state

- Follow-up `68709e4`: the pve-cluster source-build fix also moved to the
  vanilla repo (SRC_VER re-suffixed 9.1.7.1+bootc1); the fork deb manifest is
  now strictly its own builds (pve-manager +dcve2, ifupdown2 +bootc5, the
  dc-* set). The thin thpalways twins carry the DaemonCores twin labels
  (org.daemoncores.twin=latest, per-flavour org.daemoncores.arches) so the
  shared discover tags them latest_<arch>-thpalways / latest-thpalways over
  the primary image; the fork declares base_repo DaemonCores/proxmox-ve-bootc
  (upstream chain: debian-bootc -> proxmox-ve-bootc -> DaemonCores-VE).

## Update 2026-11-04 02:5x — the fork split: DaemonCores-VE builds FROM proxmox-ve-bootc (R-804)

- The separation landed (owner GO 03/11, law = handoff/daemoncores/plan-separation-rebrand.md):
  the vanilla repo [proxmox-ve-bootc](https://github.com/DaemonCores/proxmox-ve-bootc) carries the
  standard PVE packaging + every fix (+bootc1 repacks, openipmi, chrony, kernel-pve lane, openresolv
  chain, hostname/hosts/motd preinstall position). This fork keeps ONLY its layer: pve-manager +dcve2
  (vanilla fixes + the fork Bootc API + pvect payload), the ifupdown2 fork overlay (autoconf +
  domain-set), the dc-* debs and the pve-cluster source build — `c35ba48`. Containerfile.base
  `FROM ghcr.io/daemoncores/proxmox-ve-bootc:latest_${ARCH}`; the fork images thus carry the vanilla
  packages without rebuilding them (no deb is built twice).
- THP = ruling R-804 final: ONE compiled kernel; the VANILLA images bake the
  `transparent_hugepage=never` karg (they boot [never]); the fork ships thin `Containerfile.thpalways-<flavour>`
  twins that remove that karg file alone (same kernel and debs — no second build, [always] restored).
  The former seven `-thpnever` twins and the kernel-pve entry of THIS repo are gone; the kernel lane
  (7 flavours) builds in the vanilla repo.
- Wiki split: the three generic PVE pages (Handoff-Architecture, Handoff-Decisions,
  kernel-nvidia-pve-host-plan) moved to the vanilla wiki; cross-links replace copies on both sides.
- Boot tests adapted: pve-manager must report +dcve; the THP test asserts the marker profile
  (fork full image = never via the vanilla karg; -thpalways twins = always).


## Update 2026-11-03 16:4x — rolling anchor cut fix

- The kernel-pve rolling-version resolution used `cut -d' - '` on the
  `apt-cache search` output — GNU cut rejects the multi-character
  delimiter, so every x64v1..v4 build fell back to a reused .deb (and the
  run went red). Fixed by taking the first whitespace field instead
  (`awk`), same sed/sort pipeline. Commit `c4497b6`+fix; evidence: run
  41636046265 job kernel-pve-x64v4 `cut: the delimiter must be a single
  character` at the anchor resolution step.

## Update 2026-11-03 14:05 — kernel-pve consumes the engine export (supersedes the pinned-reference state below)

- `654c8fb`: the shared set arrives from the DaemonCores-CI
  build-deb/kernel-shared checkout (CI_KERNEL_SHARED) — no DC_DATA_REF, no
  dc_data_fetch, no raw dist fetch. Rolling PVE anchor (newest
  proxmox-kernel-<kernel>-pve of the repo); series resolved by the REAL
  kernel version on the packaged tree; kernel-pve/kconfig/ restored
  lane-local (thp-never.cfg merged last). The -thpalways twin image lane
  (a327268) is unchanged. CI side: DaemonCores-CI `128d4d0`, debian-bootc
  `35f4d6d` (no carbon copy on the bootc lane either). Gates: yamllint/make
  check green, build block bash -n green; make test target does not exist in
  this repo (tests live in the CI repo).

## Where the project stands (2026-10-30)

- **qcowbind prototype at v2** (repo-only, GO-gated for deployment): two
 neutral volume formats — `qcow` (per-CT, size in the CT conf, `pct
 resize` standard) and `share` (multi-CT **and** VM-virtiofs, size
 carried by the volume with one resize point through `qcowbind-resize`,
 `pct resize` on a share refused); VM-disk attach permanently refused;
 mp volumes covered natively through the plugin mountpoint; compose2bootc
 emits `.share` for `x-shared`; spec tests all green in the sandbox
 (never deployed: storage registration, plugin install and virtiofsd
 verification on the custom PVE stay in a separate GO lane). See
 [qcowbind-design](qcowbind-design).
- The **LXC portail migration** to Proxmox is realised and validated on the host
 `the test host`: VM 100 (docker) stopped; CT 120 `portail` is the sole carrier
 (forgejo 3000, portfolio 14321, git-pages, postgres all healthy), runners
 CT 121 `portail-runner` + CT 122 `portail-runner-gpu` are up with writable
 `/data` and reconnected to the new forgejo (<lan-ip>), CT 130
 `synapmail` is running and validated. Guest naming is official:
 traefik=110, portail=120, portail-runner=121, portail-runner-gpu=122,
 synapmail=130; test guests use the throwaway 999x range.
- **Caveat on the cutover**: the relay `<gateway-domain>:2222` and the pages
 domain still point at VM 100 services. Re-pointing the gateway belongs to
 and is the proxy lane's territory, untouched meanwhile. Revert is
 `qm start 100`.
- **pvect-ostree** now carries the full deploy path without the removed
 `ostree container` builtins (deploy rewrite, standalone `normalise`,
 digest-store composefs, os-release seed fallback, `cd /` cwd guard).
- **Packaging**: the bootc-debs builder now runs on the house model —
 deduplication via manifest variants (one entry per package class), helpers
 imported implicitly by `build-deb.sh` in the build shell, overlay
 `.patch` files at the mirrored path of the patched file with a
 `patches.lock.json` per package. `proxmox-kernel-helper` is converted
 (mirror = 5 git `.patch` + 6 empty `.delete` markers + lock, entry is a
 `repacked` variant, no `helper-entry` class left); `deb_overlay_tree`
 re-verifies the rewritten `Version:` and the `EXTRA_EXEC` exec bits
 (`deb_helpers.sh` supports deletion patches via `--remove-empty-files`,
 `HELPERS_VER: 2`).
- **kernel-pve lane** is drafted (VE `aea3293` + plan docs) and committed
 upstream in DaemonCores-CI (reusable `kernel-pve.yml`): PVE kernel +
 XanMod patches, 3 transverse OCI variants (x64v1/v2/v3) selected at
 install time by bootc-installer, ARM coded but disabled.
- **kernel-pve REAL BUILD confronted 2026-10-30** (artifacts-only, no
 install/reboot — K-04 still GO-gated): podman container on the PVE host
 `the test host`, debs in `/root/kernel-deb` (never the repos), cpuset 8-15
 (CPU only), dedicated podman store. The run surfaced five real defects,
 all fixed and pushed: the shared `kernel_pve_prepare` dropped the git
 linkage `make deb-pkg` requires and never committed the patch set (ported
 verbatim from the lib: `cp -a`, gitdir remap, core.worktree repoint,
 pre-deb-pkg commit); the version resolution grabbed `Installed: (none)`
 instead of Candidate; the kconfig fragments lacked trailing newlines (the
 append-merge fused the next fragment into the last line); the native
 patch set had diverged from the reviewed `patches.yml` (retired
 0003-kbuild-sms, dead 0002 filename → 404, unapplicable clearlinux 0004
 — realigned to the 20-patch reviewed set); and the entry's build deps
 omitted `debhelper libdw-dev` (dpkg-checkbuilddeps) and later `gawk`
 (`modules.builtin.ranges: gawk: not found`, Error 127 at the end of the
 real compile). Lane workarounds
 (NOT repo code): http:// for download.proxmox.com (the https path on this
 network is TLS-intercepted, 401 nginx), pre-mounted keyring from the
 host, mikefarah yq binary (the CI buildenv ships it in /usr/local/bin via
 build-env.yml; the bare debian lane only had the kislyuk
 Debian yq which rejects `strenv`), seed config from the running PVE
 `/boot/config-7.0.14-14-pve` (pre-mounted-seed support ported into the
 helper). One more CI-wide fix: jq/`yq` filters used the invalid `\{`
 string escape (real jq + the Debian yq both reject it) — fixed in
 `kernel_helpers.sh` and `expand.jq`. The `make deb-pkg` SOURCE package
 path is structurally broken for the PVE mode (mkdebian regenerates
 `debian/` after the pre-build commit and dpkg-source refuses its own
 diff, fuzz not allowed): the entry now builds with `bindeb-pkg`
 (the debian-bootc mode, same binary deb set) — `deb-pkg` source package
 remains an open item if a linux-source deb is ever needed.
- The three modified `custom` class entries were confronted too (local
 bwrap-free replay of `build-deb.sh` + `deb_helpers.sh` in containers /
 on the host): `pvect-ostree` 1.0.0 and `compose2bootc` 0.1.0 build clean;
 `dc-gpu-lxc` needed two fixes — `deb_custom` chmods `DEBIAN/postinst`
 unconditionally (this entry has none; helper now tolerates an absent
 postinst, `HELPERS_VER: 4` bumped across entries) and its control lacked
 the final newline (dpkg-deb refuses: "fin de fichier dans la valeur du
 champ Description"). Local tests 96 passed (DaemonCores-CI), VE
 pvect-ostree run-tests pass; `qcowbind` has a tree but NO manifest entry
 yet (reste).

## Phased plan (ordered queue, from the master state file)

- – [DONE 2026-10-30]: smoke, deploy validation, restore, OIDC,
 synapmail, cutover portail, runners.
- [PENDING]: nvidia RTX GPU into CT 122 — requires the host-side
 nvidia driver to be shipped inside the bootc host image (never apt
 in-place), then bind-mount `/dev/nvidia*` into 122 with the already
 prepared mp4 `/data/gpu` libraries. GO-gated. The glue is written and
 shipped: `dc-gpu-lxc` (see [GPU-Support](GPU-Support)); kernel GPU
 configs and the `when.gpu-driver` opt-in mechanism landed, only the
 driver build/reboot window is needed.
- [PENDING]: proxy VM transition (wireguard must be validated from
 outside before any VM is stopped; the relay IS the proxy VM).
- [PENDING]: AI data (70–128G) zfs send/recv + bind mounts (last).
- [PENDING]: perf measurements of CI (920s VM → target ~195s).
- S9/S10 [DONE 2026-10-30]: the Bootc guest-type UI ships as hunks of
 `pvemanagerlib.js.patch` — S9 wiring (tree section, Workspace button,
 node menu) and the appended `PVE.bootc.*` classes; the API gained the
 `compose/{stack}` publish endpoint and the wrapper the
 `publish`/`templates`/`compose-read` verbs. Validated with
 `apply_overlays.sh` on the 9.2.9 deb tree, `node --check`, `perl -c`
 and `patch_guard`; no live deployment yet.
- pve-cluster S1–S4 [DONE 2026-10-29, deb built 2026-10-30]: the pmxcfs S1-
 S3 C hunks (VMTYPE_BOOTC, dir/vmlist mapping, create_symlinks bootc link)
 and the Perl S3/S4 hunks ship through ONE source build: the new
 `source-build` class of `packages.yml` (variant `source-build-pve-cluster`)
 drives the shared `deb_source_build` helper (DaemonCores-CI `dee562b`,
 HELPERS_VER 3) over the upstream git tree pinned at `66c87e0` (= 9.1.7) —
 patch_guard on the pristine tree against `pve-cluster-src/patches.lock.json`
 (re-hashed 2026-10-30: the original lock recorded POST-patch content and
 would have rejected every build), overlays re-targeted onto `src/PVE/...`,
 version `9.1.7.1+dcve1`, five debs built (`pve-cluster`, dbgsym,
 `libpve-cluster-perl`, `libpve-cluster-api-perl`, `libpve-notify-perl`).
 The repacked `pve-cluster` and `libpve-cluster-api-perl` variants are
 retired (one consistent set, no same-name collision in the APT repo).
 Build validated for real in a Debian trixie container (deps glib/fuse/
 sqlite/libqb/rrd/corosync resolved from debian/control + pve-no-subscription,
 no root install on the host); pmxcfs binary carries `nodes/<n>/bootc`,
 Cluster.pm/Setup.pm carry their bootc hunks. RUNTIME S1-S4 TESTS ON THE
 HOST REMAIN PENDING — never deploy to the host.

## Invariants (never violate)

- The docker VM is read-only (pull only, no writes).
- No data removal while the transition is unvalidated (nextcloud included).
- Secrets: never a value in chat; only key names; `.env` chmod 600.
- Root access to the PVE host follows the private access note (kept out of the wiki).
- Storage through Proxmox storeids (HDD-4T-VM-DISKS, SSD-600G-VM-DISKS)
 or `pvesm`/`pct`, never by hand in a dataset.
- Immutable kernel selection: first-boot kernel/package variant switching
 does not exist on a bootc system — the kernel is part of the OCI commit;
 variants are separate OCI images, selected at install time.

## Impact map (what A touches B)

- Changes to `packages.yml` entry shapes → the DaemonCores-CI
 `manifest-expand` resolver and `deb_helpers.sh` (shared helpers).
- Changes to `pvect-ostree`/`compose2bootc` binaries → re-run the smoke
 tests, sync `/usr/sbin` on the host, and revisit the PCT compose
 documentation page.
- Changes to an overlay package (pve-manager, qemu-server, ...)
 → `apply_overlays.sh` dry-run on a fresh `dpkg-deb -R` tree plus
 `patch_guard.py` before commit; bump `HELPERS_VER` when a shared
 helper changes.
## Update 2026-11-04 — arm64 kernel-pve v3d build breakage turned off lane-side

- Run 41744189386 (a9b3480 relaunch): amd64 lane fully green (4 linux-image
  debs x64v1..v4-xanmod1, publish success) but the three arm64 kernel-pve
  jobs (armv8.0, armv8.2-lse, armv9-sve2) failed identically:
  drivers/gpu/drm/v3d/v3d_submit.c:277-286 in the proxmox pve-kernel
  ubuntu-kernel 7.0.14 submodule references v3d_pm_runtime_get /
  v3d_stats_get implicitly and struct v3d_job without has_pm_ref /
  client_stats / global_stats — the sibling v3d objects compile, only
  v3d_submit.o breaks (the tree's v3d driver is in an inconsistent state;
  no shared patch touches drivers/gpu/drm/v3d).
- Fix `ffe71e5`: the lane sur-ride file (kernel-pve/kconfig/sur-rides.cfg)
  carries '# CONFIG_DRM_V3D is not set' — GPU doctrine: the VE PVE kernel
  debs never compile GPU drivers, GPU comes from the debian-bootc APT repo.
