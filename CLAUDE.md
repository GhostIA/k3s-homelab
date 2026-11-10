# CLAUDE.md: k3s-homelab

Homelab k3s cluster replacing Docker Swarm. Ansible builds the nodes; helmfile deploys the apps.
Current state and open items: **read `HANDOFF.md` first.** Full runbook: `README.md`.

## Layout
- `ansible/`: control-node project (uv). Installs k3s via the official **k3s-io/k3s-ansible** collection (`k3s.orchestration`).
  - `inventory.yml`: groups `server` / `agent` (names required by the collection). Server count must be odd.
  - `group_vars/k3s_cluster/vars.yml` (plain) + `vault.yml` (ansible-vault). `host_vars/<host>/vault.yml` holds per-host `ansible_become_password`.
  - `playbooks/wipe.yml` (destructive), `prep.yml`, `cluster.yml` (prep + `k3s.orchestration.site`), `deploy.yml` (localhost: k8s objects + helmfile).
- `helmfile.yaml.gotmpl` + `env.yaml` (site values) + `values/*.yaml.gotmpl` + `charts/cluster-config/` (MetalLB CRs, vault-vip Service, optional Tailscale Connector).

## Commands (run from `ansible/` unless noted)
```sh
uv sync                                                               # toolchain (pinned in uv.lock)
uv run ansible-galaxy collection install -r requirements.yml -p ./collections
uv run ansible k3s_cluster -m ansible.builtin.command -a whoami --become   # connectivity + sudo check
uv run ansible-playbook playbooks/<name>.yml --syntax-check
uvx ansible-lint playbooks/*.yml                                      # should pass the 'production' profile
uv run ansible-playbook playbooks/cluster.yml
uv run ansible-playbook playbooks/deploy.yml [-e deploy_omada=true]
# repo root:
helmfile template --skip-deps        # render check (needs TS_OAUTH_CLIENT_ID/SECRET set to anything)
kubectl --context k3s-homelab get nodes -o wide
```
The vault password comes from 1Password through `vault_password_file = ~/.k3s-homelab/vault-pass.sh` (`op read ...`). Don't add `--ask-vault-pass`.

## Hard rules
- **Ask before anything destructive or disruptive:** `wipe.yml`, uninstalling k3s, reboots, deleting PVCs/namespaces, scaling down Swarm services, `stop_docker`, and firewall changes on a remote host. State what will happen and on which hosts, then wait.
- **Never print, echo, log or commit secrets**: vault contents, tokens, sudo passwords, `~/.vault-pki/*.key`, kubeconfigs, Vault unseal keys/root token. Keep `no_log: true` on secret-handling tasks. Vault init/unseal stays manual. Don't automate it.
- **Use premade collections/charts/modules over hand-written code.** Upstream chart if one exists, else `bjw-s/app-template`. Ansible: `ansible.posix`, `community.general`, `community.crypto`, `kubernetes.core`. Don't fork or reimplement `k3s.orchestration`. Configure it through its vars.
- **Routing is BGP only. Never suggest or configure OSPF** anywhere (FreeBSD igc multicast breaks it). RouterOS is 7.20+: BGP needs `/routing bgp instance` and `instance=i1` on connections.
- **firewalld over SSH:** never bind a whole subnet as a zone `source` (that locked SSH out once). Prefer rich rules in the existing zone. Test runtime-only first, or set a rollback timer, and confirm SSH from a second session before making it permanent.
- Don't use Bitnami charts/images (moved to unmaintained `bitnamilegacy`, Aug 2025).
- Flag mistakes and corrections immediately and plainly. Don't silently work around them.

## Environment facts
- Node subnet **192.168.30.0/24**. MetalLB BGP pool **192.168.31.0/27**: Omada .10, UniFi .11, Vault .12, UniFi OS .13. Cluster ASN 65010 (eBGP) ↔ hEX S AS 65000.
- k3s data in **/srv/k3s** (`k3s_server_location`; the collection symlinks /var/lib/rancher/k3s). servicelb + traefik disabled, embedded etcd (`--cluster-init` on server1), secrets-encryption on.
- Nodes are mixed arch and distro (x86 + arm64; Fedora 42 on radxa-qcom with SELinux **disabled** and a vendor kernel that only has the nft path). Check `k3s check-config` on new ARM boards. `ansible_user: ghosty`. Sudo passwords differ per host.
- Control machine: macOS (Apple Silicon). No `shred` there: use `rm -P`. BSD `sed` needs `sed -i ''`.
- Omada uses an external Mongo on "radxa" (pre-existing) and must never run alongside the Swarm Omada against the same DB.
- Single-writer apps (Omada, UniFi, their Mongos): 1 replica, failover via Longhorn on `role=netctl` nodes (label + `NoSchedule` taint). Self-replicating apps (Vault Raft): local-path, one pod per node.

## Verifying changes
- Ansible: `--syntax-check`, `ansible-lint`, and `--check --diff` against a single host (`-l <host>`) before a real run.
- Helm: `helmfile template` / `helmfile diff` before `apply`. Never `apply` without showing the diff first.
- After a cluster change: `kubectl get nodes,pods -A -o wide`, and on the hEX S `/routing bgp session print`, `/ip route print where bgp`.
