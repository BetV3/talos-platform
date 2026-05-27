# Phase 1: Build the `mgmt` Talos cluster

## Goal

Build the first HA Talos Kubernetes cluster:

```text
Cluster: mgmt
Nodes: 3 control planes + 3 workers
Platform: VMware ESXi / vCenter
OS: Talos Linux
Kubernetes API endpoint: api.mgmt.k8s.home.eramirez.dev
API VIP: 10.110.0.10
Node VLAN: 110
Node subnet: 10.110.0.0/24
```

Phase 1 is **not** about building the full platform stack. It is only about getting a clean, repeatable, HA Kubernetes cluster online.

That means:

```text
Included:
- Talos VM deployment
- Talos machine configs
- static IPs
- API VIP
- etcd bootstrap
- kubeconfig retrieval
- CNI installation
- basic node validation
- basic failure validation

Not included:
- ArgoCD
- Harbor
- Vault
- Jenkins
- Backstage
- vSphere CSI
- Prometheus/Loki/Grafana
- public ingress
- Cloudflare Tunnel
```

Do not sneak extra services into this phase. That is how “just one more thing” becomes a cursed platform casserole.

---

# Phase 1 architecture

## Final mgmt cluster layout

| ESXi host | Control plane VM   |            IP | Worker VM          |            IP |
| --------- | ------------------ | ------------: | ------------------ | ------------: |
| `esxi-01` | `talos-mgmt-cp-01` | `10.110.0.11` | `talos-mgmt-wk-01` | `10.110.0.21` |
| `esxi-02` | `talos-mgmt-cp-02` | `10.110.0.12` | `talos-mgmt-wk-02` | `10.110.0.22` |
| `esxi-03` | `talos-mgmt-cp-03` | `10.110.0.13` | `talos-mgmt-wk-03` | `10.110.0.23` |

Cluster endpoint:

```text
https://api.mgmt.k8s.home.eramirez.dev:6443
```

VIP:

```text
10.110.0.10
```

The Talos VIP is useful because it gives the Kubernetes API a stable address without needing an external load balancer, but the control plane nodes must share the same Layer 2 network, and VIP leadership depends on etcd. Do **not** rely on the VIP for Talos API recovery when etcd is broken. Use direct control-plane node IPs for `talosctl` operations. ([Sidero Documentation][1])

---

# Phase 1 decision freeze

Use these decisions for Phase 1.

| Area                      | Decision                                                  |
| ------------------------- | --------------------------------------------------------- |
| First cluster             | `mgmt` only                                               |
| Control plane count       | 3                                                         |
| Worker count              | 3                                                         |
| API endpoint              | `api.mgmt.k8s.home.eramirez.dev`                          |
| API VIP                   | `10.110.0.10`                                             |
| Talos management endpoint | direct CP IPs, not VIP                                    |
| Node IP style             | static                                                    |
| CNI                       | Cilium with kube-proxy kept enabled for now               |
| VM creation               | vCenter GUI acceptable, `govc` preferred, Terraform later |
| Storage                   | VM disks only in Phase 1                                  |
| GitOps                    | not yet                                                   |
| Public exposure           | none                                                      |

Use **Talos v1.13.2** as the pinned build version unless you verify a newer stable release immediately before deployment. The official Talos GitHub releases page showed Talos `v1.13.2` released on May 12, 2026, while `v1.14.0-alpha.0` was listed as a pre-release, so do not use the alpha line for this build unless you want needless suffering wearing a lab coat. ([GitHub][2])

---

# 1. Phase 1 prerequisites

Before building anything, these must already be true.

## vSphere prerequisites

```text
[ ] vCenter can manage esxi-01, esxi-02, esxi-03
[ ] Port group PG-K8S-MGMT-NODES exists on VLAN 110
[ ] esxi-01, esxi-02, esxi-03 can access that port group
[ ] Datastore has enough free space for 6 VMs
[ ] You have a Talos VMware OVA/template ready
[ ] VM folder exists for mgmt Talos nodes
[ ] You know which datastore the VMs will use
[ ] You know which resource pool/folder the VMs will use
```

Talos on VMware uses VMware `guestinfo` to provide the machine configuration to the VM, and the VMware docs also show setting `disk.enableUUID=1`, which matters later for vSphere storage/provider integration. ([Sidero Documentation][3])

## Network prerequisites

```text
[ ] VLAN 110 gateway exists: 10.110.0.1/24
[ ] DNS resolver reachable from VLAN 110
[ ] NTP reachable from VLAN 110
[ ] VLAN 110 has outbound HTTPS access
[ ] Admin workstation can reach 10.110.0.0/24
[ ] TCP 50000 allowed from admin workstation to Talos nodes
[ ] TCP 6443 allowed from admin workstation to Kubernetes API VIP
[ ] DNS record exists: api.mgmt.k8s.home.eramirez.dev -> 10.110.0.10
```

Ports that matter immediately:

|         Port | Purpose             |
| -----------: | ------------------- |
|  TCP `50000` | Talos API           |
|   TCP `6443` | Kubernetes API      |
|    UDP `123` | NTP                 |
| TCP/UDP `53` | DNS                 |
|    TCP `443` | image pulls / HTTPS |

## Workstation prerequisites

Install:

```bash
brew install talosctl kubectl helm jq yq govc sops age
```

Optional but useful:

```bash
brew install kustomize cilium-cli
```

---

# 2. Create the Phase 1 repo structure

From your workstation:

```bash
mkdir -p ~/homelab/talos-platform
cd ~/homelab/talos-platform

mkdir -p talos/mgmt/patches/common
mkdir -p talos/mgmt/patches/nodes
mkdir -p talos/mgmt/generated
mkdir -p talos/mgmt/secrets
mkdir -p docs/runbooks
```

Expected structure:

```text
talos-platform/
  talos/
    mgmt/
      patches/
        common/
        nodes/
      generated/
      secrets/
  docs/
    runbooks/
```

Create a `.gitignore` now:

```bash
cat > .gitignore <<'EOF'
talos/*/generated/*.yaml
talos/*/generated/talosconfig
talos/*/secrets/*.yaml
*.kubeconfig
.env
.DS_Store
EOF
```

Bluntly: if you commit plaintext Talos secrets to GitHub, even a private repo, you are creating cleanup work for future you. Future you already has enough problems.

---

# 3. Define environment variables

Create a local environment file.

```bash
cat > .env.mgmt <<'EOF'
export CLUSTER_NAME="mgmt"
export CLUSTER_ENDPOINT="https://api.mgmt.k8s.home.eramirez.dev:6443"

export MGMT_API_VIP="10.110.0.10"
export MGMT_GATEWAY="10.110.0.1"
export MGMT_PREFIX="24"
export MGMT_DNS_1="10.110.0.1"
export MGMT_DNS_2="1.1.1.1"

export TALOSCONFIG="$PWD/talos/mgmt/generated/talosconfig"
export KUBECONFIG="$PWD/talos/mgmt/generated/mgmt.kubeconfig"
EOF

source .env.mgmt
```

If your DNS server is not `10.110.0.1`, change it. Do not blindly copy values like a YAML raccoon.

---

# 4. Choose the CNI approach

Use **Cilium**, but in the conservative Phase 1 mode:

```text
Cilium: yes
kube-proxy replacement: no
Hubble: no
Gateway API: no
BGP: no
L2 announcements: no
Network policies: later
```

Why this choice:

| Option                    | Verdict                                                              |
| ------------------------- | -------------------------------------------------------------------- |
| Talos default Flannel     | Easier, but less aligned with where you want to go                   |
| Cilium with kube-proxy    | Best Phase 1 balance                                                 |
| Cilium without kube-proxy | Good later, too much for first bootstrap                             |
| Calico                    | Fine, but Cilium is stronger for your future BGP/eBPF/platform story |

When using Cilium on Talos, the Talos docs say to generate the machine config with the CNI set to `none`; if you want Cilium without kube-proxy, you also disable kube-proxy in the Talos config. We are **not** disabling kube-proxy in Phase 1. ([Sidero Documentation][4])

---

# 5. Create Talos common patches

## 5.1 Common cluster patch

Create:

```bash
cat > talos/mgmt/patches/common/cluster-common.yaml <<'EOF'
cluster:
  network:
    cni:
      name: none
    podSubnets:
      - 172.20.0.0/16
    serviceSubnets:
      - 172.21.0.0/16
EOF
```

This tells Talos:

```text
Do not install the default CNI.
Use these pod and service CIDRs.
We will install Cilium manually.
```

Talos supports patching generated machine configs, and Sidero documents both using `talosctl gen config` with patches and patching generated configs afterward for per-node customization. ([Sidero Documentation][5])

## 5.2 Install disk patch

Create:

```bash
cat > talos/mgmt/patches/common/install-disk.yaml <<'EOF'
machine:
  install:
    disk: /dev/sda
EOF
```

For VMware with a single disk, `/dev/sda` is the likely disk. If Talos sees a different disk name in your VM, you fix this before applying to all nodes. Guessing disk paths across 6 VMs is apparently how people invent pain.

## 5.3 Time and DNS patch

Create:

```bash
cat > talos/mgmt/patches/common/time-dns.yaml <<'EOF'
machine:
  time:
    servers:
      - time.cloudflare.com
      - time.google.com
  network:
    nameservers:
      - 10.110.0.1
      - 1.1.1.1
EOF
```

Talos supports DNS and NTP configuration in the machine network/time configuration, and static addressing should include addresses, routes, and DNS so the node can actually resolve and pull images instead of sitting there like expensive furniture. ([Sidero Documentation][6])

---

# 6. Create per-node network patches

Because Talos uses predictable interface names, do **not** hardcode `eth0` unless you verify it. Talos supports selecting a single physical NIC using `deviceSelector: physical: true`, which is cleaner for a one-NIC VMware VM. ([Sidero Documentation][7])

## Control plane 1

```bash
cat > talos/mgmt/patches/nodes/talos-mgmt-cp-01.yaml <<'EOF'
machine:
  network:
    hostname: talos-mgmt-cp-01
    interfaces:
      - deviceSelector:
          physical: true
        addresses:
          - 10.110.0.11/24
        routes:
          - network: 0.0.0.0/0
            gateway: 10.110.0.1
        vip:
          ip: 10.110.0.10
EOF
```

## Control plane 2

```bash
cat > talos/mgmt/patches/nodes/talos-mgmt-cp-02.yaml <<'EOF'
machine:
  network:
    hostname: talos-mgmt-cp-02
    interfaces:
      - deviceSelector:
          physical: true
        addresses:
          - 10.110.0.12/24
        routes:
          - network: 0.0.0.0/0
            gateway: 10.110.0.1
        vip:
          ip: 10.110.0.10
EOF
```

## Control plane 3

```bash
cat > talos/mgmt/patches/nodes/talos-mgmt-cp-03.yaml <<'EOF'
machine:
  network:
    hostname: talos-mgmt-cp-03
    interfaces:
      - deviceSelector:
          physical: true
        addresses:
          - 10.110.0.13/24
        routes:
          - network: 0.0.0.0/0
            gateway: 10.110.0.1
        vip:
          ip: 10.110.0.10
EOF
```

## Worker 1

```bash
cat > talos/mgmt/patches/nodes/talos-mgmt-wk-01.yaml <<'EOF'
machine:
  network:
    hostname: talos-mgmt-wk-01
    interfaces:
      - deviceSelector:
          physical: true
        addresses:
          - 10.110.0.21/24
        routes:
          - network: 0.0.0.0/0
            gateway: 10.110.0.1
EOF
```

## Worker 2

```bash
cat > talos/mgmt/patches/nodes/talos-mgmt-wk-02.yaml <<'EOF'
machine:
  network:
    hostname: talos-mgmt-wk-02
    interfaces:
      - deviceSelector:
          physical: true
        addresses:
          - 10.110.0.22/24
        routes:
          - network: 0.0.0.0/0
            gateway: 10.110.0.1
EOF
```

## Worker 3

```bash
cat > talos/mgmt/patches/nodes/talos-mgmt-wk-03.yaml <<'EOF'
machine:
  network:
    hostname: talos-mgmt-wk-03
    interfaces:
      - deviceSelector:
          physical: true
        addresses:
          - 10.110.0.23/24
        routes:
          - network: 0.0.0.0/0
            gateway: 10.110.0.1
EOF
```

---

# 7. Generate Talos secrets and base configs

Generate secrets:

```bash
talosctl gen secrets \
  --output-file talos/mgmt/secrets/secrets.yaml
```

Generate base configs:

```bash
talosctl gen config mgmt "$CLUSTER_ENDPOINT" \
  --with-secrets talos/mgmt/secrets/secrets.yaml \
  --output-dir talos/mgmt/generated \
  --config-patch @talos/mgmt/patches/common/cluster-common.yaml \
  --config-patch @talos/mgmt/patches/common/install-disk.yaml \
  --config-patch @talos/mgmt/patches/common/time-dns.yaml
```

This should create:

```text
talos/mgmt/generated/controlplane.yaml
talos/mgmt/generated/worker.yaml
talos/mgmt/generated/talosconfig
```

Validate base configs:

```bash
talosctl validate \
  --config talos/mgmt/generated/controlplane.yaml \
  --mode cloud

talosctl validate \
  --config talos/mgmt/generated/worker.yaml \
  --mode cloud
```

The Talos VMware docs show validating machine configs with `talosctl validate --mode cloud`, then using `govc` to pass machine configs into VMware guestinfo. ([Sidero Documentation][3])

---

# 8. Generate per-node configs

Patch the base control plane config for each control plane:

```bash
talosctl machineconfig patch \
  talos/mgmt/generated/controlplane.yaml \
  --patch @talos/mgmt/patches/nodes/talos-mgmt-cp-01.yaml \
  --output talos/mgmt/generated/talos-mgmt-cp-01.yaml

talosctl machineconfig patch \
  talos/mgmt/generated/controlplane.yaml \
  --patch @talos/mgmt/patches/nodes/talos-mgmt-cp-02.yaml \
  --output talos/mgmt/generated/talos-mgmt-cp-02.yaml

talosctl machineconfig patch \
  talos/mgmt/generated/controlplane.yaml \
  --patch @talos/mgmt/patches/nodes/talos-mgmt-cp-03.yaml \
  --output talos/mgmt/generated/talos-mgmt-cp-03.yaml
```

Patch the base worker config for each worker:

```bash
talosctl machineconfig patch \
  talos/mgmt/generated/worker.yaml \
  --patch @talos/mgmt/patches/nodes/talos-mgmt-wk-01.yaml \
  --output talos/mgmt/generated/talos-mgmt-wk-01.yaml

talosctl machineconfig patch \
  talos/mgmt/generated/worker.yaml \
  --patch @talos/mgmt/patches/nodes/talos-mgmt-wk-02.yaml \
  --output talos/mgmt/generated/talos-mgmt-wk-02.yaml

talosctl machineconfig patch \
  talos/mgmt/generated/worker.yaml \
  --patch @talos/mgmt/patches/nodes/talos-mgmt-wk-03.yaml \
  --output talos/mgmt/generated/talos-mgmt-wk-03.yaml
```

Validate all six:

```bash
for f in talos/mgmt/generated/talos-mgmt-*.yaml; do
  echo "Validating $f"
  talosctl validate --config "$f" --mode cloud
done
```

Expected result:

```text
all configs valid
```

If one fails, stop. Do not “try it anyway.” Kubernetes rewards optimism with multi-hour troubleshooting sessions.

---

# 9. Prepare VMware VM template or OVA

You have two sane options.

## Option A: Use `govc` and OVA

This is closer to the Sidero VMware docs. The docs show importing the Talos VMware OVA into a content library, deploying VMs from it, and passing the machine config with `guestinfo.talos.config`. ([Sidero Documentation][3])

## Option B: Use vCenter GUI for the first cluster

This is acceptable for Phase 1 if your goal is learning and verification.

But document every setting, because undocumented GUI work is just folklore with a mouse.

Recommended VM settings:

| Setting           |       Control plane |              Worker |
| ----------------- | ------------------: | ------------------: |
| vCPU              |                   2 |                   8 |
| RAM               |                4 GB |               32 GB |
| Disk              |               50 GB |              200 GB |
| NIC               |             vmxnet3 |             vmxnet3 |
| Port group        | `PG-K8S-MGMT-NODES` | `PG-K8S-MGMT-NODES` |
| Firmware          |                 EFI |                 EFI |
| SCSI controller   |  VMware Paravirtual |  VMware Paravirtual |
| `disk.enableUUID` |              `TRUE` |              `TRUE` |

Create these VMs but do not power them on yet:

```text
talos-mgmt-cp-01
talos-mgmt-cp-02
talos-mgmt-cp-03
talos-mgmt-wk-01
talos-mgmt-wk-02
talos-mgmt-wk-03
```

---

# 10. Apply configs using VMware GuestInfo

This is the preferred route because you are using static IPs. If you boot with no DHCP and no guestinfo config, the VM has no useful network identity yet, which is a neat way to waste an evening.

Set vSphere/govc environment variables:

```bash
export GOVC_URL="https://your-vcenter-fqdn-or-ip"
export GOVC_USERNAME="administrator@vsphere.local"
export GOVC_PASSWORD="your-password"
export GOVC_INSECURE=true
export GOVC_DATACENTER="your-datacenter"
export GOVC_DATASTORE="your-datastore"
export GOVC_NETWORK="PG-K8S-MGMT-NODES"
```

The VMware docs show using `guestinfo.talos.config=$(cat config.yaml | base64)` and `disk.enableUUID=1` with `govc vm.change`. ([Sidero Documentation][3])

Apply guestinfo to each VM:

```bash
govc vm.change \
  -e "guestinfo.talos.config=$(base64 -i talos/mgmt/generated/talos-mgmt-cp-01.yaml)" \
  -e "disk.enableUUID=1" \
  -vm talos-mgmt-cp-01

govc vm.change \
  -e "guestinfo.talos.config=$(base64 -i talos/mgmt/generated/talos-mgmt-cp-02.yaml)" \
  -e "disk.enableUUID=1" \
  -vm talos-mgmt-cp-02

govc vm.change \
  -e "guestinfo.talos.config=$(base64 -i talos/mgmt/generated/talos-mgmt-cp-03.yaml)" \
  -e "disk.enableUUID=1" \
  -vm talos-mgmt-cp-03

govc vm.change \
  -e "guestinfo.talos.config=$(base64 -i talos/mgmt/generated/talos-mgmt-wk-01.yaml)" \
  -e "disk.enableUUID=1" \
  -vm talos-mgmt-wk-01

govc vm.change \
  -e "guestinfo.talos.config=$(base64 -i talos/mgmt/generated/talos-mgmt-wk-02.yaml)" \
  -e "disk.enableUUID=1" \
  -vm talos-mgmt-wk-02

govc vm.change \
  -e "guestinfo.talos.config=$(base64 -i talos/mgmt/generated/talos-mgmt-wk-03.yaml)" \
  -e "disk.enableUUID=1" \
  -vm talos-mgmt-wk-03
```

If your version of `base64` wraps output, use:

```bash
base64 -i file.yaml | tr -d '\n'
```

Then put that into the `guestinfo.talos.config` value.

---

# 11. Power on the control planes first

Power on only the control planes:

```bash
govc vm.power -on talos-mgmt-cp-01
govc vm.power -on talos-mgmt-cp-02
govc vm.power -on talos-mgmt-cp-03
```

Wait until they respond:

```bash
ping 10.110.0.11
ping 10.110.0.12
ping 10.110.0.13
```

Set Talos endpoints:

```bash
export TALOSCONFIG="$PWD/talos/mgmt/generated/talosconfig"

talosctl config endpoint 10.110.0.11 10.110.0.12 10.110.0.13
talosctl config node 10.110.0.11
```

Check basic Talos access:

```bash
talosctl -n 10.110.0.11 version
talosctl -n 10.110.0.12 version
talosctl -n 10.110.0.13 version
```

Expected:

```text
Client version shown
Server version shown for each node
```

If server version does not show, network or config application is broken. Do not bootstrap yet.

---

# 12. Bootstrap etcd from only one control plane

Pick `talos-mgmt-cp-01` as the bootstrap node.

```bash
talosctl -n 10.110.0.11 bootstrap
```

Talos control planes initially wait to join etcd. The bootstrap command is run against one selected control plane so it initializes the etcd cluster; other control planes join after Kubernetes comes up. Do not run bootstrap against multiple nodes unless your hobby is data corruption anxiety. ([Sidero Documentation][8])

Watch health:

```bash
talosctl -n 10.110.0.11 health
```

Check etcd members:

```bash
talosctl -n 10.110.0.11 etcd members
```

Expected eventually:

```text
talos-mgmt-cp-01
talos-mgmt-cp-02
talos-mgmt-cp-03
```

If only one member appears for a long time, the other control planes are not joining. Usual causes:

```text
- wrong static IP
- DNS/NTP problem
- machine config mismatch
- control plane nodes cannot reach each other
- duplicate hostname
- wrong cluster secrets
- firewall between nodes
```

---

# 13. Retrieve kubeconfig

Retrieve kubeconfig from one control plane:

```bash
talosctl -n 10.110.0.11 kubeconfig talos/mgmt/generated/mgmt.kubeconfig
export KUBECONFIG="$PWD/talos/mgmt/generated/mgmt.kubeconfig"
```

Talos docs show retrieving Kubernetes access with `talosctl kubeconfig` from a control plane node. ([Sidero Documentation][9])

Test API access:

```bash
kubectl get nodes
```

At this point, nodes may not be `Ready` because Cilium is not installed yet. That is expected.

You may see:

```text
NotReady
```

That is fine **only before CNI installation**. If you still see it after Cilium is healthy, something is broken.

---

# 14. Install Cilium

Add Helm repo:

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update
```

Install Cilium:

```bash
helm install cilium cilium/cilium \
  --version 1.19.4 \
  --namespace kube-system \
  --set ipam.mode=kubernetes \
  --set kubeProxyReplacement=false \
  --set securityContext.capabilities.ciliumAgent="{CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID}" \
  --set securityContext.capabilities.cleanCiliumState="{NET_ADMIN,SYS_ADMIN,SYS_RESOURCE}"
```

The Sidero Cilium guide says Talos should use Cilium with IPAM mode set to Kubernetes, and because Talos does not allow Kubernetes workloads to load kernel modules, the `SYS_MODULE` capability needs to be dropped from Cilium’s default values. ([Sidero Documentation][4])

If the Helm command fails because the chart changed, do not freestyle. Use the current Talos-specific Cilium values from Sidero’s Cilium guide for the Talos version you pinned. This is one of those places where “close enough” is not actually close enough.

Watch pods:

```bash
kubectl -n kube-system get pods -w
```

Expected:

```text
cilium-* Running
cilium-operator-* Running
coredns-* Running
```

Check Cilium status if you installed the CLI:

```bash
cilium status
```

Or plain Kubernetes:

```bash
kubectl -n kube-system get ds cilium
kubectl -n kube-system get deploy cilium-operator
```

---

# 15. Power on workers

Once control planes are bootstrapped and Cilium is installed, power on workers:

```bash
govc vm.power -on talos-mgmt-wk-01
govc vm.power -on talos-mgmt-wk-02
govc vm.power -on talos-mgmt-wk-03
```

Wait for pings:

```bash
ping 10.110.0.21
ping 10.110.0.22
ping 10.110.0.23
```

Check Talos access:

```bash
talosctl -n 10.110.0.21 version
talosctl -n 10.110.0.22 version
talosctl -n 10.110.0.23 version
```

Watch nodes:

```bash
kubectl get nodes -o wide -w
```

Expected final state:

```text
talos-mgmt-cp-01   Ready   control-plane
talos-mgmt-cp-02   Ready   control-plane
talos-mgmt-cp-03   Ready   control-plane
talos-mgmt-wk-01   Ready
talos-mgmt-wk-02   Ready
talos-mgmt-wk-03   Ready
```

---

# 16. Label workers

Talos/Kubernetes will label control planes automatically, but workers may not have your desired platform labels. Add clean labels:

```bash
kubectl label node talos-mgmt-wk-01 node-role.kubernetes.io/worker=
kubectl label node talos-mgmt-wk-02 node-role.kubernetes.io/worker=
kubectl label node talos-mgmt-wk-03 node-role.kubernetes.io/worker=
```

Add topology labels:

```bash
kubectl label node talos-mgmt-cp-01 topology.kubernetes.io/zone=mgmt-a
kubectl label node talos-mgmt-wk-01 topology.kubernetes.io/zone=mgmt-a

kubectl label node talos-mgmt-cp-02 topology.kubernetes.io/zone=mgmt-b
kubectl label node talos-mgmt-wk-02 topology.kubernetes.io/zone=mgmt-b

kubectl label node talos-mgmt-cp-03 topology.kubernetes.io/zone=mgmt-c
kubectl label node talos-mgmt-wk-03 topology.kubernetes.io/zone=mgmt-c
```

Add platform labels:

```bash
kubectl label node talos-mgmt-cp-01 platform.eramirez.dev/cluster=mgmt platform.eramirez.dev/role=control-plane
kubectl label node talos-mgmt-cp-02 platform.eramirez.dev/cluster=mgmt platform.eramirez.dev/role=control-plane
kubectl label node talos-mgmt-cp-03 platform.eramirez.dev/cluster=mgmt platform.eramirez.dev/role=control-plane

kubectl label node talos-mgmt-wk-01 platform.eramirez.dev/cluster=mgmt platform.eramirez.dev/role=worker
kubectl label node talos-mgmt-wk-02 platform.eramirez.dev/cluster=mgmt platform.eramirez.dev/role=worker
kubectl label node talos-mgmt-wk-03 platform.eramirez.dev/cluster=mgmt platform.eramirez.dev/role=worker
```

Verify:

```bash
kubectl get nodes --show-labels
```

---

# 17. Validate cluster health

Run:

```bash
talosctl -n 10.110.0.11 health
```

Check services:

```bash
talosctl -n 10.110.0.11 service
talosctl -n 10.110.0.12 service
talosctl -n 10.110.0.13 service
```

Check members:

```bash
talosctl -n 10.110.0.11 get members
```

Check Kubernetes:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get componentstatuses
```

`componentstatuses` is old and may be incomplete, so do not obsess over it. Use actual pod health, API behavior, and Talos health.

Better checks:

```bash
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/livez?verbose'
```

Expected:

```text
readyz passes
livez passes
```

---

# 18. Deploy a tiny test workload

Create namespace:

```bash
kubectl create namespace smoke-test
```

Deploy nginx:

```bash
kubectl -n smoke-test create deployment nginx --image=nginx:stable-alpine --replicas=3
```

Expose internally:

```bash
kubectl -n smoke-test expose deployment nginx --port=80 --target-port=80
```

Check pods:

```bash
kubectl -n smoke-test get pods -o wide
```

Run curl test:

```bash
kubectl -n smoke-test run curl \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

After it starts:

```bash
kubectl -n smoke-test exec curl -- curl -I http://nginx
```

Expected:

```text
HTTP/1.1 200 OK
```

If DNS fails:

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system logs deploy/coredns
```

If pod-to-pod networking fails:

```bash
kubectl -n kube-system get pods -l k8s-app=cilium
kubectl -n kube-system logs ds/cilium
```

---

# 19. Validate scheduling and anti-affinity basics

Check pod spread:

```bash
kubectl -n smoke-test get pods -o wide
```

You want replicas landing across multiple workers. Kubernetes may not perfectly spread without topology constraints, so add a real test deployment later. For Phase 1, just confirm pods run on workers and networking works.

Create a better spread test:

```bash
cat > /tmp/nginx-spread.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-spread
  namespace: smoke-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-spread
  template:
    metadata:
      labels:
        app: nginx-spread
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: nginx-spread
      containers:
        - name: nginx
          image: nginx:stable-alpine
          ports:
            - containerPort: 80
EOF

kubectl apply -f /tmp/nginx-spread.yaml
kubectl -n smoke-test get pods -o wide
```

Expected:

```text
one pod per mgmt zone if capacity allows
```

---

# 20. Validate API VIP

Check DNS:

```bash
dig api.mgmt.k8s.home.eramirez.dev
```

Expected:

```text
10.110.0.10
```

Test Kubernetes API through VIP:

```bash
kubectl --kubeconfig talos/mgmt/generated/mgmt.kubeconfig get nodes
```

If your kubeconfig uses the DNS endpoint, this should hit the VIP.

Also test direct control plane access:

```bash
talosctl -n 10.110.0.11 version
talosctl -n 10.110.0.12 version
talosctl -n 10.110.0.13 version
```

Do **not** set your Talos management endpoint to the VIP. Talos explicitly warns against using the VIP as the `talosconfig` endpoint because the VIP depends on etcd and Kubernetes health, which makes it bad for recovery scenarios. ([Sidero Documentation][10])

Correct pattern:

```text
kubectl -> API VIP / DNS
talosctl -> direct node IPs
```

---

# 21. Phase 1 failure tests

Do not skip these. A cluster that has not been failure-tested is just a cluster making promises.

## Test 1: reboot one worker

Pick worker 1:

```bash
talosctl -n 10.110.0.21 reboot
```

Watch:

```bash
kubectl get nodes -w
kubectl -n smoke-test get pods -o wide -w
```

Expected:

```text
worker becomes NotReady temporarily
worker returns Ready
test workload remains available or reschedules depending on pod placement
```

## Test 2: reboot one control plane

Pick control plane 2:

```bash
talosctl -n 10.110.0.12 reboot
```

Watch:

```bash
kubectl get nodes -w
talosctl -n 10.110.0.11 etcd members
```

Expected:

```text
Kubernetes API remains reachable
etcd remains healthy with 2 members available
node returns Ready
```

## Test 3: power off one ESXi host

Only do this after Tests 1 and 2 pass.

Power off or maintenance-mode `esxi-01`, which should take down:

```text
talos-mgmt-cp-01
talos-mgmt-wk-01
```

Expected:

```text
2 control planes remain
etcd quorum survives
Kubernetes API remains reachable
workloads on worker 1 reschedule if replicas and capacity allow
```

This is the actual proof that your placement story is real. Without this test, your HA design is just a nice diagram. Diagrams are where bad infrastructure goes to look innocent.

## Test 4: API VIP failover

After one control plane is down:

```bash
kubectl get nodes
curl -k https://api.mgmt.k8s.home.eramirez.dev:6443/readyz
```

Expected:

```text
Kubernetes API still responds
```

## Test 5: restore the failed host

Bring the ESXi host or VM back.

Then check:

```bash
kubectl get nodes -o wide
talosctl -n 10.110.0.11 etcd members
kubectl get pods -A
```

Expected:

```text
all six nodes Ready
all three etcd members healthy
no kube-system crash loops
```

---

# 22. Troubleshooting map

## Problem: VM boots but no IP

Likely causes:

```text
- GuestInfo config not passed correctly
- base64 wrapped incorrectly
- wrong port group
- VLAN 110 missing on ESXi host uplink
- static config malformed
- wrong NIC selector
```

Checks:

```bash
govc vm.info talos-mgmt-cp-01
govc vm.option.info -vm talos-mgmt-cp-01
```

Open VM console. If Talos is waiting in maintenance mode with no config, guestinfo probably failed.

## Problem: Talos API unreachable

Checks:

```bash
ping 10.110.0.11
nc -vz 10.110.0.11 50000
talosctl -n 10.110.0.11 version
```

Likely causes:

```text
- firewall blocking TCP 50000
- VM has wrong IP
- node did not receive config
- admin workstation cannot route to VLAN 110
```

## Problem: etcd does not form

Checks:

```bash
talosctl -n 10.110.0.11 logs etcd
talosctl -n 10.110.0.12 logs etcd
talosctl -n 10.110.0.13 logs etcd
```

Likely causes:

```text
- duplicate hostname
- different cluster secrets
- one CP has wrong IP
- control planes cannot reach each other
- time/NTP problem
```

## Problem: Kubernetes API works but nodes are NotReady

Before Cilium:

```text
Expected
```

After Cilium:

```text
Problem
```

Checks:

```bash
kubectl -n kube-system get pods
kubectl -n kube-system logs ds/cilium
kubectl -n kube-system get pods -l k8s-app=kube-dns
```

Likely causes:

```text
- Cilium install failed
- wrong Cilium values for Talos
- pod CIDR mismatch
- kube-proxy/Cilium mode mismatch
```

## Problem: CoreDNS crash looping

Checks:

```bash
kubectl -n kube-system logs deploy/coredns
kubectl -n kube-system describe pod -l k8s-app=kube-dns
```

Likely causes:

```text
- CNI not healthy
- cluster DNS service unreachable
- CoreDNS cannot reach upstream DNS
```

---

# 23. Documentation to create during Phase 1

Create:

```bash
cat > docs/runbooks/phase-1-mgmt-bootstrap.md <<'EOF'
# Phase 1: mgmt Talos Cluster Bootstrap

## Cluster
mgmt

## Endpoint
https://api.mgmt.k8s.home.eramirez.dev:6443

## API VIP
10.110.0.10

## Nodes
| Node | Role | IP | ESXi Host |
|---|---|---|---|
| talos-mgmt-cp-01 | control-plane | 10.110.0.11 | esxi-01 |
| talos-mgmt-cp-02 | control-plane | 10.110.0.12 | esxi-02 |
| talos-mgmt-cp-03 | control-plane | 10.110.0.13 | esxi-03 |
| talos-mgmt-wk-01 | worker | 10.110.0.21 | esxi-01 |
| talos-mgmt-wk-02 | worker | 10.110.0.22 | esxi-02 |
| talos-mgmt-wk-03 | worker | 10.110.0.23 | esxi-03 |

## Bootstrap node
talos-mgmt-cp-01 / 10.110.0.11

## CNI
Cilium with kube-proxy enabled.

## Validation
- talosctl health passes
- kubectl get nodes shows all nodes Ready
- Cilium pods Running
- CoreDNS Running
- nginx smoke test passes
- one worker reboot tested
- one control plane reboot tested
- one ESXi host failure tested
EOF
```

Also document every deviation. If you change a subnet, VM size, DNS server, datastore, or Talos version, write it down. Infrastructure not documented during build becomes mystery infrastructure later. Mystery infrastructure is just unpaid consulting for your future self.

---

# 24. Phase 1 acceptance criteria

Phase 1 is complete only when all of this is true:

```text
[ ] All 6 mgmt Talos VMs exist
[ ] Each VM is on the correct ESXi host
[ ] Each VM has the correct static IP
[ ] Talos API works on all 6 nodes
[ ] etcd has 3 healthy members
[ ] Kubernetes API works through api.mgmt.k8s.home.eramirez.dev
[ ] Kubernetes API works through 10.110.0.10
[ ] All nodes show Ready
[ ] Cilium is Running
[ ] CoreDNS is Running
[ ] Smoke test deployment works
[ ] Pod-to-service DNS works
[ ] Worker reboot test passed
[ ] Control plane reboot test passed
[ ] One-host failure test passed
[ ] Bootstrap runbook exists
[ ] Generated secrets/configs are not committed in plaintext
```

If any of these are false, Phase 1 is not done. Not “basically done.” Not “good enough.” Just not done.

---

# 25. What not to do in Phase 1

Do not install:

```text
ArgoCD
Prometheus
Grafana
Loki
Harbor
Vault
Jenkins
Backstage
Longhorn
vSphere CSI
MetalLB
ingress-nginx
cert-manager
external-secrets
service mesh
```

The only exception would be if Cilium itself needs a patch or config fix. Everything else waits.

This phase is about proving:

```text
Talos works.
The mgmt cluster is HA.
The network works.
The CNI works.
The API VIP works.
A host failure does not kill the cluster.
```

That is the foundation. Everything else depends on it.

---

# Phase 1 final deliverable

At the end, you should be able to say:

```text
The mgmt Talos cluster is running on three ESXi hosts with three control plane nodes and three workers. The Kubernetes API is available through the Talos VIP at 10.110.0.10. etcd survives one control plane failure. Workloads run on workers. Cilium is healthy. The cluster passed worker reboot, control plane reboot, and one-host failure tests.
```

That is a real milestone. Not glamorous, but real. Glamour comes later, right after the YAML stops biting.

[1]: https://docs.siderolabs.com/talos/v1.12/networking/advanced/vip?utm_source=chatgpt.com "Virtual (shared) IP - Sidero Documentation"
[2]: https://github.com/siderolabs/talos/releases?utm_source=chatgpt.com "Releases · siderolabs/talos"
[3]: https://docs.siderolabs.com/talos/v1.8/platform-specific-installations/virtualized-platforms/vmware "VMware - Sidero Documentation"
[4]: https://docs.siderolabs.com/kubernetes-guides/cni/deploying-cilium?utm_source=chatgpt.com "Deploy Cilium CNI - Sidero Documentation"
[5]: https://docs.siderolabs.com/talos/v1.10/configure-your-talos-cluster/system-configuration/patching?utm_source=chatgpt.com "Configuration Patches - Sidero Documentation"
[6]: https://docs.siderolabs.com/talos/v1.9/networking/advanced-networking?utm_source=chatgpt.com "Advanced Networking - Sidero Documentation"
[7]: https://docs.siderolabs.com/talos/v1.9/networking/predictable-interface-names?utm_source=chatgpt.com "Predictable Interface Names - Sidero Documentation"
[8]: https://docs.siderolabs.com/talos/v1.11/reference/cli?utm_source=chatgpt.com "talosctl - Sidero Documentation"
[9]: https://docs.siderolabs.com/talos/v1.11/getting-started/prodnotes?utm_source=chatgpt.com "Production Clusters - Sidero Documentation"
[10]: https://docs.siderolabs.com/talos/v1.9/networking/vip?utm_source=chatgpt.com "Virtual (shared) IP - Sidero Documentation"
