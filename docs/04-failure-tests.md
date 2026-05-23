# Failure Tests

Run these against the mgmt cluster before declaring Phase 1 done. Re-run
against east and west when each comes online.

## Test 1: reboot one worker

Action: `talosctl reboot` a single worker node.

Expected: workloads on that worker reschedule onto remaining workers or
remain available. Node returns to `Ready` after reboot.

## Test 2: reboot one control plane

Action: `talosctl reboot` a single control plane node.

Expected: Kubernetes API remains available through the VIP. etcd retains
quorum (two of three members healthy). Node rejoins etcd cleanly.

## Test 3: power off one ESXi host

Action: hard power-off one ESXi host (e.g. `esxi-02`).

Expected: etcd quorum holds with two control planes still online. API VIP
fails over to a surviving control plane. The lost worker's pods are
rescheduled. Other clusters are unaffected.

## Test 4: DNS failure

Action: block DNS resolution from the node VLAN (firewall rule or stop the
resolver).

Expected: existing workloads keep running on cached resolution; new
external lookups fail visibly. No silent degradation. Restore and verify
recovery.

## Test 5: storage failure simulation

Action: detach or block the datastore backing a PVC.

Expected: pods using the affected PVC fail clearly (CrashLoopBackOff or
volume mount errors). Unrelated workloads continue. No cluster-wide
cascading failure.
