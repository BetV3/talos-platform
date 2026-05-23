# talos-platform

Three Talos Kubernetes clusters running on nine ESXi hosts. Phase 0 is the
foundation phase: design freeze, IP plan, placement, secrets policy, and
repo scaffolding. No VMs are created in this phase.

## Clusters

| Cluster | Purpose            | Topology         | Node VLAN | API VIP      |
| ------- | ------------------ | ---------------- | --------- | ------------ |
| mgmt    | Platform services  | 3 CP + 3 workers | 110       | 10.110.0.10  |
| east    | Workload cluster A | 3 CP + 3 workers | 120       | 10.120.0.10  |
| west    | Workload cluster B | 3 CP + 3 workers | 130       | 10.130.0.10  |

## Layout

```
talos-platform/
  talos/{mgmt,east,west}/{patches,generated,secrets}
  clusters/{mgmt,east,west}/{bootstrap,platform,apps}
  terraform/vsphere/{modules,clusters}
  docs/{00..05}-*.md, runbooks/
```

Generated Talos configs and secrets live under `talos/*/generated` and
`talos/*/secrets`. Both paths are gitignored. See
[docs/05-secrets-policy.md](docs/05-secrets-policy.md).

## Docs

- [00-architecture.md](docs/00-architecture.md) — clusters, failure model, non-goals
- [01-ip-plan.md](docs/01-ip-plan.md) — VLANs, subnets, pod/service CIDRs, static IPs
- [02-vsphere-placement.md](docs/02-vsphere-placement.md) — host-to-VM mapping, DRS rules
- [03-bootstrap-runbook.md](docs/03-bootstrap-runbook.md) — bootstrap step skeleton
- [04-failure-tests.md](docs/04-failure-tests.md) — failure scenarios and expected behavior
- [05-secrets-policy.md](docs/05-secrets-policy.md) — what gets encrypted, where it lives

## Phase 0 build sheet

### A. vSphere

- [ ] All 9 ESXi hosts online
- [ ] vCenter manages all 9 hosts
- [ ] Datastore capacity for 18 VMs
- [ ] Port groups exist for VLAN 110, 120, 130
- [ ] Each host sees the matching port group
- [ ] NTP healthy on ESXi
- [ ] DNS healthy for vCenter and ESXi hosts
- [ ] VM folder structure created (`/vm/Homelab/Kubernetes/Talos/{mgmt,east,west}`)
- [ ] vSphere tag categories created (`managed-by`, `os`, `cluster`, `role`, `environment`, `criticality`)
- [ ] Decided: OpenTofu primary, govc acceptable for first proof

### B. Network

- [ ] VLAN 110 gateway: 10.110.0.1/24
- [ ] VLAN 120 gateway: 10.120.0.1/24
- [ ] VLAN 130 gateway: 10.130.0.1/24
- [ ] API VIPs reserved (.10 in each subnet)
- [ ] Control plane IPs reserved (.11–.13 in each subnet)
- [ ] Worker IPs reserved (.21–.23 in each subnet)
- [ ] Admin workstation routes to all three VLANs
- [ ] Nodes have outbound HTTPS
- [ ] DNS resolver reachable from node VLANs
- [ ] NTP reachable from node VLANs

### C. DNS

- [ ] `api.mgmt.k8s.home.eramirez.dev` → 10.110.0.10
- [ ] `api.east.k8s.home.eramirez.dev` → 10.120.0.10
- [ ] `api.west.k8s.home.eramirez.dev` → 10.130.0.10
- [ ] (Optional) per-node A records
- [ ] (Optional) reserve `*.apps.{mgmt,east,west}.k8s.home.eramirez.dev`

### D. Workstation

- [ ] `brew install talosctl kubectl helm kustomize jq yq opentofu govc`
- [ ] (Optional) `brew install argocd sops age kubeseal cilium-cli`
- [ ] Local repo directory present
- [ ] Private GitHub repo created

### E. Security

- [ ] Talos machine secrets storage decided (SOPS + age)
- [ ] kubeconfig storage decided
- [ ] vSphere credentials storage decided
- [ ] `.gitignore` covers generated configs + secrets
- [ ] SOPS encrypt/decrypt tested locally

### F. Documentation

- [x] Architecture doc
- [x] IP plan doc
- [x] vSphere placement doc
- [x] Bootstrap runbook skeleton
- [x] Failure test doc
- [x] Secrets policy doc

## Phase 0 acceptance

Phase 0 is complete only when:

- [ ] Every Talos VM has a planned ESXi host
- [ ] Every Talos VM has a planned IP address
- [ ] Every cluster has a planned API VIP
- [ ] Every cluster has non-overlapping pod/service CIDRs
- [ ] VLANs and port groups are ready
- [ ] DNS records are created or clearly planned
- [ ] VM sizing is frozen
- [ ] Storage direction is chosen
- [ ] Talos VMware image/template approach is chosen
- [ ] Secrets policy exists
- [ ] Repo structure exists
- [ ] Bootstrap runbook skeleton exists

## Next

Phase 1: build the `mgmt` Talos cluster — VM creation, machine config
generation, applying configs, etcd bootstrap, kubeconfig retrieval, CNI
install, and HA validation.
