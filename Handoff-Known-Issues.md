# Handoff — known issues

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