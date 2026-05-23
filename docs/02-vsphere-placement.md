# vSphere Placement

One control plane VM and one worker VM per ESXi host within a cluster.
This guarantees that any single ESXi host failure removes at most one
control plane and one worker from a cluster, so etcd quorum survives.

## Host-to-VM mapping

| Cluster | ESXi host | Control plane VM    | Worker VM            |
| ------- | --------- | ------------------- | -------------------- |
| mgmt    | esxi-01   | talos-mgmt-cp-01    | talos-mgmt-wk-01     |
| mgmt    | esxi-02   | talos-mgmt-cp-02    | talos-mgmt-wk-02     |
| mgmt    | esxi-03   | talos-mgmt-cp-03    | talos-mgmt-wk-03     |
| east    | esxi-04   | talos-east-cp-01    | talos-east-wk-01     |
| east    | esxi-05   | talos-east-cp-02    | talos-east-wk-02     |
| east    | esxi-06   | talos-east-cp-03    | talos-east-wk-03     |
| west    | esxi-07   | talos-west-cp-01    | talos-west-wk-01     |
| west    | esxi-08   | talos-west-cp-02    | talos-west-wk-02     |
| west    | esxi-09   | talos-west-cp-03    | talos-west-wk-03     |

## VM folder layout

```
/vm/Homelab/Kubernetes/Talos/mgmt
/vm/Homelab/Kubernetes/Talos/east
/vm/Homelab/Kubernetes/Talos/west
```

## vSphere tags

| Category      | Values                            |
| ------------- | --------------------------------- |
| managed-by    | terraform                         |
| os            | talos                             |
| cluster       | mgmt, east, west                  |
| role          | control-plane, worker             |
| environment   | homelab-platform                  |
| criticality   | platform, workload                |

## DRS anti-affinity rules

**Rule 1 — Control plane spread (per cluster).** The three control plane VMs
within a cluster must run on separate ESXi hosts:

- talos-mgmt-cp-01 / -02 / -03 separated
- talos-east-cp-01 / -02 / -03 separated
- talos-west-cp-01 / -02 / -03 separated

**Rule 2 — Worker spread (per cluster).** The three worker VMs within a
cluster should run on separate ESXi hosts:

- talos-mgmt-wk-01 / -02 / -03 separated
- talos-east-wk-01 / -02 / -03 separated
- talos-west-wk-01 / -02 / -03 separated

**Rule 3 — Pairing preference.** Each ESXi host hosts one CP and one worker
from its cluster. Not strictly required forever; it keeps the initial
mental model trivial.

## VM template baseline

Build one base template: `talos-template-vmware`. Clone it to produce the
eighteen VMs. No manual snowflake VMs.

| Setting              | Value                  |
| -------------------- | ---------------------- |
| Firmware             | EFI                    |
| NIC                  | vmxnet3                |
| SCSI controller      | VMware Paravirtual     |
| `disk.enableUUID`    | TRUE                   |
| Guest OS             | Other Linux 64-bit     |
| Secure Boot          | off (initially)        |
| CPU hot add          | optional               |
| Memory hot add       | optional               |

`disk.enableUUID=1` is required for the vSphere CSI driver to identify
disks reliably. Talos passes machine config via VMware guestinfo.

## VM sizing (frozen)

Control planes (all clusters):

| Resource | Value     |
| -------- | --------- |
| vCPU     | 2         |
| RAM      | 4 GB      |
| Disk     | 50 GB     |
| NIC      | 1× vmxnet3|

mgmt workers:

| Resource | Value     |
| -------- | --------- |
| vCPU     | 8         |
| RAM      | 32 GB     |
| Disk     | 200 GB    |
| NIC      | 1× vmxnet3|

east / west workers:

| Resource | Value     |
| -------- | --------- |
| vCPU     | 6         |
| RAM      | 24 GB     |
| Disk     | 150 GB    |
| NIC      | 1× vmxnet3|

## Topology zones

Zone labels mirror the host slot within the cluster, so each cluster has
three failure domains (`-a`, `-b`, `-c`) for workload spread.

| Cluster | Zone     | VMs                                       |
| ------- | -------- | ----------------------------------------- |
| mgmt    | mgmt-a   | talos-mgmt-cp-01, talos-mgmt-wk-01        |
| mgmt    | mgmt-b   | talos-mgmt-cp-02, talos-mgmt-wk-02        |
| mgmt    | mgmt-c   | talos-mgmt-cp-03, talos-mgmt-wk-03        |
| east    | east-a   | talos-east-cp-01, talos-east-wk-01        |
| east    | east-b   | talos-east-cp-02, talos-east-wk-02        |
| east    | east-c   | talos-east-cp-03, talos-east-wk-03        |
| west    | west-a   | talos-west-cp-01, talos-west-wk-01        |
| west    | west-b   | talos-west-cp-02, talos-west-wk-02        |
| west    | west-c   | talos-west-cp-03, talos-west-wk-03        |

## Capacity summary

| Cluster | Control plane total      | Worker total              | Cluster total              |
| ------- | ------------------------ | ------------------------- | -------------------------- |
| mgmt    | 6 vCPU / 12 GB           | 24 vCPU / 96 GB           | 30 vCPU / 108 GB           |
| east    | 6 vCPU / 12 GB           | 18 vCPU / 72 GB           | 24 vCPU / 84 GB            |
| west    | 6 vCPU / 12 GB           | 18 vCPU / 72 GB           | 24 vCPU / 84 GB            |
| Total   | 18 vCPU / 36 GB          | 60 vCPU / 240 GB          | **78 vCPU / 276 GB**       |

Per-host average: ~8–10 vCPU and ~28–36 GB RAM committed. RAM-constrained
hosts belong in east or west, not mgmt.
