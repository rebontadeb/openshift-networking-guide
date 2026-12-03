# OpenShift Networking: The Complete Guide for Traditional VM Admins

> **Audience:** infrastructure / virtualization admins who know plain Linux/KVM (libvirt, bridges, bonds, VLANs, iptables) plus hardware firewalls and load balancers, and now must run **OpenShift**.
> **Reference environment (used in every section):** a **3-node compact cluster** (control-plane + infra + worker roles on the same 3 nodes) **plus 2 dedicated worker nodes**.
> **Version note:** written for OpenShift 4.x with **OVN-Kubernetes** (the only supported default CNI in current releases). Features marked 🔖 are version-sensitive (UDN, AdminNetworkPolicy, BGP, Gateway API): check the docs for *your* OCP version.

## How each topic is written

| Block | Meaning |
|---|---|
| 🧒 **Layman** | Everyday analogy, no jargon |
| ⚙️ **How it works** | The real technical mechanism |
| 📊 **Diagram** | Mermaid picture |
| 🔁 **If you know...** | Mapping to traditional VM platform concepts (Linux/KVM, bridges, bonds, VLANs, firewalls) |
| 🏗️ **On our 5-node cluster** | What it means for compact-3 + 2 workers |
| 🧪 **Example / Gotcha** | YAML, `oc` commands, traps |

## Table of contents

- [0. Reference topology (used everywhere)](#0-reference-topology-used-everywhere) · [[#0. Reference topology (used everywhere)|Obsidian]]
- [1. The big picture - network layers](#1-the-big-picture---network-layers) · [[#1. The big picture - network layers|Obsidian]]
- [2. Linux networking building blocks](#2-linux-networking-building-blocks) · [[#2. Linux networking building blocks|Obsidian]]
- [3. Overlay vs underlay](#3-overlay-vs-underlay) · [[#3. Overlay vs underlay|Obsidian]]
- [4. CNI and OVN-Kubernetes architecture](#4-cni-and-ovn-kubernetes-architecture) · [[#4. CNI and OVN-Kubernetes architecture|Obsidian]]
- [5. The three CIDRs - machine, pod, service](#5-the-three-cidrs---machine-pod-service) · [[#5. The three CIDRs - machine, pod, service|Obsidian]]
- [6. Services - ClusterIP, NodePort, LoadBalancer and friends](#6-services---clusterip-nodeport-loadbalancer-and-friends) · [[#6. Services - ClusterIP, NodePort, LoadBalancer and friends|Obsidian]]
- [7. DNS](#7-dns) · [[#7. DNS|Obsidian]]
- [8. Ingress - Routes and the OpenShift Router](#8-ingress---routes-and-the-openshift-router) · [[#8. Ingress - Routes and the OpenShift Router|Obsidian]]
- [9. How a router works (three different "routers")](#9-how-a-router-works-three-different-routers) · [[#9. How a router works (three different "routers")|Obsidian]]
- [10. Load balancing - API VIP, WEB VIP, MetalLB](#10-load-balancing---api-vip-web-vip-metallb) · [[#10. Load balancing - API VIP, WEB VIP, MetalLB|Obsidian]]
- [11. Egress - EgressIP, EgressFirewall, EgressService, SNAT](#11-egress---egressip-egressfirewall-egressservice-snat) · [[#11. Egress - EgressIP, EgressFirewall, EgressService, SNAT|Obsidian]]
- [12. NetworkPolicy, AdminNetworkPolicy, MultiNetworkPolicy](#12-networkpolicy-adminnetworkpolicy-multinetworkpolicy) · [[#12. NetworkPolicy, AdminNetworkPolicy, MultiNetworkPolicy|Obsidian]]
- [13. Multus and NetworkAttachmentDefinition (NAD)](#13-multus-and-networkattachmentdefinition-nad) · [[#13. Multus and NetworkAttachmentDefinition (NAD)|Obsidian]]
- [14. NMState, NNCP, NNS, NNCE](#14-nmstate-nncp-nns-nnce) · [[#14. NMState, NNCP, NNS, NNCE|Obsidian]]
- [15. VLANs](#15-vlans) · [[#15. VLANs|Obsidian]]
- [16. User Defined Networks (UDN / CUDN)](#16-user-defined-networks-udn--cudn) · [[#16. User Defined Networks (UDN / CUDN)|Obsidian]]
- [17. OpenShift Virtualization networking (VMs)](#17-openshift-virtualization-networking-vms) · [[#17. OpenShift Virtualization networking (VMs)|Obsidian]]
- [18. SR-IOV, DPDK, host-device](#18-sr-iov-dpdk-host-device) · [[#18. SR-IOV, DPDK, host-device|Obsidian]]
- [19. hostNetwork, hostPort and node-level ports](#19-hostnetwork-hostport-and-node-level-ports) · [[#19. hostNetwork, hostPort and node-level ports|Obsidian]]
- [20. MTU and jumbo frames](#20-mtu-and-jumbo-frames) · [[#20. MTU and jumbo frames|Obsidian]]
- [21. IPv6 and dual-stack](#21-ipv6-and-dual-stack) · [[#21. IPv6 and dual-stack|Obsidian]]
- [22. DMZ vs MZ separation](#22-dmz-vs-mz-separation) · [[#22. DMZ vs MZ separation|Obsidian]]
- [23. Observability and troubleshooting](#23-observability-and-troubleshooting) · [[#23. Observability and troubleshooting|Obsidian]]
- [24. Day-0 / Day-1 / Day-2 networking](#24-day-0--day-1--day-2-networking) · [[#24. Day-0 / Day-1 / Day-2 networking|Obsidian]]
- [25. Concept map - Traditional VM platform ↔ OpenShift](#25-concept-map---traditional-vm-platform--openshift) · [[#25. Concept map - Traditional VM platform ↔ OpenShift|Obsidian]]
- [26. Did you miss these? Extra concepts checklist](#26-did-you-miss-these-extra-concepts-checklist) · [[#26. Did you miss these? Extra concepts checklist|Obsidian]]
- [27. Glossary and oc cheat sheet](#27-glossary-and-oc-cheat-sheet) · [[#27. Glossary and oc cheat sheet|Obsidian]]

---

## 0. Reference topology (used everywhere)

```mermaid
flowchart TB
  subgraph EXT["Outside world"]
    USER["Users / Internet"]
    CORP["Corporate LAN / DC services"]
  end
  FW["External Firewall / Core Router"]
  SW["Top-of-rack switches (trunk ports, LACP)"]
  USER --> FW
  CORP --> FW
  FW --> SW
  subgraph CLUSTER["OpenShift cluster"]
    subgraph COMPACT["Compact 3 = control-plane + infra + worker"]
      N1["node1<br/>master+infra+worker"]
      N2["node2<br/>master+infra+worker"]
      N3["node3<br/>master+infra+worker"]
    end
    W1["worker1<br/>(DMZ pool)"]
    W2["worker2<br/>(DMZ pool)"]
  end
  SW --- N1 & N2 & N3 & W1 & W2
  VIPAPI(["API VIP 10.10.0.5"]) -.keepalived.- N1
  VIPING(["WEB VIP 10.10.0.6"]) -.keepalived.- N2
```

**Sample IP plan (only for explanations, change to your own):**

| Network | CIDR / VLAN | Purpose |
|---|---|---|
| Machine (node) network | `10.10.0.0/24`, VLAN 100 (native or tagged on bond0) | Node IPs, API VIP `10.10.0.5`, WEB VIP `10.10.0.6` |
| Pod network (cluster network) | `10.128.0.0/14`, hostPrefix `/23` | Pod IPs; each node gets a `/23` slice (default) |
| Service network | `172.30.0.0/16` | ClusterIP virtual IPs |
| Join / transit (OVN internal) | `100.64.0.0/16`, `100.88.0.0/16` | OVN internal plumbing, never routed outside |
| Masquerade (OVN internal) | `169.254.169.0/29` (v4) | Host-to-OVN service traffic |
| DMZ VLAN | `192.168.50.0/24`, VLAN 50 | Secondary network for DMZ workloads/VMs |
| MZ (internal) VLAN | `192.168.60.0/24`, VLAN 60 | Secondary network for internal workloads/VMs |
| Storage VLAN | `192.168.70.0/24`, VLAN 70 | Storage/CSI/backup |

**Node roles:**
- `node1-3`: control-plane (etcd, API server, schedulers) **and** infra (router, monitoring, registry) **and** worker. Because it is a compact cluster, masters are schedulable. Treat them as a precious shared resource.
- `worker1-2`: pure workers. Natural place for DMZ-labelled/tainted workloads, or for noisy applications to keep them away from etcd.

🔁 **If you know traditional virtualization:** node1-3 are like a "management cluster that also hosts workloads"; worker1-2 are the "compute hosts".

---

## 1. The big picture - network layers

🧒 **Layman:** Think of a company campus.
- The **roads between buildings** = the physical network (switches, VLANs).
- The **internal corridors and lifts inside each building** = the pod network (OVN overlay).
- The **reception desk with a fixed phone number** that forwards to whoever is on duty = a Service.
- The **main gate with a security guard routing visitors by the name on the badge** = the Router / Ingress.
- The **rules about who can enter which room** = NetworkPolicy.
- The **private side-door to a special wing** = a secondary network (Multus / NAD / UDN localnet).

⚙️ **Layers in OpenShift:**

| # | Layer | Component |
|---|---|---|
| 1 | Physical / host | NICs, bonds, VLANs, bridges (configured by **NMState / NNCP**) |
| 2 | Node (machine) network | Node IPs, API/WEB VIPs |
| 3 | Cluster (pod) network | **OVN-Kubernetes** default network (Geneve overlay) |
| 4 | Service network | ClusterIP, load-balancing inside OVN |
| 5 | Name resolution | CoreDNS (`dns-default`), external DNS |
| 6 | North-south in | Router (HAProxy), LoadBalancer Services, MetalLB, Gateway API |
| 7 | North-south out | EgressIP, EgressFirewall, SNAT |
| 8 | Security | NetworkPolicy, ANP/BANP, MultiNetworkPolicy, IPsec |
| 9 | Secondary / VM networks | Multus, NAD, UDN/CUDN, SR-IOV, localnet |

```mermaid
flowchart LR
  A[Physical NIC / Bond / VLAN] --> B[Node network]
  B --> C["OVS bridges br-ex / br-int"]
  C --> D["Pod network (Geneve overlay)"]
  D --> E["Service VIPs (ClusterIP)"]
  E --> F["Router / LB / Gateway"]
  C --> G["Secondary nets (NAD / UDN localnet)"]
```

🔁 **If you know...**
- **Traditional KVM host:** physical NIC → bond → Linux bridge (`br0`) → VM tap/vNIC. In OpenShift: NIC → Linux bond/VLAN → OVS bridge → pod/VM interface. Same idea, but built declaratively through YAML.

🏗️ **5-node cluster:** every node runs the same networking agents (`ovnkube-node`, OVS, Multus, CoreDNS node-resolver). The three compact nodes additionally host the OVN **control** plane (NB/SB DBs) and the router pods (infra role).

---

## 2. Linux networking building blocks

🧒 **Layman:** OpenShift networking is built from Lego bricks that Linux has had for years. Learn the bricks and nothing is magic.

| Brick | One-line meaning | Traditional analog |
|---|---|---|
| **NIC (eno1, ens3f0)** | Physical port | physical NIC (eth0) |
| **Bond (bond0)** | Several NICs as one (LACP/active-backup) | NIC teaming / uplink LAG |
| **VLAN interface (bond0.50)** | Tagged sub-interface | VLAN sub-interface (eth0.50) |
| **Linux bridge (br0)** | Software L2 switch | Linux bridge / bridge-utils |
| **Open vSwitch (OVS)** | Smarter software switch (flows, tunnels) | Open vSwitch on KVM |
| **veth pair** | Virtual cable, one end in pod, one on host | tap device ↔ bridge port |
| **Network namespace (netns)** | Private network stack per pod | Per-VM network stack |
| **Geneve / VXLAN** | Encapsulation tunnel protocols | Hand-built VXLAN/GRE tunnels |
| **iptables / nftables / OVS flows** | Packet filtering and NAT rules | iptables / nftables / firewalld |

```mermaid
flowchart LR
  subgraph Node
    subgraph PodNS["Pod netns"]
      ETH0["eth0"]
    end
    VETH["veth (host side)"]
    BRINT["OVS br-int"]
    BREX["OVS br-ex"]
    BOND["bond0"]
    NIC1["eno1"]
    NIC2["eno2"]
  end
  ETH0 --- VETH --- BRINT --- BREX --- BOND
  BOND --- NIC1
  BOND --- NIC2
  NIC1 & NIC2 --> TOR["Switch (LACP)"]
```

🏗️ **5-node cluster:** recommend an identical NIC layout on all 5 nodes (e.g. `bond0` of 2×10/25G). Identical layout means one NNCP can target all nodes. Different hardware = separate NNCPs with node selectors.

🧪 **Gotcha:** On OpenShift the *machine IP* normally moves from `bond0` onto the OVS bridge `br-ex` after install. `ip a` on the host shows the IP on `br-ex`, not on the NIC. Do not panic and do not "fix" it.

---

## 3. Overlay vs underlay

🧒 **Layman:** The **underlay** is the real road network. The **overlay** is a convoy of sealed postal vans driving on that road: each van (outer packet) carries a smaller sealed envelope (the pod's real packet). The road does not need to know addresses inside the envelope, only where the van goes (node to node).

⚙️ **How it works:**
- **Underlay** = the physical/VLAN network that connects nodes (machine network). It only needs to carry node-IP-to-node-IP traffic.
- **Overlay** = logical pod network built on top. OVN-Kubernetes uses **Geneve** (UDP 6081) tunnels between nodes. Pod packet gets wrapped: `[outer Ethernet|outer IP node-A→node-B|UDP 6081|Geneve header|inner pod packet]`.
- Overhead ≈ 100 bytes, so pod MTU is smaller than node MTU (see [MTU](#20-mtu-and-jumbo-frames)).
- **Why overlays:** pods get routable-inside-cluster IPs without asking the network team for VLANs/subnets per app, and networks scale independently of the physical fabric.
- **Underlay-style (no encapsulation) in OpenShift** means giving pods/VMs a *real* VLAN IP: via Multus bridge/macvlan/ipvlan, SR-IOV, or **UDN/NAD localnet** (see sections 13, 15, 16). Those pods appear directly on the physical network.

```mermaid
sequenceDiagram
  participant PA as Pod A (node1) 10.128.0.10
  participant OA as OVS node1
  participant U as Underlay switch
  participant OB as OVS node4 (worker1)
  participant PB as Pod B 10.131.2.20
  PA->>OA: IP 10.128.0.10 → 10.131.2.20
  OA->>OA: OVN logical routing + Geneve encap
  OA->>U: Outer: 10.10.0.11 → 10.10.0.14 UDP 6081
  U->>OB: Forward (only sees node IPs)
  OB->>OB: Decap, logical switch lookup
  OB->>PB: Deliver original packet
```

**Pod to pod, same node:** no tunnel; stays inside `br-int` (fast).
**Pod to pod, different node:** Geneve tunnel between the two nodes.

| | Overlay (default pod net) | Underlay (VLAN / localnet / SR-IOV) |
|---|---|---|
| Pod/VM IP visible on physical network? | No (only node IPs) | Yes (real VLAN IP) |
| Needs network team per subnet? | No | Yes (VLAN, subnet, gateway, firewall rules) |
| Encapsulation overhead | ~100 B | None |
| Firewall visibility (external FW sees pod IP) | No (SNAT to node/EgressIP) | Yes |
| Good for | Microservices, most apps | Legacy apps, VMs that need own IP, DMZ/MZ separation, appliances |

🔁 **If you know...**
- **Traditional bridged setup:** `br0` bridged straight to a VLAN/NIC = underlay only, no overlay.
- **Hand-built overlay:** VXLAN/GRE tunnels between hosts by script = the overlay idea; OVN-Kubernetes automates it.
- **Traditional KVM NAT:** libvirt NAT network (`virbr0`) = like the overlay + SNAT.

🏗️ **5-node cluster:** 5 nodes means 5×4/2 = 10 potential Geneve tunnels (full mesh, created on demand). The switch carrying machine network VLAN must allow **UDP 6081** and the larger MTU between all nodes.

🧪 **Gotcha:** if pod-to-pod works on the same node but hangs for larger transfers across nodes, suspect **MTU / blocked UDP 6081**.

---

## 4. CNI and OVN-Kubernetes architecture

🧒 **Layman:** Kubernetes says "this pod needs a network" but doesn't know how. A **CNI plugin** is the electrician who actually wires the pod. OVN-Kubernetes is OpenShift's electrician, and it keeps a central blueprint (a database) of the whole building.

⚙️ **How it works:**
- **CNI** (Container Network Interface): the standard the kubelet/CRI-O calls to add/delete pod interfaces.
- **OVN-Kubernetes** = Kubernetes ↔ OVN translator. It watches Pods, Services, NetworkPolicies, Nodes, and writes **logical** objects into OVN; OVN turns them into **OVS flows** on each node.
- Key logical objects:
  - **Logical switch per node** (pods of that node attach here) + a **join** switch + per-node **external** switch
  - **`ovn_cluster_router`** (distributed router connecting node switches)
  - **Gateway router per node** (`GR_<node>`) handling north-south and SNAT
  - **ACLs** (NetworkPolicy), **Load balancers** (Services), **NAT** (EgressIP, SNAT)
- Components in `openshift-ovn-kubernetes` namespace:
  - `ovnkube-node-*` (DaemonSet, one per node): contains `ovnkube-controller` + OVN controller + OVS (in recent versions the controller is embedded per node in "interconnect" mode: each node has its **own** local NB/SB DB, which removes the single central DB bottleneck)
  - `ovnkube-control-plane-*` (on control-plane nodes): cluster-manager functions (IP allocation per node, etc.)
  - OVS runs as host service (`ovs-vswitchd`, `ovsdb-server`) via `openvswitch` pods/systemd
- **Cluster Network Operator (CNO)** deploys and configures all of this, driven by `Network.operator.openshift.io/cluster`.

```mermaid
flowchart TB
  K8S["Kubernetes API<br/>(Pods, Services, NetworkPolicy)"]
  subgraph PerNode["Each node (x5)"]
    OKC["ovnkube-controller"]
    NB[("OVN NB DB<br/>logical intent")]
    NORTHD["ovn-northd"]
    SB[("OVN SB DB")]
    OC["ovn-controller"]
    OVS["OVS br-int / br-ex flows"]
  end
  K8S --> OKC --> NB --> NORTHD --> SB --> OC --> OVS
  CNO["Cluster Network Operator"] -. deploys .-> PerNode
```

🔁 **If you know...**
- **Traditional:** a central config + per-host agents (e.g. Ansible-driven bridges and iptables) is the closest. OVN keeps the same model but automated: NB DB (intent) → northd → SB DB → ovn-controller → OVS flows on each host.

🏗️ **5-node cluster:** control-plane pieces land on node1-3 only; workers just run `ovnkube-node`. Compact-3 means cluster-level networking pods compete with etcd/apiserver for CPU: size nodes accordingly.

🧪 **Useful:**

```bash
oc get network.operator cluster -o yaml          # networking config intent
oc -n openshift-ovn-kubernetes get pods -o wide   # one ovnkube-node per node
oc get network.config cluster -o yaml             # effective CIDRs, MTU
```

---

## 5. The three CIDRs - machine, pod, service

🧒 **Layman:** Three different phone books: one for *buildings* (nodes), one for *people* (pods), one for *departments* (services).

| CIDR | Who gets IPs | Routable outside? | Changeable after install? |
|---|---|---|---|
| **machineNetwork** | Nodes, VIPs | Yes | Effectively no (plan ahead; limited additions in newer versions) |
| **clusterNetwork** (e.g. `10.128.0.0/14`, hostPrefix 23) | Pods | No (SNAT'd on egress) unless secondary nets | Very limited (can expand in some versions, not shrink) 🔖 |
| **serviceNetwork** (`172.30.0.0/16`) | ClusterIP VIPs | No (virtual only) | No (practically fixed) |

```mermaid
flowchart LR
  N["Machine net 10.10.0.0/24<br/>nodes + VIPs"] --- P["Pod net 10.128.0.0/14<br/>/23 per node"]
  P --- S["Service net 172.30.0.0/16<br/>virtual IPs"]
```

⚙️ **Math:** `/14` cluster network with hostPrefix `/23` → 2^(23−14)=512 node slices × 510 pods each. With 5 nodes you use only 5 slices, so you have huge headroom. Choose CIDRs that **never overlap** with corporate ranges, VPN ranges, or other clusters you must talk to without NAT.

🔁 **Traditional view:** there is no analog of "service network" on a plain KVM host. Closest: a virtual IP on a load balancer (F5 / HAProxy VIP) that exists only inside the platform.

🧪 **Gotcha:** overlapping pod CIDR with a corporate subnet = pods can never reach that subnet (traffic goes to local pod routing). Check before install; it is the #1 un-fixable mistake.

---

## 6. Services - ClusterIP, NodePort, LoadBalancer and friends

🧒 **Layman:** Pods are like staff who change desks constantly (new IP each restart). A **Service** is the stable reception number; calls are forwarded to whichever staff is currently at work.

⚙️ **Types:**

| Type | Reachable from | How |
|---|---|---|
| **ClusterIP** (default) | Inside cluster only | Virtual IP in `172.30.0.0/16`, load-balanced by OVN to ready pod endpoints |
| **NodePort** | Outside via `<any-node-IP>:30000-32767` | ClusterIP + port opened on every node |
| **LoadBalancer** | Outside via an external IP | NodePort + an IP from cloud LB or **MetalLB** (bare metal) |
| **ExternalName** | Inside | DNS CNAME to an external hostname |
| **Headless** (`clusterIP: None`) | Inside | DNS returns pod IPs directly (StatefulSets, databases) |
| **externalIPs** | Outside (manual) | Admin-assigned IP routed to a node, no LB logic; use sparingly |

Endpoints are tracked via **EndpointSlices**; only pods passing readiness probes receive traffic. OVN-Kubernetes implements Service load balancing inside OVN (no kube-proxy iptables on OpenShift).

```mermaid
flowchart LR
  C["Client pod"] -->|172.30.12.34:80| SVC(["Service my-app<br/>ClusterIP"])
  SVC --> P1["Pod 1 10.128.0.5"]
  SVC --> P2["Pod 2 10.131.2.9"]
  SVC --> P3["Pod 3 10.130.1.4 (not ready ✗)"]
```

🔁 **If you know...**
- **Traditional:** F5/HAProxy VIP + pool, but members update automatically as pods come/go.

🏗️ **5-node cluster:** `externalTrafficPolicy: Local` on a NodePort/LB service only answers on nodes that host a pod, which preserves client source IP; use it for DMZ apps when the source IP matters (and make sure MetalLB/VIP only announces from those nodes).

🧪

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: dmz-app
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

---

## 7. DNS

🧒 **Layman:** The company phone directory. Instead of dialing `172.30.12.34`, you dial `web.dmz-app`.

⚙️ **How it works:**
- **CoreDNS** runs as DaemonSet `dns-default` in `openshift-dns`, managed by the **DNS Operator**. Pods use the cluster DNS IP (usually `172.30.0.10`).
- Names: `<svc>.<namespace>.svc.cluster.local`. Pod search domains let you just say `web` in same namespace, `web.dmz-app` across.
- Forwarding: unknown names go to the node's upstream resolvers, or custom forwarders via `dns.operator/default` (`spec.servers`), e.g. send `corp.example.com` to the corporate DNS.
- **External DNS needs you (mandatory):**
  - `api.<cluster>.<domain>` → API VIP
  - `api-int.<cluster>.<domain>` → API VIP (internal)
  - `*.apps.<cluster>.<domain>` → WEB VIP (wildcard)

```mermaid
flowchart LR
  P["Pod"] -->|web.dmz-app| CD["CoreDNS"]
  CD -->|cluster.local| EP["Service IP"]
  CD -->|corp.example.com| CORPDNS["Corporate DNS (forwarder)"]
  CD -->|others| UP["Upstream DNS"]
```

🔁 **Traditional:** VMs usually use enterprise DNS and static/DHCP IPs. Here, internal service discovery is automatic and you only manage external records (API, apps wildcard, extra routes).

🏗️ **5-node cluster:** the three DNS records above must exist *before* install. For DMZ users, publish `*.apps` (or a separate shard domain e.g. `*.dmz.apps.cluster.example.com`) on the DMZ-facing DNS only.

---

## 8. Ingress - Routes and the OpenShift Router

🧒 **Layman:** The main gate with a receptionist. Visitor says "I'm here for shop.example.com" and the receptionist (Router) walks them to the right office (Service/pods).

⚙️ **How it works:**
- **Route** (`route.openshift.io`): OpenShift's original ingress object (host + path → Service). Kubernetes **Ingress** objects are also supported (converted to Routes). **Gateway API** is the newer standard 🔖.
- **IngressController** (managed by the Ingress Operator) runs **HAProxy router pods** (default name `router-default` in `openshift-ingress`). Pods are placed by `nodePlacement` (typically infra nodes).
- Router is **L7**: matches `Host` header (HTTP) or **SNI** (TLS) and proxies to pod IPs directly (bypasses the Service VIP for load balancing).
- **Route TLS types:**

| Type | TLS terminates at | Use when |
|---|---|---|
| **edge** | Router | Easiest; router holds cert, plain HTTP to pod |
| **passthrough** | Pod | End-to-end TLS, router sees only SNI; no HTTP features |
| **re-encrypt** | Router, then new TLS to pod | Encrypted inside + L7 features |

- **Ingress sharding:** multiple IngressControllers (e.g. `public`, `internal`/`dmz`) selected by route labels or namespace labels, each with its own VIP/LB and node placement. This is the main DMZ/MZ tool (section 22).
- **Publishing strategy** for IngressController: `HostNetwork` (default on bare metal-IPI/UPI w/ VIP), `LoadBalancerService` (with MetalLB or cloud LB), `NodePortService`, `Private`.

```mermaid
flowchart LR
  U["User https://shop.apps.c1.example.com"] --> DNS["DNS wildcard → WEB VIP"]
  DNS --> VIP(["WEB VIP 10.10.0.6"])
  VIP --> R1["router pod (node2)"]
  R1 -->|Host: shop| EP1["Pod 10.128.0.5"]
  R1 -->|Host: shop| EP2["Pod 10.131.2.9"]
```

🔁 **If you know...**
- **Traditional:** Apache/Nginx/HAProxy reverse proxy with name-based vhosts.

🏗️ **5-node cluster:** by default routers run on **workers**; in a compact cluster they land on the schedulable masters (they *are* the workers). Pin them to the **infra role** nodes (node1-3) for the internal shard and to **worker1-2** for a DMZ shard.

🧪

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: shop
  namespace: shop
spec:
  host: shop.apps.c1.example.com
  to:
    kind: Service
    name: shop
  port:
    targetPort: 8080
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

```bash
oc -n openshift-ingress get pods -o wide
oc get ingresscontroller -n openshift-ingress-operator
```

### Ingress sharding example (as built in the demo)

🧒 **Layman:** One receptionist per zone. The DMZ has its own front door, the MZ has an internal-only door, and the main receptionist is told to ignore both zones.

⚙️ **How it works:**
- Each shard is an extra `IngressController` that admits only Routes from namespaces matching its `namespaceSelector` (or Routes matching `routeSelector`).
- The **default** router must exclude those namespaces, otherwise it also admits their Routes and the split is not real.
- The shard's **address** comes from `endpointPublishingStrategy`, not from the selectors:

| `type` | Address behaviour |
|---|---|
| `LoadBalancerService` | LoadBalancer Service, so the VIP comes from the cloud or MetalLB. `loadBalancer.scope: Internal` keeps it private. |
| `HostNetwork` | Binds node ports, one replica per node. Set `hostNetwork.httpPort`, `httpsPort`, `statsPort` (defaults 80, 443, 1936) to run several shards on one node. |
| `Private` | No external publishing. |
| `NodePortService` | Router exposed on node ports. |

- Each shard needs its **own domain** with DNS pointing at that shard's address.  [ [link](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/configuring-ingress-cluster-traffic#nw-ingress-sharding_configuring-ingress-cluster-traffic-ingress-controller) ]

🧪

```yaml
# DMZ shard: host-network ports that do not clash with the default router
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: shard-dmz
  namespace: openshift-ingress-operator
spec:
  domain: dmz.apps.c1.example.com
  replicas: 1
  endpointPublishingStrategy:
    type: HostNetwork
    hostNetwork:
      httpPort: 10080
      httpsPort: 10443
      statsPort: 11936
  namespaceSelector:
    matchLabels:
      segdemo/zone: dmz
---
# MZ shard: internal only
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: shard-mz
  namespace: openshift-ingress-operator
spec:
  domain: mz.apps.c1.example.com
  replicas: 1
  endpointPublishingStrategy:
    type: Private
  namespaceSelector:
    matchLabels:
      segdemo/zone: mz
---
# Default router skips both zones
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: default
  namespace: openshift-ingress-operator
spec:
  namespaceSelector:
    matchExpressions:
      - key: segdemo/zone
        operator: NotIn
        values:
          - dmz
          - mz
```

```bash
# which router admitted each Route? Expect the shard name, never "default"
oc get route -n dmz dmz-web -o jsonpath='{.status.ingress[*].routerName}'
oc get route -n mz  mz-app  -o jsonpath='{.status.ingress[*].routerName}'
```

🏗️ **5-node cluster:** add `nodePlacement` to each shard (see section 22) to pin `shard-dmz` to worker1-2 and `shard-mz` to infra nodes.

⚠️ **UDN caveat:** pods on a primary UDN are isolated from default-network services. Confirm for *your* OCP version that a Route can reach pods in a primary-UDN namespace before relying on a shard for it. 🔖

📎 **In the demo repo:** `40-workloads/ingress/` (shards and Routes), `deploy.sh` step 7b, `teardown.sh` step 0, and `WALKTHROUGH.md` Step 4d.

---

## 9. How a router works (three different "routers")

"Router" means three different things in OpenShift. Mixing them up causes most confusion.

| "Router" | Layer | What it does | Where it lives |
|---|---|---|---|
| **OpenShift Router** (HAProxy) | L7 (HTTP/TLS) | Inbound web traffic by hostname/path | `router-default-*` pods |
| **OVN logical routers** (`ovn_cluster_router`, `GR_<node>`) | L3 | Routes between pod subnets per node, and to the outside | Virtual, in OVN/OVS on every node |
| **Your physical router / L3 switch / firewall** | L3 | Routes machine VLAN ↔ rest of datacenter | Outside the cluster |

🧒 **Layman:** The HAProxy router is the *receptionist* reading names. The OVN router is the *building's corridor map*. The physical router is the *city's road system*.

⚙️ **Packet walk: pod → internet (egress)**
1. Pod sends to default gateway (its node's OVN logical switch port, `.1` of node slice).
2. `ovn_cluster_router` forwards toward the node's **gateway router** `GR_nodeX`.
3. `GR` does **SNAT**: source pod IP → node IP (or EgressIP).
4. Packet leaves via `br-ex` → `bond0` → physical switch → physical router/firewall.

⚙️ **Packet walk: internet → pod via Route (ingress)**
1. DNS gives WEB VIP. Physical switch ARPs; keepalived owner node answers.
2. Packet lands on node with VIP → HAProxy router pod (hostNetwork).
3. HAProxy picks backend pod IP and sends it via OVN overlay (Geneve if pod is on another node).

```mermaid
flowchart LR
  subgraph NODE["node1"]
    PODA["Pod 10.128.0.5"] --> LS["Logical switch node1"]
    LS --> CR["ovn_cluster_router"]
    CR --> GR["GR_node1 (SNAT)"]
    GR --> BREX["br-ex"]
  end
  BREX --> TOR["ToR switch"] --> PR["Physical router / firewall"] --> NET(("Corporate / Internet"))
  NET -. response .-> PR
```

🔁 **If you know...**
- **Traditional VM host:** routing is done by physical gear (router/firewall); the Linux host only bridges. OpenShift also routes *inside* the host (OVN logical routers).
- **Traditional Linux VM host:** like `ip_forward=1` + `iptables MASQUERADE`.

🏗️ **5-node cluster:** every node has its own gateway router, so egress is **distributed**: traffic leaves from the node where the pod runs (source IP = that node's IP). If an external firewall must whitelist a single IP, use **EgressIP** (section 11).

---

## 10. Load balancing - API VIP, WEB VIP, MetalLB

🧒 **Layman:** One shared phone number that rings whichever receptionist is on duty. If she goes home, the call automatically forwards to the next one.

⚙️ **Three distinct things:**

1. **API VIP (`api.<cluster>`) and WEB VIP (`*.apps`) on bare metal / agent-based / UPI w/ platform `baremetal`:** implemented by **keepalived + HAProxy** static pods on nodes (VRRP). One node owns each VIP; failover takes seconds. Needs L2 adjacency (VIPs must be in the machine subnet).
2. **MetalLB operator:** gives `type: LoadBalancer` services an external IP on bare metal.
   - **L2 mode:** one node answers ARP/NDP for the IP. Simple. Single-node bandwidth for that IP.
   - **BGP mode:** nodes peer with your ToR/router and advertise the IP (ECMP). True load spread; requires network team.
   - Objects: `IPAddressPool`, `L2Advertisement`, `BGPPeer`, `BGPAdvertisement`.
3. **External hardware/virtual LB (F5, HAProxy):** in front of API (6443, 22623) and routers (80/443). Common for UPI installs.

```mermaid
flowchart TB
  CL["Client"] --> VIP["VIP 10.10.0.6 (keepalived/VRRP)"]
  VIP --> ACTIVE["node2 (VIP owner) → router pod"]
  VIP -.failover.-> STBY["node3 (backup)"]
  CL2["Client"] --> MLB["MetalLB 192.168.50.10 (L2 or BGP)"]
  MLB --> SVC["Service type=LoadBalancer → pods"]
```

🔁 **If you know...** Traditional: keepalived + HAProxy pair in front of the API/apps (exactly what OpenShift runs for you), or an F5 VIP.

🏗️ **5-node cluster:**
- API VIP is served by the **3 control-plane nodes** (worker1-2 cannot hold it).
- WEB VIP is served by nodes running router pods that carry the VIP. Choose router placement deliberately.
- For a DMZ **second VIP**, use MetalLB with an `IPAddressPool` from the DMZ VLAN, announced only from worker1-2 using node selectors in the `L2Advertisement`. This requires worker1-2 to have an interface in the DMZ VLAN (see sections 14-15).

🧪

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: dmz-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.50.100-192.168.50.120
  autoAssign: false
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: dmz-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - dmz-pool
  nodeSelectors:
    - matchLabels:
        zone: dmz
  interfaces:
    - bond0.50
```

---

## 11. Egress - EgressIP, EgressFirewall, EgressService, SNAT

🧒 **Layman:** When staff phone out, the receiving company sees the building's main number, not their desk. **EgressIP** = give a team its own dedicated outgoing number. **EgressFirewall** = a list of numbers staff are allowed or not allowed to call.

⚙️ **Tools:**

| Feature | What | Key point |
|---|---|---|
| **Default SNAT** | Pod IP → node IP | Source IP varies by node |
| **EgressIP** | Fixed source IP for selected namespaces/pods | IP must be in the node's machine subnet (or a secondary NIC subnet); fails over between eligible nodes (label `k8s.ovn.org/egress-assignable`) |
| **EgressFirewall** (`k8s.ovn.org`) | Allow/deny destinations per namespace (CIDR/DNS) | One per namespace; not for east-west |
| **EgressService** | Return traffic source = LoadBalancer IP (MetalLB) | Symmetric egress for LB-published services |
| **EgressRouter** | Redirect-mode legacy source IP via a pod on a secondary net | For legacy "known source IP on a specific VLAN" |
| **Cluster-wide proxy** | Forces cluster components' HTTP(S) via a proxy | Not general pod egress |

```mermaid
flowchart LR
  subgraph NS["namespace: dmz-app (egressIP 192.168.50.200)"]
    P1["pod on worker1"]
    P2["pod on worker2"]
  end
  P1 --> EIPN["Egress node worker1 (assigned)"]
  P2 --> EIPN
  EIPN -->|"src 192.168.50.200"| FW["External firewall allows only this IP"]
```

🔁 **If you know...** Traditional VM: firewall rule per VM IP (VMs had stable IPs; pods do not, hence EgressIP). Use EgressIP as the stable source identity for external firewalls; same as an `iptables SNAT --to-source` rule on a gateway.

🏗️ **5-node cluster:** label **worker1-2** `k8s.ovn.org/egress-assignable=""` so DMZ egress IP lives only on DMZ nodes. Without labels, none is assigned.

🧪

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: dmz-egress
spec:
  egressIPs:
    - 192.168.50.200
  namespaceSelector:
    matchLabels:
      zone: dmz
---
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: dmz-app
spec:
  egress:
    - type: Allow
      to:
        cidrSelector: 192.168.60.10/32
    - type: Deny
      to:
        cidrSelector: 0.0.0.0/0
```
```bash
oc label node worker1 worker2 k8s.ovn.org/egress-assignable=""
```

---

## 12. NetworkPolicy, AdminNetworkPolicy, MultiNetworkPolicy

🧒 **Layman:** By default every room in the building is unlocked. A **NetworkPolicy** is a lock on a room's door that you configure with a guest list. **AdminNetworkPolicy** is the security chief's master rule that tenants cannot override.

⚙️ **Rules:**
- Default: **all pod-to-pod traffic allowed**. Once any NetworkPolicy *selects* a pod for a direction (ingress/egress), only explicitly allowed traffic works for that direction.
- Policies are **additive allow lists** (no deny rule, no ordering) in plain Kubernetes NetworkPolicy. Namespace-scoped; owned by project admins.
- **AdminNetworkPolicy (ANP) / BaselineAdminNetworkPolicy (BANP)** 🔖: cluster-scoped, owned by cluster admins. ANP has **priority**, and actions **Allow / Deny / Pass**; evaluated *before* NetworkPolicy. BANP = defaults evaluated *after* NetworkPolicy.
- **MultiNetworkPolicy:** NetworkPolicy for **secondary (Multus/NAD) interfaces**, which normal NetworkPolicy does not cover. (UDN has its own policy handling 🔖; check version.)
- NetworkPolicy does **not** control traffic from hostNetwork pods to/from the node in the same way; ingress controller traffic needs an explicit allow (label `policy-group.network.openshift.io/ingress: ""` on the `default` namespace / use the built-in selector for `openshift-ingress`).

**Evaluation order:**

```mermaid
flowchart LR
  A["Packet"] --> B{"ANP (priority order)"}
  B -->|Deny| X["Dropped"]
  B -->|Allow| OK["Allowed"]
  B -->|Pass / no match| C{"NetworkPolicy"}
  C -->|"Allowed by any policy, or pod unselected"| OK
  C -->|"Selected but not allowed"| X
  C -->|"No match & pass-through"| D{"BANP"}
  D --> OK
  D --> X
```

🔁 **If you know...**
- **Traditional:** iptables/firewalld per VM; or hardware firewall between VLANs. NetworkPolicy replaces "firewall rule per server" with "rule per label".

🏗️ **5-node cluster pattern (zero-trust namespaces):**

```yaml
# 1. default deny in every app namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: dmz-app
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# 2. allow router + DNS + same-namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-and-dns
  namespace: dmz-app
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              policy-group.network.openshift.io/ingress: ''
        - podSelector: {}
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: openshift-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
        - protocol: UDP
          port: 5353
        - protocol: TCP
          port: 5353
    - to:
        - podSelector: {}
```
🧪 **Gotcha:** forgetting DNS egress after default-deny is the classic "everything broke" moment.

---

## 13. Multus and NetworkAttachmentDefinition (NAD)

🧒 **Layman:** A pod normally has one network cable (eth0) to the default network. **Multus** lets you plug in extra cables. A **NAD** is the *description of an extra cable type* ("this cable goes to the DMZ VLAN socket").

⚙️ **How it works:**
- **Multus** is a "meta CNI": calls the default CNI (OVN-K) for `eth0`, then calls additional CNIs for `net1`, `net2`... per annotation `k8s.v1.cni.cncf.io/networks`.
- **NAD** (`k8s.cni.cncf.io/v1`) = namespaced object with a CNI JSON config. Referenced by name from pod/VM.
- Common secondary CNI types:

| CNI | What | Use |
|---|---|---|
| **bridge** (Linux bridge) | Attach to host bridge (optionally VLAN tag) | VMs/pods on VLAN via host bridge |
| **macvlan** | Child MAC on a host NIC | Pods on VLAN without bridge; host↔pod isolation quirk |
| **ipvlan** | Child sharing parent MAC | Switches with MAC limits |
| **host-device** | Move a whole NIC into the pod | Dedicated NIC |
| **sriov** | VF from an SR-IOV NIC | High performance |
| **ovn-k8s-cni-overlay** with `topology: localnet` | OVN-managed bridge-mapping to a physical network | Preferred modern VLAN/VM approach 🔖 |

- **IPAM** for secondary nets: `static`, `dhcp`, **whereabouts** (cluster-wide IP pool, no DHCP server), or none (VM sets its own IP).
- Scope: a NAD in namespace A is usable only by pods in A (unless global-namespace feature is used with `openshift-multus` NADs).
- Secondary interfaces are **not** covered by normal NetworkPolicy (use MultiNetworkPolicy).

```mermaid
flowchart TB
  subgraph POD["Pod"]
    E0["eth0 (default: OVN overlay)"]
    N1["net1 (secondary: VLAN 50)"]
  end
  E0 --> OVN["OVN overlay"]
  N1 --> BR["br-vlan50 (Linux bridge / OVS)"] --> BOND["bond0.50 → physical VLAN 50"]
  NAD["NAD dmz-vlan50<br/>(describes net1)"] -. referenced by annotation .-> N1
```

🔁 **If you know...**
- **Traditional KVM:** NAD = libvirt `<network>` / bridge definition for `virsh attach-interface`.

🏗️ **5-node cluster:** a bridge NAD is only useful on nodes where the underlying host bridge exists (created by NNCP on **all nodes**, or on **worker1-2** only for DMZ). Pods using it will only schedule onto nodes that have the resource (SR-IOV) or fail to start if the bridge is missing (bridge CNI), so combine with node selectors.

🧪

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: dmz-vlan50
  namespace: dmz-app
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "dmz-vlan50",
      "type": "bridge",
      "bridge": "br-vlan50",
      "ipam": {
        "type": "whereabouts",
        "range": "192.168.50.0/24",
        "range_start": "192.168.50.100",
        "range_end": "192.168.50.150"
      }
    }
```
```yaml
# Pod using it
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: dmz-vlan50
```

---

## 14. NMState, NNCP, NNS, NNCE

🧒 **Layman:** NMState is an **electrician with a clipboard**. You hand him a declarative wish list ("bond these two ports, add a VLAN 50 socket, build a bridge"), and he changes the cabling on the right buildings (nodes) and rolls back if the lights go out.

⚙️ **Objects (Kubernetes NMState Operator):**

| Object | Meaning | Analogy |
|---|---|---|
| **NMState CR** | Instance that deploys the handler | Installing the electrician |
| **NNCP** `NodeNetworkConfigurationPolicy` | *Desired* host network config, selected nodes via `nodeSelector` | The work order |
| **NNS** `NodeNetworkState` | *Observed* current network state per node (read-only) | Inspection report per building |
| **NNCE** `NodeNetworkConfigurationEnactment` | Result of applying a NNCP on a particular node | Receipt: done/failed per building |

- Backed by **NetworkManager** on each node. Applies **rolling**, one node at a time (`maxUnavailable`) and **auto-rolls back** if node loses connectivity (checks for ~4 min).
- Can create: bond (LACP, active-backup), VLAN interfaces, Linux bridges, **OVS bridges** + `ovn.bridge-mappings` (for localnet), static IPs, routes, DNS.
- **Do not** reconfigure the interface carrying the default `br-ex`/machine network carelessly: lose the node = lose cluster. Use secondary NICs/VLANs for new networks when possible.

```mermaid
flowchart LR
  ADM["Admin applies NNCP"] --> OP["NMState handler (per node)"]
  OP --> NM["NetworkManager on node"]
  NM --> HOST["bond0.50, br-vlan50, ovs-bridge"]
  HOST --> NNS["NNS (observed state)"]
  OP --> NNCE["NNCE (success/fail per node)"]
  NNCE -. fail → rollback .-> NM
```

🔁 **If you know...**
- **Traditional:** Ansible/`nmcli`/netplan, but declarative and cluster-aware.

🏗️ **5-node cluster:** use selectors:
- `node-role.kubernetes.io/worker: ""` hits all five (compact nodes are also workers).
- Custom label `zone=dmz` on worker1-2 for DMZ-only VLAN interfaces.

🧪

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: dmz-vlan50-workers
spec:
  nodeSelector:
    zone: dmz
  desiredState:
    interfaces:
      - name: bond0.50
        type: vlan
        state: up
        vlan:
          base-iface: bond0
          id: 50
      - name: br-vlan50
        type: linux-bridge
        state: up
        bridge:
          port:
            - name: bond0.50
```
```bash
oc get nncp                       # desired + status (Available/Degraded)
oc get nnce                       # per node result
oc get nns worker1 -o yaml        # observed interfaces
```

---

## 15. VLANs

🧒 **Layman:** One physical cable is divided into numbered lanes. Each lane is a private highway: lane 50 for DMZ, lane 60 for internal. Traffic in one lane never mixes with another unless a router/firewall joins them.

⚙️ **How it works:**
- **802.1Q tag** adds a 12-bit VLAN ID to Ethernet frames.
- Switch port modes: **access** (one VLAN, untagged), **trunk** (many VLANs tagged, optionally one native/untagged).
- OpenShift nodes need **trunk** ports if they must reach multiple VLANs. Machine network usually the native VLAN or a tagged VLAN on `bond0`.
- Ways VLANs reach pods/VMs:
  1. **VLAN interface + Linux bridge + NAD (bridge CNI)** (classic)
  2. **OVS bridge mapping + NAD/UDN `localnet` with `vlanID`** (modern, OVN-managed; one bridge can carry many VLANs tagged by OVN) 🔖
  3. **SR-IOV VF with VLAN**
  4. **macvlan/ipvlan on `bond0.50`**

```mermaid
flowchart LR
  subgraph NODE["worker1: bond0 (trunk)"]
    V50["bond0.50 (DMZ)"]
    V60["bond0.60 (MZ)"]
  end
  TRUNK["ToR trunk port: VLANs 100,50,60,70"] --- NODE
  V50 --- DMZPOD["DMZ pod/VM 192.168.50.x"]
  V60 --- MZPOD["MZ pod/VM 192.168.60.x"]
  TRUNK --> FWL["Firewall (inter-VLAN routing + policy)"]
```

🔁 **If you know...**
- **Traditional:** `bond0.50` + `br50`: this is exactly what NNCP builds.

🏗️ **5-node cluster:** switch ports for *all 5* nodes must trunk the **same set of VLANs** if any pod/VM using that VLAN can live-migrate or reschedule anywhere. If only worker1-2 carry DMZ, only their ports need VLAN 50, which is a free, physical enforcement of "DMZ workloads only run on DMZ nodes".

🧪 **Gotcha:** for localnet/OVS-bridge mappings, the VLAN tagging is done by OVN; do **not** also create `bond0.50` for the same VLAN on the same NIC (double handling).

---

## 16. User Defined Networks (UDN / CUDN)

🧒 **Layman:** Instead of every tenant sharing one big open-plan office (default pod network), you build each tenant their **own private floor** with their own address scheme: two tenants can both use room numbers 101..200 without clashing.

⚙️ **How it works** 🔖 *(GA in recent OCP 4.x releases; verify exact scope in your version)*
- **UDN** (`UserDefinedNetwork`, namespaced) and **CUDN** (`ClusterUserDefinedNetwork`, cluster-scoped, can span many namespaces via selector).
- A UDN can be the **primary** network of a namespace (replaces default pod network as `eth0`, giving full isolation from the default network and from other UDNs) or **secondary** (an extra interface like NAD but OVN-native).
- **Topologies:**
  - **Layer3**: per-node subnets routed through OVN (like the default network, but private).
  - **Layer2**: one flat L2 broadcast domain across all nodes (what VMs want: live migration keeps IP and MAC, optional persistent IP).
  - **Localnet**: bridges the logical network to a **physical VLAN/network** (underlay) via OVS bridge-mapping; pods/VMs get real VLAN IPs.
- **Isolation:** different UDNs cannot talk to each other (no overlap issue; can reuse the same CIDR). NetworkPolicy works inside a UDN; Services and DNS are scoped to it.
- Must be created **before** pods in the namespace (namespace labelled `k8s.ovn.org/primary-user-defined-network` when primary).

```mermaid
flowchart TB
  subgraph DEF["Default network 10.128.0.0/14"]
    X["infra pods / other namespaces"]
  end
  subgraph T1["UDN tenant-a Layer2 10.0.0.0/24"]
    A1["VM a1"] --- A2["VM a2"]
  end
  subgraph T2["UDN tenant-b Layer2 10.0.0.0/24 (same CIDR!)"]
    B1["VM b1"] --- B2["VM b2"]
  end
  subgraph LN["CUDN localnet VLAN 60"]
    L1["VM on real 192.168.60.x"]
  end
  LN --- PHY["Physical VLAN 60 via br-ex / ovs bridge-mapping"]
  T1 -. isolated .- T2
```

| | NAD (classic Multus) | UDN/CUDN |
|---|---|---|
| Who implements | Different CNIs (bridge, macvlan...) | OVN-Kubernetes natively |
| Primary network replacement | No (always secondary) | Yes (primary UDN) |
| NetworkPolicy | MultiNetworkPolicy | Standard NetworkPolicy (in UDN) 🔖 |
| Services/DNS inside | No | Yes, per-UDN 🔖 |
| Namespace isolation | Manual | Built in |
| Multi-tenant overlapping IPs | Hard | Natural |

🔁 **If you know...**
- **Traditional:** one VLAN/bridge per tenant (`br-tenantA`, `br-tenantB`) for isolation; UDN gives the same isolation without needing a VLAN per tenant, and overlapping IPs work.

🏗️ **5-node cluster:** Layer2/3 UDN scales over all 5 nodes via Geneve. Localnet UDN requires an OVS **bridge-mapping** on the nodes that will host those pods/VMs (see next block).

🧪

```yaml
# Step 1: NNCP maps a physical bridge name → OVN (on DMZ nodes only)
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: mapping-dmz
spec:
  nodeSelector:
    zone: dmz
  desiredState:
    ovn:
      bridge-mappings:
        - localnet: dmz-physnet
          bridge: br-ex
          state: present
---
# Step 2: cluster-wide localnet network on VLAN 50
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: dmz-vlan50
spec:
  namespaceSelector:
    matchLabels:
      zone: dmz
  network:
    topology: Localnet
    localnet:
      role: Secondary
      physicalNetworkName: dmz-physnet
      vlan:
        mode: Access
        access:
          id: 50
      # VM/pod or external DHCP assigns IP
      ipam:
        mode: Disabled
```
*(Field names evolve between releases. Treat as pattern and confirm against your OCP version's API reference.)*

---

## 17. OpenShift Virtualization networking (VMs)

🧒 **Layman:** A VM on OpenShift lives inside a pod (the pod is its "apartment"). The VM's network cards connect to the apartment's wiring, and the wiring can be the default corridor (pod network) or a private door to a real VLAN.

⚙️ **How it works (KubeVirt):**
- Each VM runs in a `virt-launcher` pod with QEMU/KVM. VM vNICs map to pod interfaces.
- **Bindings** (how vNIC attaches to pod iface):
  - **masquerade** (default for pod network): VM gets private IP, NAT'd behind the pod IP. Live-migration friendly. Inbound only via Services/Routes.
  - **bridge**: VM bridged on a **secondary** network (NAD) with its own L2 identity (own MAC/IP on VLAN). Common for lift-and-shift. Older bridge-binding on the *primary* pod network is not recommended.
  - **SR-IOV**: direct VF for performance.
  - **passt / UDN primary binding** 🔖: UDN Layer2 primary network gives the VM the *same IP as seen by the network, with live-migration persistence*.
- **Live migration:** pod network masquerade or UDN Layer2 keep connections; with NAD/localnet the VM keeps its VLAN IP (the target node must also have the same network available).
- Hot-add NICs, static IP via cloud-init / NMState inside guest, MAC pool via `kubemacpool`.
- Reaching VMs: **Service/Route** (pod network), **direct VLAN IP** (localnet/NAD), **virtctl console/ssh**, MetalLB LoadBalancer for SSH/RDP.

```mermaid
flowchart LR
  subgraph NODEA["worker1"]
    subgraph LP["virt-launcher pod"]
      VM["VM guest eth0 (masq) + eth1 (bridge)"]
    end
  end
  VM -- "eth0 masquerade" --> OVN["OVN default network"] --> SVC["Service / Route / egress"]
  VM -- "eth1 bridge" --> NADL["NAD / CUDN localnet VLAN 60"] --> PHY["Physical VLAN 60: real IP, firewalls see VM"]
  VM -. "live migration" .-> NODEB["worker2 (needs same VLAN/bridge)"]
```

🔁 **If you know...**

| You do this today | In OpenShift Virtualization |
|---|---|
| VM NIC on bridge `br60` (VLAN 60) | VM `eth1` → NAD/CUDN localnet VLAN 60 |
| `virsh migrate --live` | Live migration (needs RWX storage + same network on target) |
| VM keeps IP/MAC after live migration | Same, with bridge/localnet or UDN Layer2 |
| Placement rules (separate VMs on different hosts) | Pod anti-affinity / `topologySpread` |
| `bond0` uplinks / teaming | `bond0` via NNCP |
| iptables/firewalld rules per VM | NetworkPolicy (UDN/pod net) or MultiNetworkPolicy (NAD) |
| Static DHCP reservations | IPAM disabled + external DHCP, or cloud-init static IP, or UDN persistent IPs 🔖 |

🏗️ **5-node cluster:** for VMs that must live-migrate between **worker1-2** (DMZ pair) the VLAN must exist on both; also the compact nodes can run VMs too, but remember they host etcd: usually keep VMs off them with taints/`nodeSelector` unless the cluster is tiny.

🧪

```yaml
# VM interface section (secondary NIC on a NAD)
spec:
  template:
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}
            - name: dmz
              bridge: {}
      networks:
        - name: default
          pod: {}
        - name: dmz
          multus:
            networkName: dmz-app/dmz-vlan50
      nodeSelector:
        zone: dmz
```

---

## 18. SR-IOV, DPDK, host-device

🧒 **Layman:** Instead of sharing one lift (software switch), give some tenants **their own private lift lane** carved out directly from the hardware.

⚙️ **How it works:**
- **SR-IOV**: a physical NIC (PF) exposes many **Virtual Functions (VFs)**; a VF is handed straight to a pod/VM, bypassing OVS. Needs SR-IOV capable NIC, BIOS (VT-d/IOMMU) enabled, **SR-IOV Network Operator**.
- Objects: `SriovNetworkNodePolicy` (carve VFs, node selector), `SriovNetwork` (generates a NAD, sets VLAN/IPAM).
- **DPDK**: user-space packet processing for telco/ultra-low latency; pods need hugepages, CPU pinning (Performance Profile / Node Tuning Operator).
- **host-device**: hand the whole NIC to one pod.
- Trade-offs: no OVS features (NetworkPolicy does not apply), live migration is limited/not generally supported for SR-IOV VMs, ties workload to nodes with such NICs.

```mermaid
flowchart LR
  PF["Physical NIC (PF)"] --> VF1["VF1 → pod A"]
  PF --> VF2["VF2 → VM B"]
  PF --> VF3["VF3 → unused"]
  PF --> OVS["PF also usable by host / OVS"]
```
🔁 Traditional KVM: `<hostdev>` / VF passthrough (VFIO). Same trade-offs: no live migration, bypasses the software bridge.
🏗️ **5-node cluster:** only nodes with the right NIC (often just worker1-2 for performance workloads). Label them and use `nodeSelector` in policy.

---

## 19. hostNetwork, hostPort and node-level ports

🧒 **Layman:** Normally a pod lives in its own apartment. `hostNetwork` makes it share the *building's lobby phone line*, so whatever port it opens is open on the node itself.

| Feature | What | Risk |
|---|---|---|
| `hostNetwork: true` | Pod uses node's netns/IP | Port clashes, bypasses NetworkPolicy; needs privileged SCC |
| `hostPort` | Map a node port to a pod port | One pod per node per port; needs SCC |
| `NodePort` | 30000-32767 on all nodes | Wide exposure; filter on firewall |
| System ports | 6443 (API), 22623 (MCS), 2379-2380 (etcd), 10250 (kubelet), 9000-9999 (host services), 6081/UDP (Geneve), 6641-6642 (OVN DB) etc. | Must be allowed *between nodes*, blocked from untrusted networks |

🏗️ **5-node cluster:** router pods use hostNetwork on the nodes holding the WEB VIP, so firewall must allow 80/443 to those nodes. Allow **node-to-node** all required ports (including ICMP and UDP 6081) on the machine VLAN; keep it flat/trusted.

🔁 Traditional: like running a service directly on the physical host instead of inside a VM. Avoid unless needed.

---

## 20. MTU and jumbo frames

🧒 **Layman:** The maximum box size a truck can carry. Wrap one box inside another (overlay) and the inner box must be smaller or it won't fit.

⚙️ **Rules:**
- Underlay MTU (node/bond/switch) **= X**. Geneve adds ~100 bytes → default pod MTU = **X − 100** (1400 for X=1500; 8900 for X=9000).
- Every device in the node-to-node path must support X (NICs, bonds, ToR, inter-switch links).
- Change cluster MTU after install is a **disruptive migration procedure** (`network.operator` `spec.migration.mtu`), so decide at install.
- Secondary networks (NAD/localnet) use their own MTU; set it on the NAD/bridge/NNCP and match the physical VLAN MTU.
- Mismatch symptoms: small pings OK, large transfers/TLS handshakes hang, `curl` stalls, only across nodes.

```mermaid
flowchart LR
  P["Pod packet 1400"] --> G["+ Geneve/UDP/IP/Eth ≈ +100"] --> W["Wire frame 1500"]
```
🔁 Traditional: jumbo frames (MTU 9000) on storage/migration networks, and every switch in the path must match. Same discipline; overlay adds ~100 B on top.
🧪 `oc get network.config cluster -o jsonpath='{.status.clusterNetworkMTU}'` and test `ping -M do -s 8872 <nodeIP>` between nodes.

---

## 21. IPv6 and dual-stack

⚙️ OVN-Kubernetes supports **single-stack IPv4**, **IPv6**, or **dual-stack** (IPv4 primary + IPv6). Choose at install (`clusterNetwork`, `serviceNetwork`, `machineNetwork` get one CIDR per family). Pods/Services then get both addresses; Services use `ipFamilyPolicy: PreferDualStack|RequireDualStack`. Router/MetalLB/NNCP must also be configured for v6.
🏗️ 5-node: ensure ToR, firewall, DNS (AAAA) and NTP are v6-ready before enabling.
🔁 Traditional VM guests are dual-stack just by guest config; OpenShift also needs the *platform* networks dual-stack.

---

## 22. DMZ vs MZ separation

🧒 **Layman:** A bank has a **public lobby (DMZ)** where anyone can walk in, and a **back office (MZ, "management/internal zone")** with the vault. The lobby and back office are separated by a door guarded by security (firewall). Staff in the lobby cannot wander into the vault; the vault can open the door selectively.

⚙️ **Principle:** Internet → **DMZ** (only reverse-proxies/front-ends) → **firewall** → **MZ** (app, DB). Never direct Internet → MZ. In OpenShift you separate on **five axes**, and the stronger you need, the more axes you use:

| Axis | Mechanism | Strength |
|---|---|---|
| 1. **Compute placement** | Node labels `zone=dmz` + taints + `nodeSelector`/tolerations; dedicated **MachineConfigPool** or node pool on worker1-2 | Medium: DMZ pods never share a kernel with MZ pods |
| 2. **Ingress path** | Separate **IngressController shard** (`dmz` on worker1-2, own VIP/DNS domain) vs `internal` shard (infra nodes) | Medium: different VIPs, different published domain |
| 3. **L2/L3 network** | Separate VLANs/subnets via NNCP + NAD/CUDN localnet; DMZ NIC/VLAN only on DMZ nodes; routing between via **external firewall** | **High**: traffic is physically on different VLANs |
| 4. **East-west policy** | NetworkPolicy + ANP (Deny cross-zone), per-zone UDN | Medium-High: logical enforcement in OVN |
| 5. **Egress** | **EgressIP** per zone + EgressFirewall; external firewall rules per EgressIP | Medium-High |

```mermaid
flowchart TB
  NET(("Internet"))
  EFW["External Firewall (zone enforcement point)"]
  NET --> EFW
  subgraph DMZVLAN["DMZ VLAN 50 (192.168.50.0/24)"]
    ING_D["Ingress shard 'dmz' VIP 192.168.50.10"]
    subgraph DMZNODES["worker1, worker2 (zone=dmz, tainted)"]
      DAPP["DMZ pods / VMs (reverse proxy, web front-ends)"]
    end
  end
  subgraph MZVLAN["MZ VLAN 60 (192.168.60.0/24) + overlay"]
    ING_I["Ingress shard 'internal' VIP 10.10.0.6"]
    subgraph MZNODES["node1-3 (infra+master+worker)"]
      MAPP["MZ pods / VMs (app, DB, APIs)"]
    end
  end
  EFW -->|"443 only"| ING_D --> DAPP
  DAPP -->|"specific ports via firewall"| EFW
  EFW -->|"allowed flows"| ING_I
  EFW --> MAPP
  CORP["Corporate users"] --> ING_I
```

**Recommended build on the 5-node cluster:**

1. **Label and taint** worker1-2: `oc label node worker1 worker2 zone=dmz`; `oc adm taint nodes worker1 worker2 zone=dmz:NoSchedule`. Only DMZ workloads (with toleration + nodeSelector, enforced via namespace-level `openshift.io/node-selector` annotation + a project template/admission policy) land there.
2. **Keep MZ off DMZ and vice versa:** MZ namespaces annotated with `openshift.io/node-selector: node-role.kubernetes.io/worker=` plus **anti**-label, or label compact nodes `zone=mz` and set MZ namespace node selector `zone=mz`.
3. **Two ingress shards:**
   - `default`/`internal`: `nodePlacement` on infra (node1-3), `namespaceSelector: zone=mz`, domain `*.apps.c1.example.com`, VIP on machine VLAN.
   - `dmz`: `nodePlacement` on `zone=dmz`, `namespaceSelector: zone=dmz`, domain `*.dmz.c1.example.com`, published via MetalLB pool in VLAN 50 (or hostNetwork on nodes with VLAN 50 IP).
   - Exclude shards from each other's namespaces (`namespaceSelector`/`routeSelector`), and make `default` ignore DMZ routes.
   - A working example with the `NotIn` exclusion on `default`, a `HostNetwork` shard and a `Private` shard is in section 8, "Ingress sharding example".
4. **Network:** trunk VLAN 50 to worker1-2 **only**; NNCP selects `zone=dmz` to create `bond0.50` + bridge/bridge-mapping; NAD/CUDN localnet for DMZ VMs/pods. VLAN 60 to node1-3 (and optionally worker1-2 if DMZ must call MZ through firewall).
5. **Force traffic through the firewall:** do **not** give DMZ pods an interface in VLAN 60. DMZ→MZ must go DMZ VLAN → firewall → MZ VLAN (or MZ WEB VIP). Gateway of VLAN 50 and 60 is the firewall, not a router.
6. **East-west lockdown:**
   - `default-deny` NetworkPolicy in each namespace.
   - **ANP** (cluster admin) priority rule: `Deny` from `zone=dmz` namespaces to `zone=mz` namespaces on the default network, `Pass` otherwise.
   - Give DMZ namespaces a **UDN** so DMZ pods are not even on the default network with MZ pods. 🔖
7. **Egress:** `EgressIP` for DMZ (192.168.50.200) and another for MZ; external firewall allows only those; `EgressFirewall` per namespace.
8. **Control plane honesty:** API server, etcd, OVN control, and operators are **shared**. DMZ pods can't see MZ pods on the network if policies/UDN are right, but a node kernel/container escape in DMZ is a risk for that node only, because DMZ nodes (worker1-2) hold no etcd or master credentials.
9. **Admission guardrails:** SCC `restricted-v2`, no `hostNetwork`/privileged for DMZ namespaces; Pod Security admission; ResourceQuota; projects created via template that carries default-deny.

```yaml
# Namespace for DMZ tenants
apiVersion: v1
kind: Namespace
metadata:
  name: dmz-app
  labels:
    zone: dmz
  annotations:
    openshift.io/node-selector: zone=dmz
---
# DMZ ingress shard
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: dmz
  namespace: openshift-ingress-operator
spec:
  domain: dmz.c1.example.com
  replicas: 2
  # MetalLB IP from dmz-pool
  endpointPublishingStrategy:
    type: LoadBalancerService
    loadBalancer:
      scope: External
  nodePlacement:
    nodeSelector:
      matchLabels:
        zone: dmz
    tolerations:
      - key: zone
        value: dmz
        effect: NoSchedule
  namespaceSelector:
    matchLabels:
      zone: dmz
---
# Admin policy: DMZ cannot reach MZ on the default network
apiVersion: policy.networking.k8s.io/v1alpha1
kind: AdminNetworkPolicy
metadata:
  name: dmz-to-mz-deny
spec:
  priority: 10
  subject:
    namespaces:
      matchLabels:
        zone: dmz
  egress:
    - name: deny-mz
      action: Deny
      to:
        - namespaces:
            matchLabels:
              zone: mz
```
*(ANP API version/group depends on OCP release; the `v1alpha1` version may be `v1alpha1` or later.)*

**When one cluster is not enough:** if auditors require *no shared control plane/kernel* between internet-facing and internal workloads, or you need independent upgrade/blast-radius for DMZ, build a **separate small DMZ cluster** (or 3-node compact DMZ) and connect via firewall. The 2-worker DMZ pool is a *logical + network* separation, not a hard tenancy boundary.

🔁 **If you know...**
- **Traditional:** separate physical DMZ switch + firewall interface. OpenShift's closest match: dedicated VLAN + dedicated nodes + firewall at the boundary.

---

## 23. Observability and troubleshooting

🧒 **Layman:** If a letter doesn't arrive, check each stop: sender's desk, mailroom, truck, receiving mailroom, recipient's desk.

**Tools:**

| Tool | Use |
|---|---|
| **Network Observability Operator** (Loki + eBPF flows) | Flow graphs, who talks to whom, drops, DNS latency, policy hit info |
| `oc debug node/<n>` → `chroot /host` | Host shell: `ip a`, `nmcli`, `ss -lntp`, `tcpdump -i br-ex` |
| `ovs-vsctl show`, `ovs-ofctl dump-flows br-int` | Inspect OVS (from `ovnkube-node` pod container `ovn-controller`/ `ovs-daemons`) |
| `ovn-nbctl show`, `ovn-sbctl show`, `ovn-trace` | See logical switches/routers/ACLs; trace a packet |
| `oc get pods -n openshift-ovn-kubernetes` / `oc logs` | CNI errors |
| `oc get co network dns ingress` | Cluster operator health |
| `oc adm must-gather` / `oc adm inspect` | Support bundles |
| `oc get nncp,nnce,nns` | Host network config problems |
| `oc get endpointslice`, `oc describe svc` | Service-to-pod mapping |

**Walk-the-path checklist**

```mermaid
flowchart TB
  A["Pod can't reach X?"] --> B{"DNS resolves?"}
  B -->|no| B1["CoreDNS, NetworkPolicy allowing 53, forwarders"]
  B -->|yes| C{"Same node works?"}
  C -->|no| C1["OVN pod/iface, NetworkPolicy/ANP, endpoints ready?"]
  C -->|"yes, cross-node fails"| D["MTU, UDP 6081, ToR VLAN, node firewall"]
  C -->|"internal ok, external fails"| E["EgressFirewall, SNAT/EgressIP, upstream FW, route"]
  C -->|"all ok"| F["Route/Ingress path: VIP, router pods, host/SNI, TLS, policy allows ingress"]
```

| Symptom | Likely cause |
|---|---|
| Large transfers hang cross-node | MTU mismatch / UDP 6081 blocked |
| Everything dead after NetworkPolicy | Missing DNS or router allow |
| Route 503 | No ready endpoints, wrong targetPort, NetworkPolicy blocks router |
| Route unreachable from outside | DNS wildcard wrong, VIP not on router node, firewall |
| VM on NAD cannot reach VLAN | VLAN not trunked to that node, bridge-mapping missing, wrong NAD namespace |
| NNCP stuck / rolled back | Lost connectivity detected; check `oc describe nnce` |
| EgressIP not applied | Node not labelled assignable, IP not in the node subnet, IP already in use |
| MetalLB IP unreachable | Wrong L2 interface/pool, ARP filtered by switch, no node match |

🔁 Traditional: `tcpdump`, `ss`, `iptables -L`, `ip route`, `traceroute`; same tools, plus `ovn-trace` / Network Observability for the overlay.

---

## 24. Day-0 / Day-1 / Day-2 networking

| Phase | Items | Notes |
|---|---|---|
| **Day-0 (plan/install)** | machine/cluster/service CIDRs, hostPrefix, VIPs, DNS records, NTP, MTU, IPv4/IPv6, **networkType OVNKubernetes**, proxy, mirror registry/ICSP/IDMS, bond/VLAN for the installer (`install-config`, `agent-config.yaml` NMState per host) | **Mostly immutable.** Hardest mistakes to fix. |
| **Day-1 (right after install)** | NMState operator, NNCPs (extra VLANs/bridges), Ingress shards, MetalLB, node labels/taints/pools, default-deny project template, cluster-wide proxy | Safe, declarative |
| **Day-2 (operate)** | NADs/UDNs, policies, EgressIP, SR-IOV, Network Observability, certificate rotation, MTU migration (disruptive), IPsec | Change via operators/CRs, not by hand-editing nodes |

🧪 *Agent-based install example (per-node NMState inside `agent-config.yaml`):*

```yaml
hosts:
  - hostname: node1
    networkConfig:
      interfaces:
        - name: bond0
          type: bond
          state: up
          link-aggregation:
            mode: 802.3ad
            port:
              - eno1
              - eno2
          ipv4:
            enabled: true
            address:
              - ip: 10.10.0.11
                prefix-length: 24
      routes:
        config:
          - destination: 0.0.0.0/0
            next-hop-address: 10.10.0.1
            next-hop-interface: bond0
      dns-resolver:
        config:
          server:
            - 10.10.0.2
```
🔁 Like traditional hosts: design bonds/bridges/VLANs on the hosts before building the cluster; extra VLANs and bridges later.

---

## 25. Concept map - Traditional VM platform ↔ OpenShift

| Concept | Traditional KVM/Linux | **OpenShift** |
|---|---|---|
| Physical uplinks teaming | `bond0` | `bond0` via **NNCP** |
| Switch inside host | Linux bridge | **OVS** (br-ex/br-int) + Linux bridges |
| VM network attachment | `br50` / macvtap | **NAD / CUDN localnet** |
| Overlay networking | VXLAN manually | **OVN Geneve default network / UDN L2/L3** |
| Logical router | Linux router | **OVN cluster/gateway routers** |
| Distributed firewall | iptables/firewalld | **NetworkPolicy / ANP / BANP** |
| Load balancer VIP | HAProxy+keepalived | **Service LB, MetalLB, Router, VIPs** |
| L7 reverse proxy | nginx/Apache | **Router (HAProxy) / Route / Gateway API** |
| NAT / fixed egress IP | iptables MASQ | **EgressIP / SNAT** |
| DNS | same | **CoreDNS + enterprise DNS** |
| IPAM | DHCP | **OVN IPAM, whereabouts, UDN IPAM** |
| Host net config tool | Ansible/netplan | **NMState NNCP** |
| Passthrough | VFIO | **SR-IOV operator** |
| Live move | virsh migrate | **KubeVirt live migration** |
| Tenant isolation | netns/VRF | **UDN/CUDN, namespaces** |
| Traffic visibility | tcpdump | **Network Observability** |
| Management network | mgmt NIC | **Machine network (node IPs)** |
| Storage network | separate NIC | **Storage VLAN secondary NIC (NNCP) / CSI** |

---

## 26. Did you miss these? Extra concepts checklist

- **Cluster Network Operator (CNO) & `network.operator` CR**: where cluster-wide network settings live.
- **Cluster-wide proxy** (`proxy.config/cluster`) and `noProxy` (must include cluster CIDRs/domains).
- **Mirror registries / IDMS / ITMS** for disconnected environments.
- **IPsec encryption** (node-to-node encryption of pod traffic, `ipsecConfig`) when the underlay is untrusted.
- **Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`) 🔖 as Ingress successor.
- **Service Mesh / Istio (OpenShift Service Mesh)**: L7 mTLS, traffic splitting, and its own gateways.
- **BGP / FRR integration** (`RouteAdvertisements`, FRR-K8s) 🔖: advertise pod/UDN networks to physical routers.
- **ExternalIPs, `Ingress` objects, `Route` annotations** (timeouts, rate limiting, IP allowlist `haproxy.router.openshift.io/ip_whitelist`).
- **Router tuning:** `maxConnections`, `tuningOptions`, access logging, HTTP/2, header policies, mTLS (`clientTLS`), WAF (via external).
- **Certificates:** default wildcard cert for `*.apps`, per-route certs, cert-manager operator.
- **NTP/chrony, DNS, load balancer health checks** (API `/readyz`, router `/healthz`:1936).
- **Bonding modes & LACP**: 802.3ad needs switch config; active-backup needs none.
- **kube-proxy absence**: OVN-K does Service LB; `iptables` mostly absent for services.
- **`NodePort` range and `ExternalTrafficPolicy`**, session affinity.
- **Whereabouts** (IPAM), **kubemacpool** (MAC pool for VMs), **ptp/PTP operator** (time for telco), **SR-IOV**, **DPDK**.
- **Network policy for host-network & `NetworkPolicy` limits** (no L7, no FQDN in standard NP; use EgressFirewall for DNS names).
- **Hosted control planes / HyperShift** and **single-node/MicroShift** have different network layouts (not our case).
- **Windows containers, IPv6, dual-stack**.
- **Capacity limits**: pods per node (250 default), conntrack table size, ARP/neighbor table, VIP failover time.

---

## 27. Glossary and oc cheat sheet

| Term | Meaning |
|---|---|
| **CNI** | Container Network Interface plugin standard |
| **Multus** | Meta-CNI for multiple pod interfaces |
| **NAD** | NetworkAttachmentDefinition: describes a secondary network |
| **UDN / CUDN** | (Cluster)UserDefinedNetwork: OVN-native isolated/primary/secondary network |
| **NNCP / NNS / NNCE** | NMState desired / observed / per-node result |
| **OVN / OVS** | Open Virtual Network (logical) / Open vSwitch (data plane) |
| **Geneve** | Tunnel encapsulation, UDP 6081 |
| **Localnet** | OVN network bridged to a physical network (VLAN) |
| **Bridge mapping** | Maps a logical physnet name to a host OVS bridge |
| **VIP** | Virtual IP (keepalived/MetalLB) |
| **Route / Ingress / Gateway** | L7 publishing objects |
| **IngressController** | Operator-managed HAProxy router set (shard) |
| **EgressIP / EgressFirewall** | Fixed source IP / outbound filter |
| **ANP / BANP** | AdminNetworkPolicy / BaselineAdminNetworkPolicy |
| **SNAT / DNAT** | Source / Destination NAT |
| **MTU** | Maximum transmission unit |
| **DMZ / MZ** | Demilitarized (exposed) zone / Management or internal (trusted) zone |
| **SR-IOV / VF / PF** | Hardware NIC virtualization: Virtual / Physical Function |

```bash
# cluster network config & health
oc get network.config cluster -o yaml
oc get network.operator cluster -o yaml
oc get co network dns ingress
# OVN / nodes
oc -n openshift-ovn-kubernetes get pods -o wide
oc debug node/worker1 -- chroot /host ip -br a
# services / DNS / routes
oc get svc,endpointslice -n <ns>
oc get routes -A
oc get ingresscontroller -A
oc -n openshift-dns get pods -o wide
# policy
oc get networkpolicy,adminnetworkpolicy,baselineadminnetworkpolicy -A
oc get egressip,egressfirewall -A
# secondary networks / host config
oc get net-attach-def -A
oc get userdefinednetwork -A; oc get clusteruserdefinednetwork
oc get nncp,nnce,nns
# MetalLB
oc -n metallb-system get ipaddresspool,l2advertisement,bgppeer
# MTU test between nodes
oc debug node/node1 -- chroot /host ping -M do -s 1372 <other-node-ip>
```

---
*End of guide. Validate version-sensitive YAML (🔖) against your OpenShift release documentation before applying in production.*
