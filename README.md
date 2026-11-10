# Swarm → k3s

```
helmfile apply
 ├─ metallb            0.16.2   BGP to hEX S, one /32 per service
 ├─ tailscale-operator          kubectl over tailnet + tailnet exposure of UIs
 ├─ cluster-config     local    MetalLB pool/peer/adv, vault-vip Service, optional Connector
 ├─ longhorn           1.12.1   replicated block storage (StorageClass "longhorn", not default)
 ├─ vault              hashicorp/vault 0.34.1 → Vault 2.0.4, Raft HA, 1 pod/node, VIP follows leader
 ├─ omada              mbentley/omada-controller-helm 1.5.4 → 6.3.0.111, netctl nodes, Longhorn, Mongo on radxa
 ├─ unifi              bjw-s/app-template 4.6.2 → UNA 10.6.109 + mongo:8.0, netctl nodes, Longhorn   (unifi.enabled)
 └─ unifi-os           unifi-os/unifi-os-server 0.2.16 → UOS 5.1.42, privileged, netctl, Longhorn  (unifiOs.enabled, off by default)
```

Namespaces: `metallb-system`, `tailscale`, `longhorn-system`, `vault`, `omada`, `unifi`, `unifi-os`.

## How the "many nodes, one IP" model works here
| App | Replicas | Storage | One IP via |
|---|---|---|---|
| Vault | 3 (or 5), one per node | local-path. Raft replicates itself | `vault-vip` selects `vault-active=true`. MetalLB re-advertises from the new leader's node |
| Omada / UNA / UOS | 1 (single-writer apps) | Longhorn, 2 replicas | MetalLB VIP. On node loss the pod restarts on the other netctl node with its data already there |

A new app is a new `releases:` entry, using its upstream chart or `bjw-s/app-template`. Use `replicas: N` + Service for stateless apps, Longhorn for single-writer apps, and local-path for anything that replicates itself.

---

# Run order (Ansible)

Everything node-side is done by the official **k3s-io/k3s-ansible** collection (`k3s.orchestration`), plus `ansible.posix`, `community.general`, `community.crypto` and `kubernetes.core`. The repo's own playbooks only fill the gaps.

| Playbook | Runs on | Does |
|---|---|---|
| `wipe.yml` | nodes | uninstalls any k3s, deletes `/etc/rancher/k3s`, `/srv/k3s`, `/var/lib/rancher/k3s`, the hand-made `k3s` firewalld zone + policy. Needs `-e confirm_wipe=yes` |
| `cluster.yml` | nodes | `prep.yml` (Longhorn pkgs, nft modules, `/srv/k3s` + SELinux label or skip, Docker stop, firewalld SSH/Cockpit/7946/forward policy), then `k3s.orchestration.site` |
| `deploy.yml` | this machine | netctl label+taint, namespaces, Mongo secrets, Vault CA+cert (`~/.vault-pki`), `helmfile apply` (Omada held back by default) |

## 0. Control machine (your laptop, via uv)
```sh
# uv installs its own Python plus ansible-core, netaddr, kubernetes and cryptography (pinned in ansible/uv.lock)
cd ansible && uv sync
uv run ansible-galaxy collection install -r requirements.yml -p ./collections
# kubectl + helm + helmfile + jq: macOS `brew install kubectl helm helmfile jq`, Fedora `dnf install kubernetes-client helm jq`
helmfile init
ssh-copy-id ghosty@192.168.30.15; ssh-copy-id ghosty@192.168.30.26    # every node
```
Prefix every Ansible command with `uv run` (e.g. `uv run ansible-playbook ...`). Set `admin_cidrs` in `group_vars/k3s_cluster/vars.yml` to where the laptop's traffic comes from, so the servers let it reach 6443.

## 1. Fill in
- `ansible/inventory.yml`: hosts, which are servers vs agents, `netctl: true`, `stop_docker: true`. Keep the server count odd.
- `env.yaml`: `metallb.peerAddress`. Everything else is already set.
- Secrets:
  ```sh
  cd ansible/group_vars/k3s_cluster
  cp vault.yml.example vault.yml && $EDITOR vault.yml      # token: openssl rand -hex 32; ansible_become_password = your sudo password
  ansible-vault encrypt vault.yml
  ```
- Tailscale policy (tags + grant, below) and OAuth client.

## 2. Wipe the manual attempts, build the cluster
```sh
cd ansible
uv run ansible-playbook playbooks/wipe.yml    -e confirm_wipe=yes --ask-vault-pass
uv run ansible-playbook playbooks/cluster.yml --ask-vault-pass
kubectl --context k3s-homelab get nodes -o wide
```
The sudo password comes from `vault.yml`. Use `-K` instead if you'd rather type it. The kubeconfig is merged into `~/.kube/config` as context `k3s-homelab`. That needs kubectl installed on this machine.

## 3. hEX S BGP (RouterOS 7.20+, instance `default`). One connection per node
```routeros
/routing filter rule
add chain=k3s-in  rule="if (dst in 192.168.31.0/27 && dst-len == 32) { accept } else { reject }"
add chain=k3s-out rule="reject"
/routing bgp connection
add name=k3s-<node> instance=default remote.address=<NODE_IP> remote.as=65010 local.role=ebgp input.filter=k3s-in output.filter-chain=k3s-out
```

## 4. Deploy (everything except Omada)
```sh
uv run ansible-playbook playbooks/deploy.yml --ask-vault-pass
```
Check: `/routing bgp session print` and `/ip route print where bgp` on the hEX S should show the /32s.

Tailscale policy:
```json
"tagOwners": { "tag:k8s-operator": [], "tag:k8s": ["tag:k8s-operator"] },
"grants": [{
  "src": ["autogroup:admin"], "dst": ["tag:k8s-operator"],
  "app": { "tailscale.com/cap/kubernetes": [{ "impersonate": { "groups": ["system:masters"] } }] }
}]
```

## 5. Vault init + unseal (by hand: keys never go through Ansible)
```sh
kubectl --context k3s-homelab -n vault exec vault-0 -- vault operator init -key-shares=5 -key-threshold=3 -format=json > ~/vault-init.json
for i in 0 1 2; do for k in 0 1 2; do
  kubectl --context k3s-homelab -n vault exec vault-$i -- vault operator unseal "$(jq -r ".unseal_keys_b64[$k]" ~/vault-init.json)" >/dev/null
done; done
curl --cacert ~/.vault-pki/ca.crt https://192.168.31.12:8200/v1/sys/health
```
Move `~/vault-init.json` offline, then `shred -u` it. Every Vault pod restart needs another unseal.

## 6. Cutover
**Omada.** Migrate the devices from the old controller (or reuse its IP), then:
```sh
docker service scale <omada-svc>=0
uv run ansible-playbook playbooks/deploy.yml --ask-vault-pass -e deploy_omada=true
```
**UniFi.**
1. On the old controller, set Inform Host override to `192.168.31.11` and take a `.unf` backup.
2. Restore it at `https://192.168.31.11:8443`.
3. Scale the Swarm UniFi service to 0.

## 7. Failover test
```sh
kubectl --context k3s-homelab -n unifi get pods -o wide
kubectl --context k3s-homelab drain <that-node> --ignore-daemonsets --delete-emptydir-data
kubectl --context k3s-homelab -n unifi get pods -o wide -w
kubectl --context k3s-homelab uncordon <that-node>
```

## Adding a node later
Add it to `inventory.yml` and re-run `cluster.yml`. The collection skips nodes that are already up. Then add its BGP connection on the hEX S, and re-run `deploy.yml` if it's `netctl: true`.

## Gotchas
- UNA `MONGO_*` env is read **once**, then lives in `/config/data/system.properties`. If you change Mongo later, edit or delete that file.
- Changing a PVC's storage class means backup/restore. Settle Longhorn vs local-path before cutover.
- Don't put Vault Raft or Mongo on NFS. Don't put Raft on Longhorn either, since that's double replication.
- Bitnami's free images were moved to the unmaintained `bitnamilegacy` org (Aug 2025). Skip the Bitnami Mongo step in mbentley's k8s guide.
- Vault replicas use hard anti-affinity. If replicas > eligible nodes, the extras stay Pending, so keep the count odd and ≤ node count.

## UniFi OS Server (optional)
`unifiOs.enabled: true` + `metallb.ips.unifiOs` in `env.yaml`, then `helmfile apply -l name=unifi-os`. No secrets are needed because the databases are bundled.

**What you're accepting:**
- The pod runs `privileged: true` with `NET_ADMIN`/`NET_RAW` and a hostPath mount of `/sys/fs/cgroup`. That's effectively root on whichever netctl node it lands on, so keep it on those nodes only. The values file already does this.
- One container runs systemd plus Mongo, Postgres, RabbitMQ and the Network app. There's no external DB. Requests are 2Gi and limits 6Gi, so size the netctl nodes for it.
- **Never click "Update" in the Network app.** The update persists on the data PVC and survives image bumps. Upgrade by bumping the chart version, which pins the image digest.
- Community packaging of Ubiquiti's installer, not supported by Ubiquiti.

**Networking:** the chart makes one Service per port (443, 8080, 3478/udp, 10003/udp). All of them share `metallb.ips.unifiOs` through `allow-shared-ip`, and `systemIp` is set to that VIP so devices inform to it. The UI is at `https://<unifiOs VIP>`. It isn't exposed through the Tailscale operator because the per-port services can't share one tailnet hostname. You can still reach it over the tailnet through the OPNsense subnet router.

**Trying it next to UNA:** both can run at once on different VIPs. Restore your `.unf` into UOS, then move a single test AP:
1. Factory-reset the AP with the physical button. A software reset may not clear the old adoption.
2. In UOS, **Remove** the stale device record.
3. `ssh ubnt@<ap>` → `set-inform http://<unifiOs VIP>:8080/inform`. It has to be http, port 8080 and `/inform`.
4. Adopt it under Network → Devices. If it doesn't show up within a minute, run `set-inform` again.

Once you've picked one, set the other's `enabled: false` and `helmfile apply`. Its release is removed, but its PVCs stay until you delete the namespace.
