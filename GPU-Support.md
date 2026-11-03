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
- the NVIDIA open modules are the plan deb `linux-modules-nvidia`, built in
 CI against the kernel of the SAME build (not DKMS: nothing compiles on the
 target);
- the profile (`gaming` | `ia` | `auto`) only decides what is activated;
 `ia` is compute, it is NOT tied to NVIDIA (ROCm and oneAPI belong to it).

## The NVIDIA module as a plan deb (deps/waves, not DKMS)

`linux-modules-nvidia` (packages.yml, amd64)
follows the `linux-modules-<device>` pattern exactly: `deps: [linux-image]`,
`kernel_prepare` seeds `.config` and the kernel source, the vmlinux-only
`Module.symvers` comes from `/usr/lib/linux-kernel-build/` in the same
kernel deb, the modules are `modules_install`-ed into the packaging tree
under the SAME `/lib/modules/<KVER>` and shipped as
`linux-modules-nvidia_<kver>+r1_amd64.deb` with
`Depends: daemoncores-kernel-<kver> (= <ver>)`. Upstream source:
NVIDIA/open-gpu-kernel-modules (MIT, rolling via `track:` on the GitHub
releases). The image installs it in the layer right after the kernel (apt from the
plan repo), with a version check against the user-space `libcuda1`. PENDING (first real build): the `SYSSRC`/`SYSOUT` interface and
the tag shape of the upstream releases.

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
| NVIDIA | nouveau in-tree; `linux-modules-nvidia` plan deb (open modules) | NVIDIA driver + CUDA | accepted at install (`nvidia-eula-stage`) | amd64 only |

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

## PENDING (lead, GO-gated)

1. Host driver install (the NVIDIA path on the PVE host): the image rebuild +
 host reboot — separate window.
2. bootc-installer: the GUI wizard page for the ia variants (the consent
 screen in the GTK flow) and the first real ISO run — the headless flow is
 IMPLEMENTED (`nvidia-eula-stage` with the `usage` profile gate,
 `dc-gpu`, unit-tested 2026-10-31).
3. Pin the verbatim NVIDIA EULA text in this page before the first public
 build that activates the NVIDIA components.
4. First `linux-modules-nvidia` build: confirm the nvidia-open Makefile
 interface (`SYSSRC`/`SYSOUT`) and the upstream tag shape; 
5. ROCm (AMD) and oneAPI (Intel) compute user-space entries: neither is
 Debian packageable — they ride the `when.gpu-driver` opt-in deb lane as
 additional ia packages when decided (manifest-expand `GPU_DRIVER=no`
 keeps them out of public plans).
6. ~~RAM idle gate~~ DELIVERED 30/10: image-test boots the image under QEMU
 and fails when the boot-fresh idle footprint exceeds `RAM_IDLE_MAX_MB`
 (default 15 MiB, `0` disables; measured right after `wait_boot`, before
 any test runs) — wired in DaemonCores-CI image-test.

See [Handoff-Changes](Handoff-Changes) for this wave, and
[kernel-nvidia-pve-host-plan](kernel-nvidia-pve-host-plan) for the host lane.