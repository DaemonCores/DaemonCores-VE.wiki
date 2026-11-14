# Handoff — known issues

- **pmxcfs never registers a `bootc` guest directory** — its vmlist scanner
 only walks `nodes/<node>/lxc` and `nodes/<node>/qemu-server` (`strings pmxcfs`
 shows both, and no `bootc`). A bootc conf therefore never reaches
 `/etc/pve/.vmlist`: `/cluster/resources` and the resource tree cannot show
 bootc guests until pve-cluster is patched and rebuilt. `PVE::Bootc::guests_list`
 reads the `bootc` directories itself, so `/nodes/<node>/bootc` (the bootc panel
 and its Start/Stop/Shutdown/Destroy actions) is complete; the tree entry is the
 remaining gap.
- **`ip=dhcp` in a bootc guest conf is passive** — LXC leaves the interface up
 and nothing inside the image runs a DHCP client by default (systemd-networkd is
 masked in the seeded `/etc`). Use `ip=CIDR,gw=` for a guest that must be
 reachable, or ship the client in the image.
- **A bootc guest's stack cannot pull its images yet** - two gaps found on the
 device: (1) the generated image ships `/usr/share/containers/registries.conf`
 but podman in the guest only resolves short names through
 `/etc/containers/registries.conf`, so `traefik:v3.7.18` fails with "did not
 resolve to an alias and no unqualified-search registries are defined"; copying
 the file into the seeded `/etc` layer fixes the lookup. (2) the guest's egress
 follows its `net0` gateway: a guest on `vmbr0` with `gw=10.10.10.1` reaches the
 LAN only (`dial tcp ... connect: no route to host` on ghcr.io), so pulls need a
 network whose gateway routes out. Until both are settled the quadlet units are
 generated and executed by systemd but stop on the pull.
- **Guest `/etc/resolv.conf` seeding copies the host file** - on this host that
 file points at the loopback dnsmasq (`nameserver 127.0.0.1`), which is useless
 inside a guest. No resolver may be written by the tooling (DNS comes from DHCP):
 the seed must learn the DHCP-provided resolver from the bridge instead, and the
 guest's own DHCP client is the cleaner answer once `ip=dhcp` is supported.
- **Quadlet services need their images in the nested store** — a bootc guest's
 podman reads `/usr/lib/bootc/storage` as an additional image store; service
 images are loaded there one at a time. Until then `systemctl status <svc>`
 reports "image not known", not a unit failure.
- **systemd-networkd masked in the seed image** → eth0 down at boot of CTs
 created from the seed. Repair inside the guest: `systemctl unmask` +
 start networkd (the seeded `10-eth0.network` is correct). To be fixed in
 the image, not per guest.
- **pvect-ostree destroy does not clean the stateroot** (`sysroot/ostree`
 refs + deploy + volumes + `cts/<vmid>.env` are left behind; cleaned by
 hand so far) — to be taken into `cmd_destroy`.
- **`PublishPort=${VAR:?...}` is not expanded by the compose2bootc
 generator** (no interpolation from EnvironmentFile) — a systemd drop-in
 app.service.d rewriting ExecStart works around it.
- **`manifest-expand` does not substitute `{variant}` inside the
 `deb-glob` template** — same fix owed on the DaemonCores-CI side when
 DEB_GLOB drives artefact listing/waiting.
- **Podman storage inside a CT can corrupt on remount while the CT comes
 up** — symptom "readlink overlay/l/PDX3...: no such file", podman name
 resolution then becomes unreliable; wipe `/var/lib/containers` and
 recreate.
- **Nested podman additionalimagestore** must receive the images loaded
 one image per command (`podman save` → `podman --root store load`); a
 combined load overwrote an image id and corrupted the store once.
- **pct exec transient failure** (~2 min "cgroup_attach_move_into_leaf:
 Device or resource busy") after a reboot or podman restart on 121/122;
 a CT reboot repairs immediately. Runners stay healthy during the
 episode (DB heartbeat is the proof) — informational.
- **Host anomalies recorded 2026-10-30** on the PVE host: pveproxy and
 pve-cluster inactive, `/etc/pve` absent, running kernel Debian 6.12
 instead of the installed pve-kernel — the host may be mid bootc rewrap;
 to settle during the K-04+ lane.
- **composefs read failure on deployments dated before the digest-store
 patch**: `ls` works, `open` returns ENOENT (object-name mismatch with
 the repo layout). Re-deploy the stack; the current code is correct.
- **`find / -xdev` skips ZFS mounts** — iterate mountpoints explicitly for
 any disk sweep.