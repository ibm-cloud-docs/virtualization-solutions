---
copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: VPC MAC learning, custom MAC address, KubeVirt MAC, VNI MAC address, Localnet MAC, OVN-Kubernetes MAC spoofing, OpenShift Virtualization advanced networking

subcollection: virtualization-solutions

content-type: tutorial
services: openshift
account-plan: paid
completion-time: 15m
---

{{site.data.keyword.attribute-definition-list}}

# VPC MAC learning — using the VNI-assigned MAC in a VM
{: #advanced-networking-vpc-mac-learning}
{: toc-content-type="tutorial"}
{: toc-services="openshift"}
{: toc-completion-time="15m"}

Configure a Localnet-attached KubeVirt virtual machine (VM) to present the exact MAC address that IBM Cloud VPC assigned to its Virtual Network Interface (VNI).
{: shortdesc}

When a VNI is created in {{site.data.keyword.cloud_notm}} VPC, the platform assigns it a MAC address automatically. By default, a Localnet-attached KubeVirt VM uses whatever MAC OVN-Kubernetes assigns to the logical switch port — not the VNI's MAC.

For most workloads this is fine. However, some scenarios require the VM to present the exact MAC the VPC assigned to the VNI:

- The upstream physical switch or router has a static ARP entry for the VNI MAC (common in enterprise on-ramp configurations).
- A VPC security group rule is pinned to the VNI MAC.
- The workload runs a protocol such as VRRP or HSRP where the MAC must match a well-known or pre-registered value.
- The application performs MAC-based licensing.

## Before you begin
{: #advanced-networking-vpc-mac-learning-prereqs}

- A {{site.data.keyword.redhat_openshift_notm}} cluster on {{site.data.keyword.cloud_notm}} with OpenShift Virtualization installed.
- A Localnet CUDN and VNI already created and attached to the cluster.
- The {{site.data.keyword.cloud_notm}} CLI installed and logged in with the `vpc-infrastructure` plug-in.

## Retrieving the VNI MAC address
{: #advanced-networking-vpc-mac-learning-get-mac}
{: step}

Every VNI has a `mac_address` field set by {{site.data.keyword.cloud_notm}} at creation time. Retrieve the MAC and primary IP for a single VNI:

```sh
ibmcloud is virtual-network-interface <vni-name-or-id> --output json \
  | jq '.primary_ip.address, .mac_address'
```
{: pre}

Example output:

```text
"10.123.4.11"
"02:00:3a:1b:4c:5d"
```
{: screen}

For deployments with many VMs, retrieve all VNI MACs in one call:

```sh
ibmcloud is virtual-network-interfaces --output json | \
  jq -r '.[] | [.name, .primary_ip.address, .mac_address] | @tsv'
```
{: pre}

Example output:

```text
rip-web-01-zone1-vm-prod-123    10.123.4.11    02:00:3a:1b:4c:5d
rip-web-02-zone1-vm-prod-123    10.123.4.12    02:00:3a:1b:4c:5e
rip-db-01-zone1-vm-db-124       10.123.5.11    02:00:3a:1b:4d:60
```
{: screen}

Pipe this into a templating step (Ansible, Helm, or kustomize) to populate `macAddress` fields automatically during VM manifest generation.

## Setting the MAC address in the VM manifest
{: #advanced-networking-vpc-mac-learning-set-mac}
{: step}

Specify the VNI's MAC address in the VM interface definition using `macAddress`. OVN-Kubernetes programs the logical switch port with this MAC instead of generating one:

```yaml
devices:
  interfaces:
    - model: virtio
      name: localnet
      bridge: {}
      macAddress: "02:00:3a:1b:4c:5d"   # must match the VNI mac_address
```
{: codeblock}

Full VM interface and network block:

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          interfaces:
            - model: virtio
              name: localnet
              bridge: {}
              macAddress: "02:00:3a:1b:4c:5d"
      networks:
        - name: localnet
          multus:
            networkName: vlan123-prod
```
{: codeblock}

## Considerations
{: #advanced-networking-vpc-mac-learning-notes}

- The MAC set in `macAddress` must be unique within the VNI's subnet. {{site.data.keyword.cloud_notm}} VNI MACs are guaranteed unique within the VPC.
- If you set a MAC that does not match the VNI, VPC MAC spoofing protection (`allow-ip-spoofing: false` on the VNI) drops the frames. Either set the VM MAC to match the VNI exactly, or disable spoofing protection on that VNI:

   ```sh
   ibmcloud is vni-update <id> --allow-ip-spoofing true
   ```
   {: pre}

- KubeVirt validates that `macAddress` follows the `xx:xx:xx:xx:xx:xx` format. {{site.data.keyword.cloud_notm}} VNI MACs always use that format.
