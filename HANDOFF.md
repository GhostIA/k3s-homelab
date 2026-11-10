# Handoff: Swarm → k3s migration (homelab)

Context for Claude Code picking this up. Repo: `k3s-homelab/` (this directory). Control machine: Sarah's Mac at `/Users/ghostia/k3s-homelab`, driving everything remotely with `uv` + Ansible.

## Goal
Replace an unreliable Docker Swarm with k3s and deploy apps via Helm (helmfile). In scope now: Omada controller, UniFi (Network Application; UniFi OS Server optional), Tailscale operator, HashiCorp Vault (HA Raft, one VIP), Longhorn for failover of single-writer apps. Must scale by adding nodes / releases.

## Where we left off
- **Ansible not yet run.** Sarah was creating `ansible/group_vars/k3s_cluster/vault.yml` (it didn't exist: only `vault.yml.example` ships). Last error: `Unable to read source file ... vault.yml`. Fix given: `cp vault.yml.example vault.yml && uv run ansible-vault encrypt ... && uv run ansible-vault edit ...`.
- Vault password lives in **1Password**: `vault_password_file = ~/.k3s-homelab/vault-pass.sh` **is set** in `ansible/ansible.cfg` (script does `op read ...`; existence/working of the script itself not verified).
- Per-host sudo passwords: `host_vars/server1/vault.yml` and `host_vars/radxa-qcom/vault.yml` **exist** (contents not checked). **`group_vars/k3s_cluster/vault.yml` still does NOT exist.** Create it from `vault.yml.example` before any run.
- **Inventory bug to resolve with Sarah:** `mu-docker` has `ansible_host: 192.168.30.15`, the same IP as `server1`. Ask for mu-docker's real IP (or whether it should be removed) before running anything. `stop_docker` is correctly still commented out.
- `admin_cidrs: []` and `env.yaml` `metallb.peerAddress: FILL` are still unset.
- The repo is not a git repo yet. Suggest `git init` + commit before the first run (`.gitignore` already excludes collections, .venv, keys).
- Nodes are in a **half-configured state from manual attempts**. `wipe.yml` is meant to clean all of it:
  - **server1 192.168.30.15**: k3s server running (stable v1.37.2+k3s1, manual install, default data dir probably). Earlier a hand-made firewalld zone `k3s` with source `192.168.30.0/24` locked SSH out from the subnet; the fix (copy default-zone services into it) status is unknown. `wipe.yml` deletes that zone.
  - **radxa-qcom 192.168.30.26** (Qualcomm arm64, **Fedora 42**, SELinux **Disabled**, vendor kernel without legacy `ip_tables`, but has nft/`nft_compat`/vxlan/br_netfilter as modules): k3s agent installed manually. Config fixed to agent. Reached the API after firewalld fix. **Registration with server1 not confirmed** (only one node showed in `get nodes`). Has short token, which logs a CA-hash warning.
  - **mu-docker**: still the Swarm host (presumably running the current Omada/UniFi). Not yet a k3s node. Keep `stop_docker` off until after cutover.
  - Third inventory node: Sarah has 3 nodes total. IP/name of the 3rd not given yet.

## Repo layout
```
env.yaml                    site values for helmfile (only FILL left: metallb.peerAddress)
helmfile.yaml.gotmpl        releases: metallb, tailscale-operator, cluster-config (local chart), longhorn,
                            vault (wait:false), omada, unifi (installed: unifi.enabled), unifi-os (unifiOs.enabled)
charts/cluster-config/      MetalLB IPAddressPool/BGPPeer/BGPAdvertisement, vault-vip Service, optional TS Connector
values/*.yaml.gotmpl        per-release values
ansible/
  pyproject.toml, uv.lock   uv-managed toolchain (ansible-core, netaddr, kubernetes, cryptography)
  requirements.yml          k3s-io/k3s-ansible (git main), ansible.posix, community.general, community.crypto, kubernetes.core
  ansible.cfg               collections_path ./collections; become_ask_pass False (sudo pw from vault)
  inventory.yml             server1 .15 (extra_server_args --cluster-init), radxa-qcom .26 agent; others commented
  group_vars/k3s_cluster/vars.yml        k3s.orchestration vars + node_cidr + admin_cidrs
  group_vars/k3s_cluster/vault.yml.example
  playbooks/wipe.yml        DESTRUCTIVE (needs -e confirm_wipe=yes): uninstall k3s, rm /etc/rancher/{k3s,node}, /srv/k3s,
                            /var/lib/rancher/k3s, hand-made firewalld zone k3s + policy + rich rules
  playbooks/prep.yml        Docker stop (stop_docker), Longhorn pkgs, nft kernel modules, /srv/k3s + SELinux
                            fcontext or skip-flags when disabled, firewalld: ssh+cockpit+7946 in zone internal,
                            cni0/flannel.1 trusted, forward policy k3s-to-pods, 6443 from admin_cidrs
  playbooks/cluster.yml     prep.yml + import k3s.orchestration.site
  playbooks/deploy.yml      (localhost) netctl label/taint, namespaces, secrets, Vault CA+cert via community.crypto
                            (~/.vault-pki), helmfile deps/apply (omada held back unless -e deploy_omada=true)
README.md                   full runbook ("Run order (Ansible)")
```

## Run sequence (from ansible/)
```sh
uv sync && uv run ansible-galaxy collection install -r requirements.yml -p ./collections
uv run ansible k3s_cluster -m ansible.builtin.command -a whoami --become    # every host → root
uv run ansible-playbook playbooks/wipe.yml -e confirm_wipe=yes
uv run ansible-playbook playbooks/cluster.yml
kubectl --context k3s-homelab get nodes -o wide
uv run ansible-playbook playbooks/deploy.yml
# then by hand: Vault init/unseal (README step 5), hEX S BGP (step 3), cutover (step 6)
```

## Still to fill
- `vault.yml`: `vault_k3s_token`, `vault_omada_mongo_uri`, `vault_ts_oauth_client_id/secret`, default `ansible_become_password`
- `host_vars/<name>/vault.yml`: per-host `ansible_become_password`
- `vars.yml` `admin_cidrs`: Mac's source network. If via Tailscale through the OPNsense subnet router, it's the SNAT address on 192.168.30.x
- `env.yaml` `metallb.peerAddress`: hEX S IP on 192.168.30.0/24 (likely .1, unconfirmed)
- `inventory.yml`: 3rd node; `netctl: true` on the x86 nodes meant for Omada/UniFi
- Scale to hardware: `vault.replicas` (3 needs 3 nodes; use 1 for now), `longhorn.replicas` = number of netctl nodes. With **no** netctl hosts, Omada/UniFi stay Pending. UniFi Mongo is pinned to amd64.

## Fixed decisions
- **Routing: BGP only, never OSPF** (FreeBSD igc multicast issue). MetalLB BGP, cluster ASN **65010** eBGP to hEX S AS **65000**. RouterOS 7.20+ needs `instance=i1` on connections; filter accepts only /32s from the pool.
- MetalLB pool **192.168.31.0/27**; VIPs Omada .10, UniFi .11, Vault .12, UniFi OS .13. Node subnet 192.168.30.0/24.
- k3s: embedded etcd, servicelb + traefik disabled, secrets-encryption, data at **/srv/k3s** (collection symlinks /var/lib/rancher/k3s), `user_kubectl: false`, kubeconfig merged on the Mac as context `k3s-homelab`.
- Omada: mbentley chart 1.5.4 (6.3.0.111), single replica + Longhorn failover, external Mongo on "radxa" (Sarah's existing; unclear if radxa-qcom). Omada native cluster mode was rejected for k8s (static node IPs, ≥3 nodes, manual init; no chart support, mbentley#553 open).
- UniFi: linuxserver UNA via bjw-s app-template 4.6.2 + mongo:8.0 (default). UniFi OS Server (chrissnell chart 0.2.16, privileged systemd) optional/off.
- Vault 0.34.1 chart (2.0.4), Raft on local-path (not Longhorn), TLS 1.3 private CA, injector off, Shamir manual unseal. Keys never pass through Ansible.
- Bitnami images are deprecated (bitnamilegacy, Aug 2025). Don't use the Bitnami Mongo chart.

## Working style (important)
- Terse, command-ready answers with real values, no placeholders where values are known. Flag corrections immediately.
- **Use premade libraries/collections over hand-written code.** Pushes back on reinventing.
- **Confirm before destructive actions** (wipes, reboots, removing accounts).
- Firewall changes over SSH: use runtime-first or a rollback timer. A source-bound firewalld zone already caused one lockout.
- Verify vendor/CLI claims against primary sources. ARM vendor kernels routinely miss pieces (`k3s check-config`).

## Untested / risky (watch first run)
- firewalld forward policy `k3s-to-pods` for MetalLB VIP traffic. Verify with `curl -k https://192.168.31.10:8043` from a non-node.
- k3s.orchestration's firewalld handling binds node IPs to zone `internal`. prep.yml adds ssh/cockpit there. Check SSH between nodes still works.
- Fedora isn't on k3s-ansible's official OS list (RHEL family is). The installer chose `k3s-selinux` el8 on Fedora 42.
- radxa-qcom networking via nft_compat on a vendor kernel: check flannel/kube-proxy pods and cross-node pod traffic.
- Longhorn on Fedora + arm64 (radxa-qcom) not exercised.
