---
copyright:
  years: 2026, 2026
lastupdated: "2026-12-09"

keywords: network disaster recovery, SMBIOS site detection, ACM DR failover, KubeVirt SMBIOS, OpenShift Virtualization DR, multi-site networking, NetworkManager dispatcher

subcollection: virtualization-solutions

content-type: tutorial
services: openshift
account-plan: paid
completion-time: 45m
---

{{site.data.keyword.attribute-definition-list}}

# Network DR — SMBIOS site detection for OpenShift Virtualization
{: #advanced-networking-dr-smbios}
{: toc-content-type="tutorial"}
{: toc-services="openshift"}
{: toc-completion-time="45m"}

Configure virtual machines (VMs) in a disaster recovery (DR) policy to automatically detect which site they booted on using the SMBIOS `family` string and self-configure their network accordingly.
{: shortdesc}

VMs in a DR policy must apply a different network configuration depending on which site they boot in. Two clusters — **site-a** and **site-b** — use different VPC subnets. When Red Hat Advanced Cluster Management (ACM) DR fails a workload over, each VM reads an SMBIOS `family` string to identify the current site and self-configures its network. No manual reconfiguration is needed.

## Before you begin
{: #advanced-networking-dr-smbios-prereqs}

- Two {{site.data.keyword.redhat_openshift_notm}} clusters on {{site.data.keyword.cloud_notm}} configured as ACM DR sites.
- OpenShift Virtualization installed on both clusters.
- Both sites use the same VLAN ID but different VPC subnets for the failover network.
- The `oc` CLI installed and logged in.

## How SMBIOS site identification works
{: #advanced-networking-dr-smbios-how}

ROKS sets the SMBIOS `family` string automatically, cluster-wide. All VMs on the cluster see the same value — no per-VM configuration is needed. The format is:

```text
<zone-id> <cluster-id> <cluster-name>
```
{: screen}

For example:
- site-a cluster `d9vkl6pz08c6n5gt7k1g` → `br-sao d9vkl6pz08c6n5gt7k1g sao-br-site-a`
- site-b cluster `d9vknjnz0g7bh4k2a880` → `br-sao d9vknjnz0g7bh4k2a880 sao-br-site-b`

Read the live value with:

```sh
oc get kubevirt -n openshift-cnv kubevirt-kubevirt-hyperconverged \
  -o jsonpath='{.spec.configuration.smbios.family}'
```
{: pre}

Inside a running VM (Linux):

```sh
cat /sys/class/dmi/id/product_family
# → br-sao d9vkl6pz08c6n5gt7k1g sao-br-site-a
```
{: pre}

Inside a running VM (Windows):

```powershell
(Get-CimInstance -ClassName Win32_ComputerSystem).SystemFamily
```
{: pre}

## Design: site-a is persistent, site-b is runtime-only
{: #advanced-networking-dr-smbios-design}

The key design principle is that site-a is the VM's own persistent config — cloud-init writes it to disk once and nothing else touches it. The site-b address is applied at runtime only and is never saved to disk. This means:

- A VM that boots on site-a uses its saved cloud-init address automatically.
- A VM that boots on site-b has the site-b script apply a different address in the live network stack only.
- A VM that fails back to site-a boots with its saved site-a address again — nothing needs to detect or undo the site-b change.

| | site-a | site-b |
|---|---|---|
| Set by | cloud-init `networkData` (written to disk) | Script at boot — runtime only |
| Saved to disk | Yes | No |
| Requires SMBIOS detection | No | Yes — checks SMBIOS `family` |
{: caption="Site-a and site-b address management comparison" caption-side="bottom"}

The following diagram shows the two-site architecture:

```text
IBM Cloud VPC site-a                   IBM Cloud VPC site-b
  Subnet: 10.14.0.0/24  vlan 120         Subnet: 10.15.0.0/24  vlan 120
    web01: 10.14.0.100                     web01: 10.15.0.100
    db01:  10.14.0.110                     db01:  10.15.0.110

ROKS cluster d9vkl6pz08c6n5gt7k1g      ROKS cluster d9vknjnz0g7bh4k2a880
  SMBIOS: br-sao d9vkl6pz08c6n5gt7k1g    SMBIOS: br-sao d9vknjnz0g7bh4k2a880
  VMs running (normal)                    VMs started here on ACM DR failover
```
{: screen}

On failover, ACM restarts the VMs on site-b. The SMBIOS family changes. The site-b detection scripts fire at first boot and apply the site-b IPs at runtime.

## Configuring Linux VMs with a NetworkManager dispatcher script
{: #advanced-networking-dr-smbios-linux}
{: step}

Deploy the following script as `/etc/NetworkManager/dispatcher.d/10-site-config` with execute permission. NetworkManager calls it on every interface event.

Three conditions must all hold before the script does anything:
1. Action is `up`.
2. Interface matches `en*` or `eth*` (ignores `lo` and other non-Ethernet interfaces).
3. `/sys/class/dmi/id/product_family` contains the site-b cluster ID.

When all three conditions hold, `nmcli device modify` changes the live device address without saving a profile — so the site-a profile remains on disk unchanged.

Match only the cluster ID portion of the family string (for example `d9vknjnz0g7bh4k2a880`), not the full string. This keeps the cloud-init `userData` well below KubeVirt's 2048-byte limit.
{: note}

```bash
#!/bin/bash
# /etc/NetworkManager/dispatcher.d/10-site-config
# site-b only: site-a is the persistent profile from cloud-init

[ "$2" = "up" ] || exit 0
case "$1" in en*|eth*) ;; *) exit 0 ;; esac

case "$(tr -d ' \r\n' < /sys/class/dmi/id/product_family)" in
  *d9vknjnz0g7bh4k2a880*) ;;
  *) exit 0 ;;
esac

nmcli device modify "$1" ipv4.method manual \
  ipv4.addresses "10.15.0.100/24" \
  ipv4.gateway   "10.15.0.1" \
  ipv4.dns       "161.26.0.7 161.26.0.8"
```
{: codeblock}

The site-a address is written by cloud-init `networkData` as a persistent NetworkManager profile:

```yaml
# cloud-init networkData (version 2) — site-a persistent profile
version: 2
ethernets:
  enp1s0:
    addresses: ["10.14.0.100/24"]
    routes:
      - to: 0.0.0.0/0
        via: "10.14.0.1"
    nameservers:
      addresses: [161.26.0.7, 161.26.0.8]
```
{: codeblock}

## Configuring Windows VMs with a PowerShell startup task
{: #advanced-networking-dr-smbios-windows}
{: step}

Save the following script as `C:\site-detect\set-site-ip.ps1`. Register it once as a Scheduled Task that runs as `SYSTEM` at startup. The script:

1. Exits immediately if the SMBIOS `SystemFamily` does not contain the site-b cluster ID — so on site-a the script is a no-op.
2. Polls for an Up adapter (up to 60 seconds) before proceeding.
3. Removes the current default route and IPv4 address from the ActiveStore only (not the persistent store) — so the site-a address is unchanged on disk.
4. Sets the site-b address in the ActiveStore only.

```powershell
# C:\site-detect\set-site-ip.ps1
if ((Get-CimInstance Win32_ComputerSystem).SystemFamily -notlike '*d9vknjnz0g7bh4k2a880*') { exit 0 }

# Wait up to 60 s for an Up adapter
for ($i = 0; $i -lt 30 -and !($n = Get-NetAdapter | Where { $_.Status -eq 'Up' } | Select -First 1); $i++) {
    Start-Sleep 2
}
if (!$n) { exit 1 }

# Apply site-b address in the ActiveStore only (not saved)
Remove-NetRoute -InterfaceAlias $n.Name -DestinationPrefix 0.0.0.0/0 `
    -PolicyStore ActiveStore -Confirm:$false -ErrorAction SilentlyContinue
Get-NetIPAddress -InterfaceAlias $n.Name -AddressFamily IPv4 `
    -PolicyStore ActiveStore | Remove-NetIPAddress `
    -PolicyStore ActiveStore -Confirm:$false -ErrorAction SilentlyContinue
New-NetIPAddress -InterfaceAlias $n.Name -IPAddress 10.15.0.110 `
    -PrefixLength 24 -DefaultGateway 10.15.0.1 `
    -PolicyStore ActiveStore -Confirm:$false
```
{: codeblock}

The site-a address is set once by cloud-init `runcmd` as a normal persistent static address (no PolicyStore qualifier — defaults to `PersistentStore`):

```powershell
# cloud-init runcmd — site-a persistent address (run once at first boot)
$n = Get-NetAdapter | Where { $_.Status -eq 'Up' } | Select -First 1
New-NetIPAddress -InterfaceAlias $n.Name -IPAddress 10.14.0.110 -PrefixLength 24 -DefaultGateway 10.14.0.1
Set-DnsClientServerAddress -InterfaceAlias $n.Name -ServerAddresses ('161.26.0.7','161.26.0.8')
```
{: codeblock}

Register the scheduled task once from an elevated prompt:

```powershell
$a = New-ScheduledTaskAction -Execute "powershell.exe" `
         -Argument "-NonInteractive -File C:\site-detect\set-site-ip.ps1"
$t = New-ScheduledTaskTrigger -AtStartup
Register-ScheduledTask -TaskName "SiteNetworkConfig" -Action $a -Trigger $t `
    -RunLevel Highest -User "SYSTEM" -Force
```
{: codeblock}

The task runs as `SYSTEM` with elevated privileges. Register it once — cloud-init `runcmd` can do this on first boot automatically.
{: note}
