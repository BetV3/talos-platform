# Bootstrap Runbook

Skeleton only. Phase 1 fills in the commands.

## 1. Deploy VMs

Clone `talos-template-vmware` into the eighteen VMs per
`docs/02-vsphere-placement.md`. Use OpenTofu/Terraform under
`terraform/vsphere/`; govc is acceptable for the first manual proof.

## 2. Apply Talos configs

Generate machine configs with `talosctl gen config` into
`talos/<cluster>/generated/`. Per-node patches live in
`talos/<cluster>/patches/`. Apply with `talosctl apply-config --insecure`
to each node on its node IP.

## 3. Bootstrap first control plane

Run `talosctl bootstrap` against `talos-<cluster>-cp-01` once and only
once. This initializes etcd.

## 4. Retrieve kubeconfig

`talosctl kubeconfig` against any control plane node. Store under
`talos/<cluster>/secrets/` (gitignored).

## 5. Validate nodes

- `kubectl get nodes` shows three control planes + three workers `Ready`
- `talosctl health` is green
- API VIP responds and matches DNS

## 6. Install CNI

Cilium via Helm. Pod CIDR and service CIDR per `docs/01-ip-plan.md`.

## 7. Install ArgoCD

Only in the mgmt cluster. From here on, all subsequent platform
components are deployed through ArgoCD.
