# Talos Platform Architecture

## Purpose

Three Talos Kubernetes clusters running on nine ESXi hosts.

## Clusters

- **mgmt** — platform services: ArgoCD, monitoring, ingress, cert-manager,
  registry, CI/CD
- **east** — workload cluster A: BotOps Cloud, APIs, rate limiter, test apps
- **west** — workload cluster B: secondary workload zone, failover tests,
  staging/prod split

Each cluster: 3 Talos control plane VMs + 3 Talos worker VMs = 6 VMs.
Total: 18 Talos VMs.

## Failure model

Each cluster has three control plane nodes spread across three ESXi hosts.
Each cluster tolerates one ESXi host failure without losing etcd quorum or
Kubernetes API availability.

Strict placement (one control plane and one worker per ESXi host within a
cluster) is enforced through vSphere DRS anti-affinity rules — see
`docs/02-vsphere-placement.md`.

Three control plane nodes is the deliberate baseline: etcd needs quorum
(`floor(N/2) + 1`), three nodes tolerate one failure, and adding a fourth
node still only tolerates one failure while increasing the probability that
some failure occurs. Five-node control planes are scope creep until there
is a real reason for them.

## Non-goals

- No five-node control planes initially
- No public exposure by default
- No Cluster API in first bootstrap
- No Longhorn in first bootstrap
- No shared control plane across clusters
- No single mega-cluster
- No one-control-plane "HA" cosplay

## Eventual platform stack

Defined now, installed later. Phase 0 installs none of it.

**Phase 1:** CNI, ArgoCD, cert-manager, ingress controller, metrics-server.

**Phase 2:** kube-prometheus-stack, Loki, Promtail/Grafana Alloy,
external-secrets or sealed-secrets.

**Phase 5:** Harbor, Vault, Jenkins or GitHub Actions runners, Backstage,
full LGTM expansion.

## Phase 0 decisions (frozen)

| Area                | Decision                                            |
| ------------------- | --------------------------------------------------- |
| First cluster       | mgmt                                                |
| Talos node IPs      | static                                              |
| API endpoint        | Talos built-in VIP                                  |
| VM creation         | OpenTofu/Terraform eventually; govc for first proof |
| CNI                 | Cilium later; keep first bootstrap simple           |
| Storage             | vSphere CSI first; NFS for shared; Longhorn later   |
| Public exposure     | None in Phase 0/1                                   |
| GitOps              | ArgoCD in mgmt cluster                              |
| Secrets             | SOPS + age                                          |
| Control plane size  | 2 vCPU / 4 GB / 50 GB                               |
| mgmt worker size    | 8 vCPU / 32 GB / 200 GB                             |
| east/west worker    | 6 vCPU / 24 GB / 150 GB                             |
