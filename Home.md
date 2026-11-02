# DaemonCores-VE

DaemonCores-VE builds Proxmox VE as a transactional bootc/OSTree operating-system image on top of [debian-bootc](https://github.com/DaemonCores/debian-bootc): packages and host policy are assembled in CI, the image is installed and boot-tested under QEMU, successful images are published for atomic deployment and rollback.

## Handoff
* [Handoff-Current-State](Handoff-Current-State)
* [Handoff-Changes](Handoff-Changes)
* [Handoff-Dev-Flow](Handoff-Dev-Flow)
* [Handoff-Features](Handoff-Features)
* [Handoff-File-Map](Handoff-File-Map)
* [Handoff-Known-Issues](Handoff-Known-Issues)
* [Handoff-Configuration](Handoff-Configuration)
* [Handoff-Decisions](Handoff-Decisions)
* [Handoff-Architecture](Handoff-Architecture)

## Plans
* [Ci catch-up plan](ci-catchup-plan)
* [Compose LXC proposal](compose-lxc-proposal)
* [Variant A plan](compose-variant-a-plan)
* [Kernel nvidia PVE host plan](kernel-nvidia-pve-host-plan)

## Design
* [Design](Design)

This local wiki clones the compressed-llm handoff format. The repository exposes it as a direct `docs -> ../DaemonCores-VE.wiki` symlink, which replaces the former `docs/` directory entirely. When the GitHub wiki is enabled for this repository, set `origin` of `../DaemonCores-VE.wiki` to `git@github.com:DaemonCores/DaemonCores-VE.wiki.git` and push.