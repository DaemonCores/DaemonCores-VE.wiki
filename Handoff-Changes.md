## 2026-11-04 02:5x — separation: the fork layer only (R-804)
- packages.yml: repacked = pve-manager +dcve2 only; overlay-tree = ifupdown2 (+bootc5, the fork exec
  tools); custom + pve-cluster source build unchanged; upstream-all, chrony, openipmi, kernel-pve and
  the other repacks move to proxmox-ve-bootc (the vanilla +bootc1 set is consumed through the base).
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

## 2026-11-03 12:55 — the engine owns the shared kernel set; distfetch retired
- DaemonCores-CI `128d4d0` owns `build-deb/kernel-shared/` (the canonical
  patches-shared.yml + kconfig fragments incl. gpu/), exported as
  `CI_KERNEL_SHARED`; VE `654c8fb` consumes the export (no DC_DATA_REF / no
  dc_data_fetch / no raw dist fetch), resolves the rolling PVE kernel
  version from the repo (no pin) and the patch series from the real kernel
  Makefile; lane-local sur-rides restored in `kernel-pve/kconfig/`
  (thp-never.cfg). debian-bootc `35f4d6d` dropped its carbon copy — the
  12:00 pin retarget below is RETIRED (history kept).

## 2026-11-03 — shared kernel data renamed in debian-bootc: pin retargeted
- debian-bootc `7733e6f`: the DATA-only `kernel-pve/` dir (PVE-lane name, no PVE build there) is renamed into the existing kernel data dir — `workflows/bootc-debs-builder/kernel/patches-shared.yml` + `kernel/kconfig-shared/` (a COMMON kernel set, two consumers, not a PVE set). VE `830f1ce`: `DC_DATA_BASE` now pins `7733e6f` at `.../bootc-debs-builder/kernel`, fetch paths `patches-shared.yml` + `kconfig-shared/{x86-common,x64v1,x64v2,x64v3}.cfg` and `kconfig-shared/gpu/*.cfg`; sha pins updated (patches 9139bbe2…, x86-common unchanged 0171eb6a…, gpu 4aa81a27… / d4c0eecb… / f075dc68… — only the fragment header comments changed). Fetched and sha-verified at `7733e6f` before the push.

## 2026-11-03 — kernel-PVE GPU kconfig fragments: VE references debian-bootc by hash
- `bef03ff`: the `kernel-pve/kconfig/gpu/{amd,intel,nvidia}.cfg` copies are GONE from VE. The canonical fragments live in debian-bootc (`workflows/bootc-debs-builder/kernel-pve/kconfig/gpu/`, lane `726c454` / snapshot `2250223`); the VE kernel-pve build fetches each fragment from debian-bootc at the pinned commit and verifies its sha256 (amd 343c1317…, intel 1cad03a5…, nvidia 0c4c30b7…) before merging (hash-export pattern, same as the remote patches). `GPU-Support.md` updated (`17c6f90`).

- (E) `229c49a`: the `Containerfile` no longer describes GPU image content. `LABEL org.daemoncores.nvidia-image`, the `GPU_EXTRA_PKGS` build-arg and the whole `<tag>-nvidia` twin RUN are gone — the NVIDIA driver lane belongs to debian-bootc (owner order 2026-11-03) and VE consumes it through apt. KEPT and declared as config-compatible (no image descriptor): the transverse kernel GPU config sets `kernel-pve/kconfig/gpu/{amd,intel,nvidia}.cfg` (merged by the kernel-pve build, proven green in run 41576191794 wave0 `kernel-pve-x64v1/v2/v3`) and the `dc-gpu-lxc` deb (runtime glue, built and installed in the image).
- (F) `dba07ca`: `kernel-pve/patches.yml` deleted (its content lived verbatim in the native `patches:` key of the kernel-pve entry, hashed via PATCHES_JSON); the committed `patches.lock.json` of every repack/overlay lane removed (7 files) — `deb_overlay_apply` prunes them and never reads one; `**/patches.lock.json` is now git-ignored with an explicit exception for `pve-cluster-src` (its lock is a real build input: `deb_source_build` reads it through `patch_guard.py`, lane pinned to `UP_COMMIT`). All package content hashes change once: the run after the push rebuilds everything.
- (H) run 41542099345 (both `Build ISO / build-iso (arm64)` and `(amd64)` failing, `manifest unknown: iso_amd64` / `iso_arm64`, exit 125): the plan job set `iso=true` because the repo has no `Containerfile.iso` and the CI of that moment had no gate — DaemonCores-CI `95e8cfb` ("full-pipeline: skip the ISO stage when the repo ships no Containerfile.iso") closed it on CI main. Proof: the subsequent VE push run [41576191794](https://github.com/DaemonCores/DaemonCores-VE/actions/runs/41576191794) skips `Build ISO` and is green end to end, arm64 debs + arm64 image included.

- (H2) iteration 2 (run 41611788184): arm64 `Build images` died at the base build, `exec container process /bin/bash: Exec format error` after `WARNING: image platform (linux/amd64) does not match the expected platform (linux/arm64)`. Cause: `Containerfile.base` FROMs `ghcr.io/daemoncores/debian-bootc:latest`, a SINGLE-amd64 manifest (same digest as `latest_amd64`, registry API). Fix `2301225`: `FROM :latest_${ARCH}` with `ARG ARCH=amd64` (the builder passes ARCH per arch job).
- (H2bis) iteration 3 (run [41614002966](https://github.com/DaemonCores/DaemonCores-VE/actions/runs/41614002966)): arm64 image died in the apt resolver — `pve-manager:arm64=1:9.2.25+bootc1 Depends libpve-cluster-api-perl (>= 9.1.8) but it is not going to be installed` (arm64 PVE index tops at 9.1.6; the amd64 image passed the same run). Fix `c509d25`: the libpve-common-perl entry becomes the `upstream-all` class and publishes the unmodified Architecture: all `libpve-cluster-api-perl` from the amd64 index too.
- (H3) iteration 4 (run [41616269196](https://github.com/DaemonCores/DaemonCores-VE/actions/runs/41616269196)): `libpve-cluster-api-perl 9.1.8 Depends libpve-cluster-perl (= 9.1.8) but 9.1.7.1+dcve1 is to be installed` — exact pin unsatisfied on arm64 (repo 9.1.7.1+dcve1, upstream arm64 9.1.6). Fix `95a3f26`: `libpve-cluster-perl` joins the `upstream-all` class (Architecture: all, no exact reverse pin on our side).
- (G) verified DONE-PROVEN: the proxmox-kernel-helper overlay is the house shape (5 git `.patch` at the mirrored path of the patched file + 6 empty `.delete` markers at the mirror, `patches.lock.json` dropped with F); live proof — run 41576191794 wave0 `repacked-proxmox-kernel-helper` success, run 41611788184 wave0 `repacked-proxmox-kernel-helper` success after the lock removal, and the boot test `proxmox-kernel-helper repacked` in `workflows/tests.yml`.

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

## 2026-11-01 — kernel-pve: packaging clone fallback and DEB_ARCH
- Patch `0014-mm-vmscan-swappiness` needs `fuzz: 2` on the pinned Ubuntu mirror tree (dry-run of all 20 manifest patches: only this one needs fuzz; run 41325749113 `does not apply`).
- `KERNEL_DATA_DIR` was never set in the kernel-pve build (`unbound variable` in run 41327253060); it is now derived from the repo root with an existence guard.
- objtool `klp-checksum.c` of the pinned Ubuntu tree does not compile when libxxhash headers exist (reproduced locally); the build passes `ARCH_HAS_KLP=n` (via DaemonCores-CI `KERNEL_MAKE_ARGS`, `bdc72f0`) unless the merged config sets `CONFIG_KLP_BUILD=y`.



- The packaging clone now walks back to the newest pve-kernel commit whose
 submodule pins are fetchable (DaemonCores-CI `3a11cb4`); the native patch
 stage derives `DEB_ARCH` from `KERNEL_ARCH` (`7939d42`), previously unset
 (`DEB_ARCH: unbound variable`, run 41324168502).

## 2026-11-01 — kernel-pve: silent abort when resolving the kernel version

- `kernel-pve-x64v1/2/3` stopped right after `apt-get update` with no error line (VE run 41317383117, job 124880290693). The build step runs with `-e -o pipefail`; `KERNEL_VERSION=$(apt-cache policy ... | awk '/Candidate:/ {print $2; exit}')` makes awk quit at the first match, `apt-cache` takes a SIGPIPE, the pipeline status is non-zero and `-e` aborts the assignment silently. Reproduced in the `buildenv-amd64` image under `bash -e -o pipefail`: the line after the assignment never ran; with awk reading the whole input (`!s` guard instead of `exit`) it ran and `KERNEL_VERSION=7.0.14-26`. Fixed in `workflows/bootc-debs-builder/packages.yml`. Proven in the pipeline only by the next VE run.

## 2026-11-01 — proxmox-kernel-helper: deletion markers instead of deletion patches

- Proxmox's arm64 index stops at `proxmox-kernel-helper` 9.2.0 while amd64 has 9.2.1; their hooks differ, so a deletion patch pinned to the 9.2.1 content failed the overlay dry-run on arm64 ("Reversed (or previously applied) patch detected", job 124838491157). The six deletion-only patches are now empty `<path>.delete` markers (VE `00a8c07`), handled by `deb_overlay_apply` (DaemonCores-CI `6b599b7`): the file is removed whatever its content, and a marker on a missing file is still drift (exit 3). `HELPERS_VER` of the overlay-tree entry bumped to 7. Applied locally on both the 9.2.0 and 9.2.1 debs: rc=0 each. Proven in the pipeline only by the next VE run.

## 2026-11-01 — pipeline caller: removed input gpu_driver_images

- `full-pipeline.yml` no longer declares `gpu_driver_images` (renamed away by DaemonCores-CI `2bb3b58`), so the caller passing it made every VE pipeline run end in `startup_failure`. The checkbox and its pass-through are removed from `.github/workflows/pipeline.yml`.

## 2026-11-01 — kernel-pve: HELPERS_VER 7, strict patch dry-run

- The shared `kernel_apply_patches` (DaemonCores-CI `8dec319`) applies patches with `--fuzz=0` and no longer uses a hash lock; the kernel-pve entry bumps `HELPERS_VER` to 7 (`86abedb`) so its cache is rebuilt. The kernel-pve lib and the deprecated `kernel-pve.yml` workflow were removed earlier (`d9c9a95`). Whether the XanMod patches apply at fuzz 0 is proven by the next VE run only.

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
