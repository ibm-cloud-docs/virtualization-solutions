---
copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: ALB load balancer OpenShift Virtualization, VPC Application Load Balancer, Localnet VM backend, IBM Cloud ALB, KubeVirt VPC ALB, OpenShift Virtualization advanced networking

subcollection: virtualization-solutions

content-type: tutorial
services: openshift
account-plan: paid
completion-time: 30m
---

{{site.data.keyword.attribute-definition-list}}

# VPC Application Load Balancer with Localnet-attached VMs
{: #advanced-networking-alb-load-balancer}
{: toc-content-type="tutorial"}
{: toc-services="openshift"}
{: toc-completion-time="30m"}

Use an {{site.data.keyword.cloud_notm}} VPC Application Load Balancer (ALB) to distribute traffic to Localnet-attached virtual machines (VMs) in {{site.data.keyword.redhat_openshift_notm}} Virtualization.
{: shortdesc}

{{site.data.keyword.cloud_notm}} VPC Application Load Balancers can distribute traffic to Localnet-attached VMs running in ROKS OpenShift Virtualization. Because the VMs have real VPC reserved IPs (not pod IPs), the ALB backend pool members are addressed directly by the VPC subnet IP — no NodePort or Ingress controller is needed.

The following diagram shows the architecture:

```text
Internet / VPC clients
        │
  [VPC ALB — pool: 10.200.0.11, 10.200.0.12]
        │                │
   [rsync-vm01]     [rsync-vm02]
   eth0: 10.200.0.11   eth0: 10.200.0.12
   (Localnet VLAN 200, VPC subnet 10.200.0.0/24)
```
{: screen}

The ALB health-checks each VM's IP directly. Traffic is forwarded to whichever backend members pass the health check.

## Before you begin
{: #advanced-networking-alb-prereqs}

- A VPC subnet (`10.200.0.0/24`) with VNIs attached to the cluster on VLAN 200.
- A Localnet CUDN named `vlan200-app` bound to namespace `app-ns`.
- VMs with `eth0` statically assigned from the VPC subnet using `nmcli`.
- The VPC default security group (or a custom security group on the VNIs) must allow traffic on the health-check port from the ALB's source IPs (`10.200.0.0/24` and the ALB's private IPs).
- The {{site.data.keyword.cloud_notm}} CLI installed and logged in with the `vpc-infrastructure` plug-in.

## Creating the Application Load Balancer
{: #advanced-networking-alb-create}
{: step}

```sh
ibmcloud is load-balancer-create app-alb application \
  --subnets <subnet-id-of-10.200.0.0/24> \
  --resource-group-name Default
```
{: pre}

Capture the ALB ID:

```sh
ALB_ID=$(ibmcloud is load-balancers --output json | \
  jq -r '.[] | select(.name=="app-alb") | .id')
```
{: pre}

## Creating the backend pool
{: #advanced-networking-alb-pool}
{: step}

```sh
ibmcloud is load-balancer-pool-create ${ALB_ID} \
  app-pool round_robin http \
  --health-monitor-type http \
  --health-monitor-url / \
  --health-monitor-port 80 \
  --health-monitor-delay 5 \
  --health-monitor-retries 2 \
  --health-monitor-timeout 2
```
{: pre}

Capture the pool ID:

```sh
POOL_ID=$(ibmcloud is load-balancer-pools ${ALB_ID} --output json | \
  jq -r '.[] | select(.name=="app-pool") | .id')
```
{: pre}

## Adding VM backend members
{: #advanced-networking-alb-members}
{: step}

```sh
# rsync-vm01
ibmcloud is load-balancer-pool-member-create ${ALB_ID} ${POOL_ID} \
  80 10.200.0.11

# rsync-vm02
ibmcloud is load-balancer-pool-member-create ${ALB_ID} ${POOL_ID} \
  80 10.200.0.12
```
{: pre}

## Creating the listener
{: #advanced-networking-alb-listener}
{: step}

```sh
ibmcloud is load-balancer-listener-create ${ALB_ID} \
  80 http --default-pool ${POOL_ID}
```
{: pre}

## Verifying the setup
{: #advanced-networking-alb-verify}
{: step}

```sh
# Get the ALB's private hostname
ibmcloud is load-balancer ${ALB_ID} --output json | jq -r '.hostname'

# Test from a VM or jump host in the same VPC
curl -sv http://<alb-hostname>/
```
{: pre}

## Considerations
{: #advanced-networking-alb-notes}

- The VMs' VNI security group must allow inbound TCP on the application port (80 or 443) from the ALB subnet source range and health-check source IPs. {{site.data.keyword.cloud_notm}} ALBs use the subnet CIDR as the health-check source by default.
- The ALB does not require the VMs to be registered as Kubernetes Services or Endpoints. The backend members are plain VPC IP addresses.
- For HTTPS termination, attach a certificate from {{site.data.keyword.cloud_notm}} Secrets Manager to the listener and use port 443.
- To use a public ALB (internet-facing), add `--public` to the `load-balancer-create` command and ensure the subnet has a Public Gateway.
