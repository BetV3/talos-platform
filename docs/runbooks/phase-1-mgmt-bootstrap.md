# Phase 1: mgmt Talos Cluster Bootstrap

## Cluster
mgmt

## Endpoint
https://api.mgmt.k8s.home.eramirez.dev:6443

## API VIP
10.110.0.10

## Talos version
v1.13.2 (pinned). Do not use the v1.14.0-alpha line.

## Nodes

| Node             | Role          | IP          | ESXi Host |
| ---------------- | ------------- | ----------- | --------- |
| talos-mgmt-cp-01 | control-plane | 10.110.0.11 | esxi-01   |
| talos-mgmt-cp-02 | control-plane | 10.110.0.12 | esxi-02   |
| talos-mgmt-cp-03 | control-plane | 10.110.0.13 | esxi-03   |
| talos-mgmt-wk-01 | worker        | 10.110.0.21 | esxi-01   |
| talos-mgmt-wk-02 | worker        | 10.110.0.22 | esxi-02   |
| talos-mgmt-wk-03 | worker        | 10.110.0.23 | esxi-03   |

## Network

| Item          | Value           |
| ------------- | --------------- |
| Node VLAN     | 110             |
| Node subnet   | 10.110.0.0/24   |
| Gateway       | 10.110.0.1      |
| Pod CIDR      | 172.20.0.0/16   |
| Service CIDR  | 172.21.0.0/16   |
| Port group    | PG-K8S-MGMT-NODES |

## Bootstrap node
talos-mgmt-cp-01 / 10.110.0.11

## CNI
Cilium 1.19.4 with kube-proxy kept enabled. `ipam.mode=kubernetes`.
`SYS_MODULE` is dropped from Cilium agent capabilities because Talos
does not permit workloads to load kernel modules.

## Endpoints

| Use         | Target                                  |
| ----------- | --------------------------------------- |
| kubectl     | api.mgmt.k8s.home.eramirez.dev (VIP)    |
| talosctl    | Direct CP IPs (10.110.0.11/12/13)       |

Do not point `talosctl` at the VIP — the VIP depends on etcd, which
makes it useless during the exact failures you would use `talosctl` to
recover from.

## Phase 1 sequence

1. Generate secrets: `talosctl gen secrets -o talos/mgmt/secrets/secrets.yaml`
2. Generate base configs with the three common patches under `talos/mgmt/patches/common/`.
3. Patch per-node configs from `talos/mgmt/patches/nodes/` into `talos/mgmt/generated/talos-mgmt-*.yaml`.
4. Validate all six configs with `talosctl validate --mode cloud`.
5. Create the six VMs in vSphere (do not power on).
6. Apply `guestinfo.talos.config` (base64) and `disk.enableUUID=1` via `govc vm.change`.
7. Power on control planes only. Confirm `talosctl version` against each.
8. `talosctl -n 10.110.0.11 bootstrap` once. Watch `talosctl health` and `etcd members`.
9. `talosctl kubeconfig` from cp-01 into `talos/mgmt/generated/mgmt.kubeconfig`.
10. Install Cilium via Helm (values per section 14 of `PHASE1.md`).
11. Power on workers. Wait for `kubectl get nodes` to show all six Ready.
12. Label workers and apply zone/platform labels.
13. Smoke test: nginx deployment + curl pod in `smoke-test` namespace.
14. Run failure tests 1–5 (worker reboot, CP reboot, ESXi host down, VIP failover, restore).

## Validation checklist

- [ ] `talosctl -n 10.110.0.11 health` passes
- [ ] `talosctl -n 10.110.0.11 etcd members` shows 3 members
- [ ] `kubectl get nodes` shows all 6 Ready
- [ ] `kubectl get --raw=/readyz` and `/livez` both pass
- [ ] Cilium DaemonSet and operator Running in `kube-system`
- [ ] CoreDNS Running in `kube-system`
- [ ] nginx smoke test returns HTTP 200 from in-cluster curl
- [ ] `nginx-spread` lands one pod per zone (mgmt-a/b/c)
- [ ] `dig api.mgmt.k8s.home.eramirez.dev` returns 10.110.0.10
- [ ] One-worker reboot test passed
- [ ] One-control-plane reboot test passed
- [ ] One-ESXi-host failure test passed
- [ ] API VIP failover test passed
- [ ] Recovery from failed host test passed

## Files

| Path                                            | Purpose                              |
| ----------------------------------------------- | ------------------------------------ |
| `talos/mgmt/patches/common/cluster-common.yaml` | CNI=none, pod/service CIDRs         |
| `talos/mgmt/patches/common/install-disk.yaml`   | `/dev/sda` install target            |
| `talos/mgmt/patches/common/time-dns.yaml`       | NTP + DNS resolvers                  |
| `talos/mgmt/patches/nodes/talos-mgmt-cp-0X.yaml` | CP hostname, IP, route, VIP         |
| `talos/mgmt/patches/nodes/talos-mgmt-wk-0X.yaml` | Worker hostname, IP, route          |
| `talos/mgmt/generated/`                         | Generated configs (gitignored)       |
| `talos/mgmt/secrets/`                           | Cluster secrets (gitignored)         |
| `.env.mgmt`                                     | Local env vars (gitignored)          |

## Deviations

Record any deviation from the patches or PHASE1.md procedure here:

- _(none yet)_
