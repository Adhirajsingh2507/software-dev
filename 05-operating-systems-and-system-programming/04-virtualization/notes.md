# 05.04 — Virtualization

> **Domain:** [05 — Operating Systems and System Programming](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 🔗 Certification-track depth (Fundamentals → Network+ → CCNA → CCNP → CCIE, with CML/GNS3 labs): [ccnp enterprise networking](../../../ccnp%20enterprise%20networking/README.md)

## Learning objectives
- Explain how VMs and containers isolate workloads and what each costs.

## Topic map

| Topic | What you must understand |
|---|---|
| **Hypervisors** | Type 1 (bare metal: KVM, ESXi, Xen) vs Type 2 (hosted: VirtualBox, VMware Workstation). |
| **Virtual Machines** | Full guest OS, virtual hardware, snapshots, live migration. |
| **Hardware Virtualization** | Intel VT-x / AMD-V, nested page tables, paravirtualised drivers (virtio). |
| **Containers vs VMs** | Shared kernel + namespaces + cgroups vs separate kernels; density vs isolation; gVisor and Firecracker as middle grounds. |
| **Virtual Networking** | Bridges, veth pairs, TAP devices, NAT, VLAN tagging, Open vSwitch — also how GNS3/CML labs connect. |

## Practice
- Create network and PID namespaces by hand with `unshare` and `ip netns`; connect two namespaces with a veth pair.
- Run a KVM VM with virtio and compare its disk throughput with emulated IDE.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why does a container start in milliseconds and a VM in seconds?
2. Which Linux features make a container a container?
3. How do two network namespaces talk to each other?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Hypervisors** — I can explain it from first principles and apply it.
- [ ] **Virtual Machines** — I can explain it from first principles and apply it.
- [ ] **Hardware Virtualization** — I can explain it from first principles and apply it.
- [ ] **Containers vs VMs** — I can explain it from first principles and apply it.
- [ ] **Virtual Networking** — I can explain it from first principles and apply it.
