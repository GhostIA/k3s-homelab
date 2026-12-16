# CLAUDE.md: k3s-homelab

Homelab k3s cluster replacing Docker Swarm. Ansible builds the nodes; helmfile deploys the apps.
Current state and open items: **read `HANDOFF.md` first.** Full runbook: `README.md`.

## Layout
- `ansible/`: control-node project (uv). Installs k3s via the official **k3s-io/k3s-ansible** collection (`k3s.orchestration`).
  - `inventory.yml`: groups `server` / `agent` (names required by the collection). Server count must be odd.
  - `group_vars/k3s_cluster/vars.yml` + `host_vars/<host>/vars.yml` (per-host `ansible_become_password`). Secrets are `op://` references read with `community.general.onepassword`, never values.
  - `playbooks/wipe.yml` (destructive), `prep.yml`, `cluster.yml` (prep + `k3s.orchestration.site`), `deploy.yml` (localhost: k8s objects + helmfile).
- `helmfile.yaml.gotmpl` + `env.yaml` (site values) + `values/*.yaml.gotmpl` + `charts/cluster-config/` (MetalLB CRs, vault-vip Service, Tailscale Connector + ProxyClass).

## Commands (run from `ansible/` unless noted)
```sh
uv sync                                                               # toolchain (pinned in uv.lock)
uv run ansible-galaxy collection install -r requirements.yml -p ./collections
uv run ansible k3s_cluster -m ansible.builtin.command -a whoami --become   # connectivity + sudo check
uv run ansible-playbook playbooks/<name>.yml --syntax-check
uvx ansible-lint playbooks/*.yml                                      # should pass the 'production' profile
uv run ansible-playbook playbooks/cluster.yml
uv run ansible-playbook playbooks/deploy.yml [-e apply_helmfile=true]
# repo root:
helmfile template --skip-deps        # render check (needs TS_OAUTH_CLIENT_ID/SECRET set to anything)
kubectl --context k3s-homelab get nodes -o wide
```
Ansible reads secrets from 1Password at run time, so `op` must be signed in on the control machine. There is no ansible-vault in this repo. Don't add `--ask-vault-pass`.

## Hard rules
- **Ask before anything destructive or disruptive:** `wipe.yml`, uninstalling k3s, reboots, deleting PVCs/namespaces, scaling down Swarm services, `stop_docker`, and firewall changes on a remote host. State what will happen and on which hosts, then wait.
- **Never print, echo, log or commit secrets**: vault contents, tokens, sudo passwords, `~/.vault-pki/*.key`, kubeconfigs, Vault unseal keys/root token. Keep `no_log: true` on secret-handling tasks. Vault init/unseal stays manual. Don't automate it.
- **Use premade collections/charts/modules over hand-written code.** Upstream chart if one exists, else `bjw-s/app-template`. Ansible: `ansible.posix`, `community.general`, `community.crypto`, `kubernetes.core`. Don't fork or reimplement `k3s.orchestration`. Configure it through its vars.
- **Routing is BGP only. Never suggest or configure OSPF** anywhere (FreeBSD igc multicast breaks it). RouterOS is 7.20+: BGP needs `/routing bgp instance` and `instance=default` on connections (the instance on this hEX S is named `default`).
- **firewalld over SSH:** never bind a whole subnet as a zone `source` (that locked SSH out once). Prefer rich rules in the existing zone. Test runtime-only first, or set a rollback timer, and confirm SSH from a second session before making it permanent.
- Don't use Bitnami charts/images (moved to unmaintained `bitnamilegacy`, Aug 2025).
- Flag mistakes and corrections immediately and plainly. Don't silently work around them.

## Network
### Topology (edge → in)
- **WAN:** fiber (DHCP) + coax (RCN/Astound) → MikroTik **CRS310** WAN switch (one VLAN per ISP) → **OPNsense** on a Protectli VP2440. A second OPNsense node for HA (AMD R2544 mini PC) is in progress. Peplink BR1 Mini is the cellular-only backup.
- **Core:** MikroTik **hEX S** does all VLANs, DHCP and inter-VLAN routing, and runs BGP (AS 65000) toward OPNsense. VP2440 SFP+ → hEX S `sfp1`. hEX S `ether3` → TP-Link Omada switch, `ether4` → OOB, `ether5` → RB260GS. Router-to-router transit links are /30s in `192.168.255.0/24` (OPNsense ↔ Sodola 10G is `192.168.255.8/30`). **Never cable hEX S ↔ Sodola directly**: it breaks DHCP.
- **Remote access:** OPNsense no longer runs a Tailscale subnet router. A Tailscale Connector in k3s, pinned to tachyon by a ProxyClass, provides the subnet routes (`tailscale.connector.routes` in `env.yaml`) and an exit node. The in-cluster Tailscale operator also does kubectl proxy and UI exposure.
- **Routing protocol: BGP or static only. OSPF is banned everywhere.**

### Address plan
| Range | What | How it exists |
|---|---|---|
| `192.168.30.0/24` | k3s **node VLAN** | real L2 VLAN on the hEX S. mu-docker `.15`, radxa-qcom `.26`, tachyon `.29`, rubik-pi `.30` |
| `192.168.31.0/27` | **MetalLB service VIPs** (Omada `.10`, UniFi `.11`, Vault `.12`, UniFi OS `.13`) | **not a VLAN**: no interface, no L2, no DHCP. Exists only as BGP `/32` routes from MetalLB speakers (AS 65010, eBGP) to the hEX S |
| `192.168.71.0/29` | **MetalLB DNS VIPs** (Pi-hole `.1` for VLAN 70) | same as `.31`: routed-only BGP `/32`s, MetalLB pool `dns`, accepted by the hEX S `k3s-in` filter |
| `10.42.0.0/16` | pod CIDR (k3s default) | flannel VXLAN overlay, never advertised to the LAN; pods egress via SNAT on their node |
| `10.43.0.0/16` | Service ClusterIPs | kube-proxy, in-cluster only |

### Why VIPs live in .31, not .30
MetalLB in BGP mode **does not answer ARP**. If a VIP sat inside `192.168.30.0/24`, every host on that VLAN would treat it as on-link and ARP for it directly instead of going through the hEX S. Nothing would answer, so the VIP would be unreachable from its own VLAN, even though routed clients (whose traffic follows the `/32`) would work. Keeping VIPs in a separate, routed-only range also:
- avoids collisions with DHCP/static addresses on the node VLAN
- gives a hard BGP filter boundary: the hEX S `k3s-in` filter accepts only `/32`s inside `192.168.31.0/27` and `192.168.71.0/29`, so a misconfigured speaker can't inject anything else
- makes VIP traffic distinguishable from node traffic in firewall rules and logs

**Constraints:** nothing on the hEX S may have an address in `192.168.31.0/24` (check with `/ip address print where address~"192.168.31."`), and the node VLAN must stay a `/24`. A `/23` would swallow `.31`.

### VXLANs: two different ones, don't confuse them
1. **flannel (k3s CNI, current):** UDP **8472**, interface `flannel.1`, bridge `cni0`. Encapsulates pod-to-pod traffic between nodes across `192.168.30.0/24`.
   - Needs the `vxlan` kernel module. `prep.yml` persists it, which matters on the radxa-qcom vendor kernel.
   - Firewall: on firewalld hosts, 8472/udp is allowed between node IPs (k3s.orchestration, zone `internal`), and `cni0`/`flannel.1` are in zone `trusted`. On tachyon, `prep.yml` allows it through ufw from node IPs on its Ethernet interface only.
   - VXLAN adds 50 bytes of overhead, so pod MTU is 1450 on 1500-byte links. Suspect MTU first if large transfers stall cross-node.
2. **Docker Swarm overlay (legacy):** UDP **4789**, ingress routing mesh. It was the source of the past NFS and host-networking breakage. Docker is already stopped and disabled on mu-docker, radxa-qcom and tachyon, so the overlay is gone and the Swarm services are down. If Docker ever runs on a k3s node again, its iptables (`FORWARD` policy `DROP`) can break flannel. `stop_docker` exists for that case and isn't needed on the current nodes.

MetalLB itself uses no VXLAN. Speakers use memberlist on **7946/tcp+udp** for liveness, and BGP (179/tcp) outbound to the hEX S.

### VIP traffic path
client → hEX S → BGP `/32` (next-hop = a node's `.30` address) → kube-proxy DNAT on that node → pod.
- With `externalTrafficPolicy: Local` (UniFi, Vault, Omada), only nodes running a ready pod advertise the `/32`. There's no extra hop and the client source IP is preserved. Omada's chart has no value for this, so `deploy.yml` patches the Service after the helmfile apply.
- With `Cluster` (UniFi OS), any node can advertise and may forward over flannel to another node, SNATing the client IP.
- On firewalld nodes, the forwarded traffic must pass policy `k3s-to-pods` (ingress `ANY` → egress `trusted`).

## Environment facts
### Nodes
`ansible_user: ghosty` except tachyon. Sudo passwords differ per host and come from 1Password. Check `k3s check-config` on new ARM boards.

| Node | Role | Hardware / OS | Storage | Firewall and network |
|---|---|---|---|---|
| mu-docker `.15` | k3s server | x86_64, 4 cores, 7 GB, Fedora 45 (reinstalled 2026-12-16), SELinux enforcing | Root is a 15 GB XFS LV on eMMC. The NVMe (btrfs) is mounted whole at `/mnt`, and its `k3s` subvolume at `/srv/k3s` through `k3s_data_btrfs_uuid`. `/mnt/data` is the pre-reinstall `/var` | firewalld. Security updates run daily around 06:00-07:00 and reboot when needed (`auto_security_updates`) |
| radxa-qcom `.26` | agent | arm64, Fedora 42, SELinux disabled, vendor kernel with only the nft path | Root is a 15 GB eMMC partition with little free. NVMe btrfs at `/mnt/data`. `/srv/k3s` becomes a btrfs subvolume through `k3s_data_btrfs_uuid`. About 41 GB of eMMC looks unallocated | firewalld |
| rubik-pi `.30` | agent (node name `rubikpi`) | arm64, 8 cores, 7 GB, Debian 13. Unreliable hardware clock: NTP plus a `k3s-agent` wait-for-time-sync drop-in, set on the host only and not in the repo | ext4 root, 101 GB free | no firewall. On DHCP with a reservation on the hEX S |
| tachyon `.29` | agent, runs the Tailscale Connector | arm64, 8 cores, 7 GB, Ubuntu 24.04, `ansible_user: particle` | ext4 root, 84 GB free | LAN is USB Ethernet (`enx9c69d36829ae`, `.29` by DHCP reservation). Default route order: Ethernet, cellular, then Wi-Fi (`wlp1s0`, DHCP `.14`). k3s is pinned to Ethernet with `extra_agent_args`, so losing Ethernet makes the node NotReady even though host internet falls back to cellular. `manage_firewall: false`; `prep.yml` scopes ufw to Ethernet (12 old `wlp1s0` rules remain, harmless). A short Ethernet drop can leave MetalLB's FRR stuck with no route to the hEX S, so `prep.yml` (tag `bgp_watchdog`) installs a systemd timer that restarts the speaker after 3 minutes of BGP down with the link up. Node hostname is `tachyon-834c2db3` |

### Cluster
- k3s data in **/srv/k3s** (`k3s_server_location`; the collection symlinks /var/lib/rancher/k3s). servicelb + traefik disabled, embedded etcd (`--cluster-init` on mu-docker), secrets-encryption on.
- `admin_cidrs` is `192.168.30.0/24`, `192.168.255.0/29` and `192.168.70.38/32` (the Mac), applied as 6443 rich rules in the default zone on servers.
- Control machine: macOS (Apple Silicon), used only to run Ansible and helmfile. It's never a node. `shred` doesn't exist there and `rm -P` has no effect (per its man page), so don't write secrets to disk expecting to erase them. BSD `sed` needs `sed -i ''`.
- Single-writer apps (Omada, UniFi, their Mongos): 1 replica, failover via Longhorn. Placement is by label only, with no taint: `netctl_apps` in the inventory becomes `netctl-<app>=true`. Omada: radxa-qcom, rubik-pi. UniFi app: mu-docker, tachyon. UniFi Mongo: mu-docker only, until another x86 node joins. Self-replicating apps (Vault Raft): local-path, one pod per node.
- Longhorn supports only ext4 and XFS, so it can't use the btrfs NVMe paths on mu-docker. Its disks are on rubik-pi and tachyon only (`longhorn_disk: true` in the inventory, 2 replicas). Other nodes reach volumes over the network.

### Existing data (preserve all of it)
- **Omada:** built-in Mongo, not external. The source data is **`/mnt/data/docker/omada6`** on radxa-qcom only. Don't use `/mnt/data/docker/omada` or `omada-backup`. Must never run alongside another Omada using the same data.
- **UniFi (old Swarm config, formerly `/opt/unifi`, now `/mnt/Downloads/unifi` on mu-docker):** Mongo 7.0 at `/mnt/Downloads/unifi/db_data`, config on NFS at `/mnt/nfs/unifi`. The user believes `db_data` may be stale, but its newest file is from 2026-11-09, so check before relying on anything older. `db_data.old` is an older copy from 2026-09-22.
- **NFS:** radxa-qcom exports `/mnt/data/nfs` to `192.168.30.0/24`, and mu-docker mounts it at `/mnt/nfs` through `nfs_mount` in its `host_vars` (automount, tag `nfs`). Keep using it. `internal_zone_services` in `host_vars/radxa-qcom/vars.yml` keeps NFS open to other nodes, whose IPs land in firewalld zone `internal`.
- `wipe.yml` doesn't touch Docker data, `/mnt/data`, or `/opt`.

### Reinstalling a node
- **Server:** put the old k3s data back at `/srv/k3s` *before* running `cluster.yml`. On an empty data dir, k3s creates a new cluster with new CAs, even with the same token. Check that `server/db/etcd`, `server/tls` and `server/token` are there first.
- If `/etc/rancher/node/password` is lost, k3s logs `unable to verify password for node`. Delete only that node's `<node>.node-password.k3s` secret in `kube-system`, then restart k3s on it.
- `cluster.yml -l <host>` adds only that host's IP to firewalld zone `internal`, because the collection builds the list from gathered facts. On firewalld nodes the missing node IPs block flannel, so add them or run without `-l`.
- `/srv/k3s` is a `nofail` mount, so `prep.yml` (tag `k3s_mount`) adds a drop-in that stops k3s from starting without it.
- Unseal Vault afterwards.

## Open items (not applied yet)
- Keep `omada.enabled: true` in `env.yaml`. Setting it to false makes the next apply uninstall Omada. If a netctl taint is ever added back, MetalLB speakers need tolerations or `Local` VIPs on those nodes won't be advertised.
- Known issue: `wipe.yml` fails on a data dir that is a mount point (mu-docker, and radxa-qcom once its subvolume exists).
- Unverified: VIP access from clients on the node VLAN is asymmetric through the hEX S, so check whether its forward chain drops invalid connections.

## Verifying changes
- Ansible: `--syntax-check`, `ansible-lint`, and `--check --diff` against a single host (`-l <host>`) before a real run.
- Helm: `helmfile template` / `helmfile diff` before `apply`. Never `apply` without showing the diff first.
- After a cluster change: `kubectl get nodes,pods -A -o wide`, and on the hEX S `/routing bgp session print`, `/ip route print where bgp`.
