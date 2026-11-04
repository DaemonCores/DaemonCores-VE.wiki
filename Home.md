# DaemonCores-VE

DaemonCores-VE is the **DaemonCores fork of Proxmox VE**: it builds FROM the vanilla [`proxmox-ve-bootc`](https://github.com/DaemonCores/proxmox-ve-bootc) image (ghcr.io/daemoncores/proxmox-ve-bootc) and adds only the fork layer — the ddns bridge layout, the first-boot network autoconf (ifupdown2-autoconf + domain-set), the host tooling `fanctl`/`powerctl`/`compose2bootc`/`pvect-ostree`, the `dc-*` package set and the THP `-thpalways` thin images (ruling R-804: the vanilla images boot never, the fork proposes both). The generic PVE pages now live in the vanilla wiki ([Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture), [Handoff-Decisions](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Decisions)); the fork pages stay here.

## Handoff (fork layer)
* [Handoff-Current-State](Handoff-Current-State)
* [Handoff-Changes](Handoff-Changes)
* [Handoff-Dev-Flow](Handoff-Dev-Flow)
* [Handoff-Features](Handoff-Features)
* [Handoff-File-Map](Handoff-File-Map)
* [Handoff-Known-Issues](Handoff-Known-Issues)
* [Handoff-Configuration](Handoff-Configuration)

## Vanilla (cross-links, no copies)
* [proxmox-ve-bootc wiki](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Home)
* [Handoff-Architecture](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Architecture)
* [Handoff-Decisions](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/Handoff-Decisions)
* [Kernel nvidia PVE host plan](https://github.com/DaemonCores/proxmox-ve-bootc/wiki/kernel-nvidia-pve-host-plan)

## Plans (fork)
* [Ci catch-up plan](ci-catchup-plan)
* [Compose LXC proposal](compose-lxc-proposal)
* [Variant A plan](compose-variant-a-plan)

## Design
* [Design](Design)
* [Infra auto-deploy](infra-auto-deploy)
* [qcowbind design](qcowbind-design)
* [GPU support](GPU-Support)
