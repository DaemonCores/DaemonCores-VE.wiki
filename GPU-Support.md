# GPU support — every vendor, one image

Status: design + mechanisms committed, **no live install** — the host GPU
path stays PENDING (GO, separate window; VM 100 idle keeps the GPU free).
arbitration (2026-10-30): ONE optimised OCI image per microarch variant
(x64v1/v2/v3 + arm) carries ALL vendors; the brand is settled by config and
runtime glue, never by an image matrix.

## The invariant

(2026-10-31): **ONE image per variant carries every vendor**, there are no
GPU image twins. The profile is an install-time variable of the
bootc-installer and can be changed later with `dc-gpu`:

- the in-tree drivers (amdgpu + DC, nouveau, i915/xe) are `=m` in the kernel;
  the kernel-PVE kconfig GPU fragments are sourced from debian-bootc by
  hash (committed fragments live in debian-bootc `kernel/kconfig-shared/gpu/`,
  fetched at build with sha256 verification — path renamed from
  `kernel-pve/kconfig/gpu/` at `7733e6f`, pin bumped to `830f1ce`);
- the free graphics user-space is Mesa compiled in CI, once per profile
 (`gaming`, `ia`) and per CPU level (`gpu-userspace-<profile>-<level>`
 debs, class `gpu-userspace` of `packages.yml`); both profiles are installed
 side by side under `/usr/lib/dc-gpu/<profile>` and every Mesa driver (all
 vendors) is built into each of them. ROCm OpenCL, Level Zero, Intel media
 and the NVIDIA user-space + CUDA (amd64) stay Debian packages. All of it is
 installed in the one image, before the kernel layer;
- the NVIDIA OPEN kernel modules ride INSIDE the fused `gpu-<set>-<flav>`
 deb (owner order 05/11/2026 19:2x: one modules-gpu deb per usage profile,
 every brand the arch can run; the separate `linux-modules-nvidia` pair is
 absorbed/dead). NVIDIA userspace is NEVER one of our debs: it comes from
 NVIDIA's own signed repository at the derive step; there is NO ARM NVIDIA
 at all (amd64 only, owner 19:3x(b));
- the profile (`gaming` | `ia` | `auto`) only decides what is activated;
 `ia` is compute, it is NOT tied to NVIDIA (ROCm and oneAPI belong to it).

## The NVIDIA module inside the fused set deb (deps/waves, not DKMS)

The amd64 `gpu-<set>-<flav>` variants of the fused `linux-modules-gpu`
entry (packages.yml) build the NVIDIA open modules from the SAME prepared
kernel tree: the release is the ROLLING resolution of the engine
(`nvidia_driver_detect`, DaemonCores-CI scripts/deb_helpers.sh — NVIDIA's
own Packages index, newest-first, the first release whose
open-gpu-kernel-modules tag exists; NO fixed pin anywhere — owner order
05/11 19:5x), the p2p-core and the other module-tree patches are applied
to the release resolved at build (fuzz-0 all-or-nothing, K-PORT when a
patch fails the resolved release). The set deb version embeds the release
as `7.2.15-1+r1nv<release>` shaped `+r1nv<nvidia>`
suffix, and the derived-image lane reads the release back out of the
sibling set version to pin the userspace from NVIDIA's repo (same-release
gate unchanged). Not DKMS: nothing compiles on the target.

## Install-time EULA flow (bootc-installer)

The NVIDIA EULA is satisfied by distribution-with-OS as long as the user
accepts it AT INSTALL (the NVIDIA driver EULA's redistribution clause) —
and the EULA only covers the user-space: the kernel modules are the MIT
open source, rebuilt in CI.

1. The installer detects the GPUs at run time (`lspci`).
2. Choosing `ia` while an NVIDIA GPU is present requires the full EULA text
 (below) and NOTHING proceeds without the explicit acceptance flag; every
 other profile and every other vendor is public (no consent).
3. The chosen profile is recorded (`nvidia-eula-stage usage`) and copied to
 `/etc/dc-gpu/` by the installer step; the acceptance becomes
 `/etc/dc-gpu/nvidia-consent`, without which the NVIDIA user-space stays
 inactive.
4. After install `dc-gpu set gaming|ia|auto` changes the profile (applied at
 the next boot); `dc-gpu status` shows profile, active user-space build,
 detected vendors and consent.

Implemented in the debian-bootc lane (unit-tested; the GUI wizard page and the
first real ISO run remain PENDING):

- `gen-recipe.py` emits one entry per Containerfile and arch, no GPU entries;
- `nvidia-eula-stage` (`/usr/libexec/debian-bootc/`): `probe`, `text`/
 `consent` (the shipped EULA, `/usr/share/debian-bootc/nvidia-eula.txt`,
 verbatim-pinned by a unit test against this page; only the exact word
 `ACCEPT` records the flag), `usage <gaming|ia|auto>` (records the profile,
 refuses `ia` with an NVIDIA GPU and no acceptance);
- `dc-gpu` (`/usr/sbin/dc-gpu`): `set`, `status`, `apply`, vendors read from
 sysfs, modules-load fragment per profile, no global blacklist (each device
 keeps its own driver). Activating a profile writes
 `/etc/ld.so.conf.d/dc-gpu.conf`, runs `ldconfig` and writes
 `/etc/environment.d/50-dc-gpu.conf` (Vulkan/EGL/VA-API/OpenCL search paths
 that list the profile build first and the host entries after it, so the
 NVIDIA ICDs stay visible). `auto` resolves to `gaming` when a display is
 connected, else `ia`. If a profile's build is not installed the system
 libraries stay active and `dc-gpu` says so;
- `dc-gpu-apply.service` (sysinit, before module loading) runs `dc-gpu apply`
 at every boot, so the stored profile (or `auto`) follows the hardware;
- CPU levels: the `x64v2`/`x64v3` debs ship only the libraries, placed in the
 `glibc-hwcaps/x86-64-v2|v3` subdirectories of the profile prefix; `ld.so`
 picks the best one the CPU supports. There is no level switch in `dc-gpu`
 and nothing is chosen at boot;
- the live polkit rule lets the `live` user run the helper through pkexec,
 and the ISO carries `pciutils` so `lspci` exists in the live session.

## Vendor × level matrix

| Vendor | Kernel (the images' `=m` config) | User-space (in the one image) | EULA | Arches |
|---|---|---|---|---|
| AMD | amdgpu + DC, in-tree | Mesa (CI build, `gpu-userspace`), graphics firmware, ROCm OpenCL (Debian) | none | amd64 + arm64 |
| Intel | i915/xe, in-tree | Mesa (CI build, `gpu-userspace`), media driver and Level Zero (Debian) | none | amd64 + arm64 |
| NVIDIA | open modules fused INSIDE the amd64 `gpu-<set>-<flav>` deb; nouveau =m | NVIDIA driver + CUDA (NVIDIA's own repo, never our debs) | accepted at install (`nvidia-eula-stage`) | amd64 only |

The Mesa build is UNVERIFIED until the first CI run; image size cost is
UNMEASURED. NVIDIA proprietary user-space cannot be recompiled (binary
only), so it keeps the Debian packages and its own ICDs.

Kernel symbols that a series drops are harmless: the merge pattern is append
+ olddefconfig, unknown lines resolve to their packaging default.

## The NVIDIA user-space artefact and the EULA

The chosen distribution path (lead, ADOPTED): the EULA permits shipping
the driver WITH the OS when the user accepts at install — hence the driver
in the image, not a private fetch. The consent text the installer displays is
stored HERE so the installer and the wiki never diverge:

> **NVIDIA driver acceptance (NVIDIA Software License Agreement, driver and
> CUDA user-space).** By enabling the NVIDIA components at installation you
> accept the NVIDIA Software License Agreement for the NVIDIA driver
> user-space libraries and CUDA components shipped in this image. The kernel modules themselves are
> the MIT-licensed open-gpu-kernel-modules, built in CI as a plan deb
> against the project kernel — nothing compiles on this machine.
> Redistributing the image without the acceptance step at installation is
> not permitted. The complete agreement is reproduced at first install and
> by `nvidia-smi --license` on the installed host; the authoritative text:
> <https://www.nvidia.com/en-us/drivers/nvidia-license/>. The full verbatim
> agreement is pinned here before the first public build that activates them — PENDING,
> installer lane.

Until that verbatim pin, the NVIDIA activation stays gated by the consent.

## LXC glue: `dc-gpu-lxc`

Shipped in the image via the `custom` class (`dc-gpu-lxc` deb), installed in
the Containerfile list. Probes the actual host — no vendor table is
hardcoded:

 dc-gpu-lxc <vmid> <amd|intel|nvidia> # print the lxc.conf lines
 dc-gpu-lxc --apply <vmid> <nvidia> # idempotent append, root

- amd/intel: `lxc.cgroup2.devices.allow` per /dev/dri node major (read from
 the real nodes), a bind mount per node, video/render group hints.
- nvidia: every /dev/nvidia* node + its major, the driver user-space
 libraries (libcuda, libnvidia-ml, the container-runtime lib dir) so the
 guest matches the host driver version, video/render/compute hints.
- Same pattern as the existing portail-runner-gpu mp-mount side
 (`mp0..mp4`, `lxc.mount.entry` device binds verified live on 122).

## GPU FINAL (2026-11-03) — the four module sets, chosen at install

The owners' GPU FINAL decision (03/11): the GPU drivers are back to
`=m` in the shared base config (the `# amd64 built-in` fold is undone,
`CONFIG_DRM_AMD_DC` left the base — the display-core build is a PROFILE
choice now), and the kernel module story splits into four sets, each a
deb, each with its own loader policy:

- `gpu-ia` — compute: amdgpu WITHOUT Display Core, HSA/KFD/SVM on for the
  ROCm paths, fb minimal;
- `gpu-gaming` — display: AMD DC with its HDCP/DSC/FP dependencies, fbcon;
- `gpu-ia` / `gpu-gaming` (arm64 also, 7 flavours) — the FUSED set debs:
  amdgpu per the DC pin + i915/xe on amd64 (+ the open NVIDIA modules on
  amd64), one deb per profile per flavour; the old "four sets one base"
  split is retired;
- `gpu-ia-nvidia` / `gpu-gaming-nvidia` — loader-policy debs only (amd64):
  everything pins through the sibling fused set (the open NVIDIA modules
  ride inside it).

Mechanics: the in-tree sets follow the `linux-modules-arm-device` pattern
(`kernel_prepare` + the per-set overlay `kernel/modules/gpu/<set>` +
modules-only make), ship only the vendor subtree and pin the kernel deb
through `Replaces: daemoncores-kernel-<kver> (= <ver>)` — the kernel deb
still carries the =m base build (live installer session, consumers that
merge no fragment); the two in-tree sets conflict each other so exactly
ONE profile build is installed. No separate NVIDIA image exists: the image
ships NO set, the bootc-installer GPU step (the P-513a install-time
variable, extended with the nvidia toggle; `auto` resolves to gaming
before the set choice) records the choice through
`gpu-set-stage`, which delivers the set to the deployed target — always
the loader policy conf (`/etc/modprobe.d/dc-gpu-<set>.conf`), and the set
deb pulled from the APT repo pinned to the deployed kernel version when
reachable; fisherman writes `/etc/dc-gpu/set` as the record of record.

## The NVIDIA user-space at install — apt2ostree rejected; derived-image lane

The 03/11 owner decision adds a NEW requirement the old resolution never
covered: the NVIDIA user-space must be added AT INSTALL on the deployed
bootc image (no pre-baked user-space, no separate -nvidia image). That is
exactly the "apt install onto an established deployment" role the
`apt2ostree` decision had assigned it, so the arbitration was re-probed
against the CURRENT upstream source (stb-tester/apt2ostree, master
`d5c3108`, cloned and grepped — not the October README reading):

- the tool is a Python LIBRARY that writes ninja build files; the only
  image stage is `image_from_lockfile()` (apt2ostree/apt.py:560) — its
  input is the aptly lockfile, never a base tree [src: file:
  apt2ostree/apt.py:560; src: file: apt2ostree/apt.py:424];
- the build starts from an EMPTY ostree repo the user inits themselves
  ("mkdir -p _build/ostree; ostree init --mode=bare-user") [src: file:
  README.md:114-116];
- no parameter, function or code path accepts an existing ostree
  stateroot/deployment/commit as input: `ostree.py` only carries the
  OstreeRef named tuple (ref name inside the build repo) [src: file:
  apt2ostree/ostree.py:6]; greps for merge/base_commit/parent/checkout of
  an external repo return nothing; the README keeps the
  debootstrap/multistrap positioning [src: file: Containerfile:20].

Verdict (owner 03/11, 16:2x): apt2ostree is REJECTED — the repository is
dormant (~2018-2019: Python 2&3 README, a patched aptly fork required,
a self-described naive stage 2, never officially supported) AND its input
is a from-scratch package list: it cannot add packages onto an
established deployment. The apt2ostree arbitration CLOSES BY REJECT (the
rows P-84c/P-89/P-90a/P-745 close with this proof — NOT adopted). The
install-time NVIDIA user-space thus flows through the DERIVED-IMAGE lane
below.

## The derived-image lane (owner, 03/11): bootc-image-builder at install

After the NVIDIA EULA gate, the installer runs a LOCAL bootc-image-builder
compose on the target machine — the machinery proven in P-757
(`/tmp/bib-proof/`, rootful podman run of the bib image with shared
container storage — and it already runs at install in the ISO flow). The
compose input is the package list of the derived image: the base payload,
the SIGNED NVIDIA repository (developer.download.nvidia — the proprietary
binaries are pulled from NVIDIA's repo at build time, never hosted by us)
and the gpu-*-nvidia module debs from the DaemonCores APT repo. The
installer then deploys the derived image instead of the base payload. The
proprietary user-space therefore never ships inside a DaemonCores image
and no separate -nvidia image exists in the catalog: the image exists only
at install time on the machine that accepted the license.

## PENDING (lead, GO-gated)

1. Host driver install (the NVIDIA path on the PVE host): the image rebuild +
 host reboot — separate window.
2. bootc-installer: the GUI wizard page for the ia variants (the consent
 screen in the GTK flow) and the first real ISO run — the headless flow is
 IMPLEMENTED (`nvidia-eula-stage` with the `usage` profile gate,
 `dc-gpu`, unit-tested 2026-10-31).
3. Pin the verbatim NVIDIA EULA text in this page before the first public
 build that activates the NVIDIA components.
4. First FUSED-set build (amd64 + arm64): confirm the nvidia-open
 Makefile interface (`SYSSRC`/`SYSOUT`) against the prepared set tree and
 the `+r1nv<nvidia>` version shape; 
5. ROCm (AMD) and oneAPI (Intel) compute user-space entries: neither is
 Debian packageable — they ride the `when.gpu-driver` opt-in deb lane as
 additional ia packages when decided (manifest-expand `GPU_DRIVER=no`
 keeps them out of public plans).
6. ~~RAM idle gate~~ DELIVERED 30/10: image-test boots the image under QEMU
 and fails when the boot-fresh idle footprint exceeds `RAM_IDLE_MAX_MB`
 (default 15 MiB, `0` disables; measured right after `wait_boot`, before
 any test runs) — wired in DaemonCores-CI image-test.

See [Handoff-Changes](Handoff-Changes) for this wave, and
[kernel-nvidia-pve-host-plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan) for the host lane.