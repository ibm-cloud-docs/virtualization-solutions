---
copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: layer 2 secondary IPAM, OVN-Kubernetes IPAM, APIPA overlay, persistent IPAM, CUDN Layer2, KubeVirt network IPAM, OpenShift Virtualization advanced networking

subcollection: virtualization-solutions

content-type: tutorial
services: openshift
account-plan: paid
completion-time: 30m
---

{{site.data.keyword.attribute-definition-list}}

# Layer 2 secondary network with and without IPAM
{: #advanced-networking-layer2-ipam}
{: toc-content-type="tutorial"}
{: toc-services="openshift"}
{: toc-completion-time="30m"}

Configure a Layer 2 secondary network in {{site.data.keyword.redhat_openshift_notm}} Virtualization with either in-guest addressing (IPAM disabled) or OVN-Kubernetes managed persistent addressing (IPAM enabled).
{: shortdesc}

A Layer 2 secondary network supports two IPAM modes. The choice decides how IP addresses are assigned to virtual machine (VM) interfaces on the overlay.

| | IPAM disabled (`mode: Disabled`) | IPAM persistent (`lifecycle: Persistent`) |
|---|---|---|
| Address assignment | In-guest (`nmcli`, cloud-init) | OVN-Kubernetes (automatic) |
| Address retention across restarts | Manual | Guaranteed |
| Subnet must be declared in CUDN | No | Yes |
| Supports non-IP traffic | Yes | No |
| Supports APIPA or custom ranges | Yes | Only declared subnet |
{: caption="IPAM mode comparison for Layer 2 secondary networks" caption-side="bottom"}

## Before you begin
{: #advanced-networking-layer2-ipam-prereqs}

- A {{site.data.keyword.redhat_openshift_notm}} cluster on {{site.data.keyword.cloud_notm}} with bare-metal worker nodes and OpenShift Virtualization installed.
- Review [{{site.data.keyword.openshiftlong_notm}} OVN UDN/CUDN network prerequisites](/docs/virtualization-solutions?topic=virtualization-solutions-udn-prerequisites) before you begin.
- The `oc` CLI installed and logged in to the target cluster.

## IPAM disabled: in-guest address management
{: #advanced-networking-layer2-ipam-disabled}

OVN-Kubernetes does not manage addresses. Each VM configures its own IP at boot using cloud-init `nmcli`, a static NetworkManager profile, or an in-guest DHCP server. Use this mode when:

- You want full control over addressing, for example APIPA `169.254.x.x` or RFC 1918 ranges that do not match any VPC subnet.
- You run your own DHCP server VM on the overlay.
- The overlay carries non-IP traffic, for example raw Ethernet frames between network appliances.

### Example: PostgreSQL replication on APIPA
{: #advanced-networking-layer2-ipam-disabled-example}

Two VMs in the namespace `bird` run PostgreSQL. Each VM has a Localnet interface for database traffic and a Layer 2 secondary interface for replication. With IPAM disabled, OVN-Kubernetes places no limit on the addressing scheme, so APIPA (`169.254.0.0/16`) works without any additional configuration.

```text
 Prod        Prod
   |           |
 [vm1]       [vm2]
   |___repl____|
```
{: screen}

**Step 1.** Create the namespace.

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: bird
```
{: codeblock}

**Step 2.** Create the Localnet CUDN for production traffic. This example uses network name `blue-net`, subnet `10.100.0.0/24`, and VLAN 210.

```yaml
---
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: "blue-net"
spec:
  namespaceSelector:
    matchExpressions:
    - key: kubernetes.io/metadata.name
      operator: In
      values:
      - "bird"
  network:
    topology: Localnet
    localnet:
      role: "Secondary"
      physicalNetworkName: "vpc-vlans"
      ipam:
        mode: Disabled
      vlan:
        mode: Access
        access:
          id: 210
```
{: codeblock}

**Step 3.** Create the Layer 2 secondary CUDN for replication. Network name `blue-repl`, addressing `169.254.0.0/16` (any scheme works with IPAM disabled).

```yaml
---
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: blue-repl
spec:
  namespaceSelector:
    matchExpressions:
    - key: kubernetes.io/metadata.name
      operator: In
      values:
        - bird
  network:
    topology: Layer2
    layer2:
      role: Secondary
      ipam:
        mode: Disabled
```
{: codeblock}

**Step 4.** Create the two Fedora VMs, each attached to `blue-net` (`eth0`) and `blue-repl` (`eth1`). Set the replication address inside each VM with `nmcli`:

```sh
# vm1                                    # vm2
nmcli con add type ethernet ifname eth1 con-name eth1
nmcli con mod eth1 ipv4.method manual ipv4.addresses 169.254.1.11/16   # vm2: 169.254.1.12/16
nmcli con mod eth1 ipv6.method ignore
nmcli con up eth1
```
{: pre}

The production address on `eth0` comes from the VPC subnet. It must match the reserved IP on the VNI. For more information, see [Localnet UDN examples for Red Hat OpenShift Virtualization](/docs/virtualization-solutions?topic=virtualization-solutions-localnet-udn-examples).

**Step 5.** Check replication connectivity from `vm1`:

```sh
ping -c 3 169.254.1.12
```
{: pre}

Point PostgreSQL replication (`primary_conninfo`) at `169.254.1.x` so replication stays off the production network.

## IPAM enabled: persistent OVN-Kubernetes addressing
{: #advanced-networking-layer2-ipam-persistent}

OVN-Kubernetes assigns addresses from the declared subnet and retains them across VM restarts. A VM always gets the same IP address. Use this mode for automatic addressing without managing IPs manually.

Apply the following CUDN to create an overlay with OVN-Kubernetes managed addressing:

```yaml
---
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: overlay-with-ipam
spec:
  namespaceSelector:
    matchExpressions:
    - key: kubernetes.io/metadata.name
      operator: In
      values:
        - myapp
  network:
    topology: Layer2
    layer2:
      role: Secondary
      subnets:
        - 10.50.0.0/24
      ipam:
        lifecycle: Persistent
```
{: codeblock}

With `lifecycle: Persistent`, OVN-Kubernetes configures the VM's interface automatically. That NIC requires no `nmcli` or cloud-init network configuration.

The subnet must be declared in the CUDN when you use `lifecycle: Persistent`. OVN-Kubernetes only assigns addresses from the declared subnet, so APIPA and custom ranges outside that subnet are not available in this mode.
{: note}
