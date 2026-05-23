# IP Plan

All clusters use static IPs. Each cluster gets its own node VLAN/subnet
and non-overlapping pod/service CIDRs.

## Node networks

| Cluster | VLAN | Subnet          | Gateway      | API VIP      |
| ------- | ---- | --------------- | ------------ | ------------ |
| mgmt    | 110  | 10.110.0.0/24   | 10.110.0.1   | 10.110.0.10  |
| east    | 120  | 10.120.0.0/24   | 10.120.0.1   | 10.120.0.10  |
| west    | 130  | 10.130.0.0/24   | 10.130.0.1   | 10.130.0.10  |

## Pod and service CIDRs

| Cluster | Pod CIDR       | Service CIDR   |
| ------- | -------------- | -------------- |
| mgmt    | 172.20.0.0/16  | 172.21.0.0/16  |
| east    | 172.22.0.0/16  | 172.23.0.0/16  |
| west    | 172.24.0.0/16  | 172.25.0.0/16  |

These must not overlap with existing homelab subnets, VPN ranges, Docker
networks, or Cloudflare tunnel ranges. Overlap bugs hide for a long time
and reveal themselves at the worst possible moment.

## Static IP assignment

### mgmt

| VM                | IP            |
| ----------------- | ------------- |
| API VIP           | 10.110.0.10   |
| talos-mgmt-cp-01  | 10.110.0.11   |
| talos-mgmt-cp-02  | 10.110.0.12   |
| talos-mgmt-cp-03  | 10.110.0.13   |
| talos-mgmt-wk-01  | 10.110.0.21   |
| talos-mgmt-wk-02  | 10.110.0.22   |
| talos-mgmt-wk-03  | 10.110.0.23   |

### east

| VM                | IP            |
| ----------------- | ------------- |
| API VIP           | 10.120.0.10   |
| talos-east-cp-01  | 10.120.0.11   |
| talos-east-cp-02  | 10.120.0.12   |
| talos-east-cp-03  | 10.120.0.13   |
| talos-east-wk-01  | 10.120.0.21   |
| talos-east-wk-02  | 10.120.0.22   |
| talos-east-wk-03  | 10.120.0.23   |

### west

| VM                | IP            |
| ----------------- | ------------- |
| API VIP           | 10.130.0.10   |
| talos-west-cp-01  | 10.130.0.11   |
| talos-west-cp-02  | 10.130.0.12   |
| talos-west-cp-03  | 10.130.0.13   |
| talos-west-wk-01  | 10.130.0.21   |
| talos-west-wk-02  | 10.130.0.22   |
| talos-west-wk-03  | 10.130.0.23   |

## DNS

| Record                                         | Type | Target        |
| ---------------------------------------------- | ---- | ------------- |
| `api.mgmt.k8s.home.eramirez.dev`               | A    | 10.110.0.10   |
| `api.east.k8s.home.eramirez.dev`               | A    | 10.120.0.10   |
| `api.west.k8s.home.eramirez.dev`               | A    | 10.130.0.10   |
| `*.apps.mgmt.k8s.home.eramirez.dev` (reserved) | —    | mgmt ingress  |
| `*.apps.east.k8s.home.eramirez.dev` (reserved) | —    | east ingress  |
| `*.apps.west.k8s.home.eramirez.dev` (reserved) | —    | west ingress  |

Optional per-node A records under `home.eramirez.dev` for the eighteen VMs.

## vSphere port groups

| Port group           | VLAN | Purpose            |
| -------------------- | ---- | ------------------ |
| PG-K8S-MGMT-NODES    | 110  | mgmt Talos nodes   |
| PG-K8S-EAST-NODES    | 120  | east Talos nodes   |
| PG-K8S-WEST-NODES    | 130  | west Talos nodes   |

## Firewall — admin workstation to nodes

| Protocol/port    | Purpose                         |
| ---------------- | ------------------------------- |
| TCP 50000        | Talos API (`talosctl`)          |
| TCP 6443         | Kubernetes API                  |
| ICMP             | Sanity checks                   |
| TCP/UDP 53       | DNS                             |
| UDP 123          | NTP                             |
| TCP 443 outbound | Image pulls, registry, updates  |

Intra-cluster traffic within the node VLAN is allowed without artificial
restriction.

## Talos VIP note

The Talos built-in VIP for the Kubernetes API requires all control plane
nodes to share the same L2 network, and VIP leadership election depends on
etcd. Direct node IPs must remain reachable for recovery when etcd is
unhealthy — document and use them, do not rely on the VIP for emergency
Talos operations.
