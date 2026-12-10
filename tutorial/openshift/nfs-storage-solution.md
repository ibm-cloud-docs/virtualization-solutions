---

copyright:
  years: 2026
lastupdated: "2026-12-10"

keywords: NFS storage OpenShift Virtualization IBM Cloud, IBM Cloud File Storage VPC OpenShift, configure NFS persistent volumes OpenShift IBM Cloud, File Storage for VPC virtualization, OpenShift Virtualization NFS storage class, live migration NFS IBM Cloud, ReadWriteMany storage OpenShift IBM Cloud, NFS StorageClass ROKS, File Storage VPC OpenShift Virtualization IBM Cloud, persistent volumes NFS OpenShift IBM Cloud

subcollection: virtualization-solutions

content-type: tutorial
services: OpenShift Virtualization, VMWare
account-plan: paid
completion-time: 60m

---

{{site.data.keyword.attribute-definition-list}}

# IBM Cloud File Storage for Red Hat OpenShift Virtualization
{: #file-storage-vpc-virtualization}
{: toc-content-type="tutorial"}
{: toc-services="OpenShift Virtualization, VMWare"}
{: toc-account-plan="paid"}
{: toc-completion-time="60m"}

Configure {{site.data.keyword.cloud_notm}} File Storage for VPC as persistent storage for {{site.data.keyword.redhat_openshift_notm}} Virtualization VMs, with `StorageClass` objects and live migration support.
{: shortdesc}

Explore the sections to access the guide:

- [Product overview and planning information](#product-overview-and-planning-information): Understand {{site.data.keyword.cloud_notm}} File Storage for VPC capabilities, profiles, IOPS relationships, and storage concepts
- [Installation and configuration](#installation-and-configuration): Install the add-on, configure the default `VolumeSnapshotClass`, and create a virtual machine
- [Additional configuration scenarios](#additional-configuration-scenarios): Prepare a cluster, switch the default storage classes, configure VM persistent state, and configure the host-assisted clone strategy
- [Managing and protecting VMs and storage](#managing-vms-and-storage): Use different storage classes for VM disks, adjust file storage, migrate VMs live, and protect data with snapshots, replication, and backups
- [Monitoring and troubleshooting](#monitoring-troubleshooting): Monitor file storage and resolve common issues
- [Best practices and recommendations](#best-practices): Follow recommended practices for `StorageClass` selection, capacity planning, and security
- [Migration from VMware](#vmware-migration): Compare VMware vSphere storage concepts with File Storage on {{site.data.keyword.redhat_openshift_notm}} Virtualization

## Product overview and planning information
{: #product-overview-and-planning-information}

{{site.data.keyword.cloud_notm}} File Storage for VPC delivers persistent, network-attached NFS storage that is designed to provide scalable and resilient shared file systems for virtual machines running on {{site.data.keyword.redhat_openshift_notm}} Virtualization.

### Key benefits
{: #key-benefits}

- Network File System (NFS)-based shared storage. Network-attached file storage is accessible across multiple zones and virtual server instances within your Virtual Private Cloud (VPC).
- Native {{site.data.keyword.redhat_openshift_notm}} integration. Full integration with Kubernetes&reg; `PersistentVolumeClaim` objects (PVCs) through the {{site.data.keyword.cloud_notm}} File Storage for VPC Container Storage Interface (CSI) driver.
- Managed service. This fully managed {{site.data.keyword.cloud_notm}} service includes automated provisioning and lifecycle management and can help ensure storage resiliency if hardware failures occur.
- Pay-as-you-go pricing. Pay for file share storage capacity and performance with no additional licensing fees.
- Flexible performance tiers. Multiple IOPS options are available to match workload requirements.
- Kubernetes snapshot support. Kubernetes PVC snapshots are supported for data protection and recovery, so backup tools can use them.
- Storage efficiency. Ordered capacity is fully allocated with no overprovisioning or increase in reservations.
- Capacity expansion. File storage capacity can expand dynamically to match workload demands.
- Managed add-on. Install and update the {{site.data.keyword.cloud_notm}} File Storage for VPC cluster add-on by using the {{site.data.keyword.cloud_notm}} console or CLI.
- Replication capabilities. Zone-to-zone replication is available for disaster recovery scenarios through the {{site.data.keyword.cloud_notm}} VPC portal, not from the {{site.data.keyword.redhat_openshift_notm}} cluster.

### IBM Cloud File Storage for VPC overview
{: #file-storage-for-vpc-overview}

{{site.data.keyword.filestorage_vpc_full}} provides NFS-based file storage services within the VPC Infrastructure. File shares provide network-accessible storage that allows multiple clients to access the same folders and files simultaneously.
For more information and considerations, see [Enabling the {{site.data.keyword.cloud_notm}} File Storage for VPC cluster add-on](/docs/openshift?topic=openshift-storage-file-vpc-install).

{{site.data.keyword.redhat_openshift_notm}} on {{site.data.keyword.cloud_notm}} provides predefined `StorageClass` objects that specify the type of {{site.data.keyword.filestorage_vpc_full_notm}} to provision, including available size, IOPS, file system, and retention policy.

### File storage profiles for Red Hat Openshift Virtualization
{: #file-storage-profiles}

For {{site.data.keyword.redhat_openshift_notm}} Virtualization workloads, use zonal file shares, which are designed to balance performance, cost, and reliability for virtual machine storage.

#### Zonal file shares
{: #zonal-file-shares}

Zonal file shares store data in a single availability zone while providing cross-zone accessibility through virtual network interface (VNI) and security group integration.

For more information about zonal file shares, see [Zonal file share overview](/docs/vpc?topic=vpc-file-storage-vpc-about&interface=ui#zonal-file-storage-overview).

#### IOPS and capacity relationship for zonal file shares
{: #iops-capacity}

{{site.data.keyword.filestorage_vpc_full_notm}} has specific IOPS ranges based on share size for zonal file shares (dp2 profile). The relationship between capacity and IOPS must be valid according to the dp2 profile specifications.

If you provision a PVC with an invalid capacity or IOPS combination, the PVC fails with an error like:
{: important}

```log
failed to provision volume with StorageClass "ibmc-vpc-file-3000-iops":
rpc error: code = InvalidArgument desc = {RequestID: xxx,
BackendError: {Code:shares_profile_capacity_iops_invalid,
Description:The capacity or IOPS specified in the request is not valid for the 'dp2' profile}}
```
{: screen}

To avoid this error, use a `StorageClass` that rounds up the PVC capacity to the minimum for the IOPS tier. For more information, see [Using `StorageClass` objects that round up capacity for IOPS](#capacity-roundoff-for-iops).
{: tip}

For more information about the zonal file shares profile and a detailed table with the required minimum size per IOPS range, see [Zonal availability profile](/docs/vpc?topic=vpc-file-storage-profiles&interface=ui#dp2-profile).

### Considerations
{: #considerations}

Before you deploy {{site.data.keyword.filestorage_vpc_full_notm}} for virtualization workloads, review the following considerations:

#### Capacity and size limits
{: #capacity-limits}

{{site.data.keyword.cloud_notm}} VPC File Storage has specific capacity limits, IOPS scaling requirements, and quotas that apply to file shares, mount targets, and snapshots. These limits can change as the service evolves.

For current information about:

- File share capacity and IOPS limits. See [About File Storage for VPC](/docs/vpc?topic=vpc-file-storage-vpc-about&interface=ui).
- Quotas and service limits. See [Quotas and service limits](/docs/vpc?topic=vpc-quotas#file-storage-quotas).
- Snapshot capabilities and limits. See [About File Storage for VPC snapshots](/docs/vpc?topic=vpc-fs-snapshots-about&interface=ui).

To increase a quota for a particular resource, [contact support](/docs/vpc?topic=vpc-quotas#file-storage-quotas).

#### Feature limitations
{: #feature-limitations}

- Encryption in transit. Not supported for NFS storage.
- PVC cloning. Not supported by the {{site.data.keyword.cloud_notm}} File Storage for VPC CSI driver at the Kubernetes level (`csi-clone`). CDI clones VM disks by using the snapshot or host-assisted clone strategy.
- Thin provisioning. Not supported.
- Advanced Cluster Management (ACM) Disaster Recovery. Not supported.

#### Resource group considerations
{: #resource-group}

Verify that your {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service cluster and VPC are part of the same resource group. If your cluster and VPC are in separate resource groups, you must create custom `StorageClass` objects and provide your VPC resource group ID.

For troubleshooting and fix information, see [Why does PVC creation fail for File Storage for VPC](/docs/containers?topic=containers-ts-storage-vpc-file-eit-pvc-fails).

#### Network and security
{: #network-security}

- File shares are provisioned in the `kube-<clusterID>` security group by default.
- Pods can access file shares across nodes and zones within the cluster.
- File shares are ordered based on worker node locations.

### Understanding storage concepts
{: #understanding-storage-concepts}

Before you configure {{site.data.keyword.cloud_notm}} File Storage for VPC for {{site.data.keyword.redhat_openshift_notm}} Virtualization, it is essential to understand the core storage concepts and how they work together in a {{site.data.keyword.redhat_openshift_notm}} cluster. These concepts are the fundamental building blocks that enable storage for both traditional Kubernetes workloads and virtual machines.

### Understanding storage classes and storage profiles
{: #storage-classes-and-profiles}

{{site.data.keyword.redhat_openshift_notm}} uses two complementary resources to manage storage: `StorageClass` objects for general Kubernetes storage provisioning, and `StorageProfile` objects for virtual machine-specific storage behaviors.

#### Storage classes
{: #storage-classes-concept}

A `StorageClass` is a Kubernetes resource that defines how storage is dynamically provisioned. Think of it as a template or blueprint for creating storage volumes.

Purpose
:   Defines the provisioner, parameters, and policies for creating `PersistentVolume` objects (PVs).

Scope
:   Kubernetes and {{site.data.keyword.redhat_openshift_notm}} cluster-wide resource.

Created by
:   {{site.data.keyword.cloud_notm}} (pre-defined) or cluster administrators (custom).

Used for
:   Specifying storage requirements when you create `PersistentVolumeClaim` objects (PVCs).

Example parameters
:   IOPS tier, profile type (`dp2`), reclaim policy, volume binding mode.

When you create a PVC and specify a `StorageClass`, Kubernetes uses that `StorageClass` to automatically provision the underlying storage (in this case, an {{site.data.keyword.cloud_notm}} File Share).

#### Storage profiles
{: #storage-profiles-concept}

A `StorageProfile` is a {{site.data.keyword.redhat_openshift_notm}} Virtualization (KubeVirt) resource that provides added metadata about how a `StorageClass` can be used for virtual machine workloads.

Purpose
:   Defines VM-specific storage capabilities and behaviors for a `StorageClass`.

Scope
:   {{site.data.keyword.redhat_openshift_notm}} Virtualization specific (not standard Kubernetes).

Created by
:   Automatically generated for each `StorageClass` by CDI.

Used for
:   Determining clone strategies, access modes, and volume modes for VM disks.

Example settings
:   Clone strategy (copy vs snapshot), access modes (`ReadWriteMany`), volume mode (`Filesystem`).

`StorageProfile` objects tell {{site.data.keyword.redhat_openshift_notm}} Virtualization how to handle VM disk operations like cloning, snapshotting, and live migration for each `StorageClass`.

A `StorageClass` defines how to provision storage, while a `StorageProfile` defines how virtual machines can use that storage.

The {{site.data.keyword.redhat_openshift_notm}} Virtualization Containerized Data Importer (CDI) automatically creates `StorageProfile` objects after you install the {{site.data.keyword.redhat_openshift_notm}} Virtualization operator. Whenever you create a new `StorageClass` in the cluster, CDI automatically generates a corresponding `StorageProfile`. In {{site.data.keyword.redhat_openshift_notm}} Virtualization 4.21.17 or later and 4.22.7 or later, CDI automatically recognizes the `vpc.file.csi.ibm.io` provisioner. CDI then populates the correct `claimPropertySets` for {{site.data.keyword.cloud_notm}} File Storage for VPC `StorageClass` objects, so no manual configuration is needed. If you use an earlier 4.21 or 4.22 version, you might need to configure the `StorageProfile` objects manually. For more information, see [StorageProfile is incomplete](#storageprofile-incomplete).
{: note}

### Understanding default storage class annotations
{: #default-storage-annotations}

{{site.data.keyword.redhat_openshift_notm}} clusters use two different default `StorageClass` annotations that serve distinct purposes. Understanding the difference between these annotations is critical for properly configuring storage for both traditional workloads and virtual machines.

#### Cluster default storage class
{: #cluster-default-annotation}

The cluster default `StorageClass` is identified by the `storageclass.kubernetes.io/is-default-class: "true"` annotation.

Purpose and usage:
{: #cluster-default-purpose}

- Kubernetes uses this `StorageClass` when you create a PVC without specifying a `StorageClass`.
- Applies to all workloads in the cluster (deployments, `StatefulSet` objects, stand-alone PVCs).
- Only one `StorageClass` in the cluster can have this annotation set to `true`.
- Automatically selected for general-purpose storage requests.

Example PVC that uses the cluster default `StorageClass`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-app-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  # No storageClassName specified - cluster default will be used
```
{: codeblock}

#### Red Hat Openshift Virtualization default storage class
{: #virtualization-default-annotation}

The {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass` is identified by the `storageclass.kubevirt.io/is-default-virt-class: "true"` annotation.

Purpose and usage:

- Used by the `Containerized Data Importer` (`CDI`) when you create boot volume golden images.
- Used by {{site.data.keyword.redhat_openshift_notm}} Virtualization for VM-related storage operations.
- Used when you create `DataVolume` or `DataSource` objects without specifying a `StorageClass`.
- Can coexist with the cluster default (a different `StorageClass` can have this annotation).

When it is used:

- Creating VM boot disk golden images in the `openshift-virtualization-os-images` namespace.
- Importing VM disk images through CDI.
- Creating `DataVolume` objects without an explicit `StorageClass` specification.
- Cloning VM disks when no `StorageClass` is specified.

#### Verifying default storage classes
{: #verify-defaults}

To check which `StorageClass` objects have default annotations:

```bash
oc get storageclass -o custom-columns='NAME:.metadata.name,CLUSTER-DEFAULT:.metadata.annotations.storageclass\.kubernetes\.io/is-default-class,VIRT-DEFAULT:.metadata.annotations.storageclass\.kubevirt\.io/is-default-virt-class'
```
{: codeblock}

Example output:

```text
NAME                              CLUSTER-DEFAULT   VIRT-DEFAULT
ibmc-vpc-file-500-iops            true              <none>
ibmc-vpc-file-1000-iops           <none>            true
ibmc-vpc-block-10iops-tier        <none>            <none>
```
{: screen}

#### Understanding minimum PVC size annotation
{: #minimum-pvc-size-concept}

The `cdi.kubevirt.io/minimumSupportedPvcSize` annotation is a `StorageProfile` setting that helps `CDI` provision PVCs with a minimum size that satisfies {{site.data.keyword.filestorage_vpc_full_notm}} IOPS and capacity requirements.

When `CDI` creates a PVC for a virtual machine through virtual machine creation, cloning, or `DataVolume` operations, it checks the `StorageProfile` for the `cdi.kubevirt.io/minimumSupportedPvcSize` annotation. If the requested PVC size is smaller than the minimum, `CDI` provisions the PVC with the minimum size instead.

This annotation applies only to PVC sizing decisions that CDI makes during supported {{site.data.keyword.redhat_openshift_notm}} Virtualization CDI operations. It does not affect manually created PVCs. If you create a PVC directly by using `oc create` or a YAML manifest, the annotation is ignored, and you must ensure that the capacity meets the IOPS requirements.

The annotation is also not applied to the temporary restore PVC that `CDI` creates during snapshot-based clone workflows. For that intermediate PVC, `CDI` preserves the restore size from the source `VolumeSnapshot` instead of using the minimum size from the target `StorageProfile`.

Example scenario:

- You create a boot image PVC from an `ibmc-vpc-file-500-iops` `StorageClass` with a size of 30 GiB.
- You use that boot image to create or clone a virtual machine into a target `StorageClass` with 3000 IOPS, such as `ibmc-vpc-file-3000-iops`.
- According to the [IOPS and capacity relationship table](#iops-capacity), 3000 IOPS requires a minimum of 80 GiB.
- During the snapshot-based clone workflow, CDI creates a temporary restore PVC from the `VolumeSnapshot`.
- That temporary PVC keeps the source snapshot size of 30 GiB instead of applying `cdi.kubevirt.io/minimumSupportedPvcSize: 80Gi` from the target `StorageProfile`.
- As a result, the workflow can fail because the temporary PVC size does not satisfy the minimum capacity that is required for the 3000 IOPS target `StorageClass`.

```log
(combined from similar events): failed to provision volume with StorageClass "ibmc-vpc-file-3000-iops": rpc error: code = InvalidArgument desc = {RequestID: bea20234-e6cb-490e-b1a2-e99292709f50 , BackendError: {Trace Code:, Code:shares_profile_capacity_iops_invalid, Description:The capacity or IOPS specified in the request is not valid for the 'dp2' profile, RC:400 Bad Request.Failed to create file share with the storage provider}, Action: Please provide valid parameters}
```
{: screen}

This behavior is expected with the current `CDI` logic for snapshot restore PVCs.
{: important}

To avoid this failure, use a `StorageClass` that rounds up the PVC capacity automatically, or use the host-assisted clone strategy. For more information, see [Using `StorageClass` objects that round up capacity for IOPS](#capacity-roundoff-for-iops) and [Configure the host-assisted clone strategy](#config-host-assisted-clone).

For the minimum size requirements per IOPS tier, refer to the [Zonal availability profile](/docs/vpc?topic=vpc-file-storage-profiles&interface=ui#dp2-profile) in the {{site.data.keyword.cloud_notm}} documentation.

#### Using `StorageClass` objects that round up capacity for IOPS
{: #capacity-roundoff-for-iops}

To avoid IOPS and capacity mismatches, use a `StorageClass` that rounds up capacity. When a PVC requests less capacity than the minimum for the IOPS tier, the provider rounds the capacity up to that minimum and creates the file share. If the requested capacity is equal to or larger than the minimum, the provider does not change it.

The {{site.data.keyword.cloud_notm}} File Storage for VPC add-on provides the following `StorageClass` objects that round up capacity:

- `ibmc-vpc-file-ocpvirt-1000-iops`
- `ibmc-vpc-file-ocpvirt-3000-iops`

These `StorageClass` objects include the `allowCapacityRoundoffForIops: 'true'` parameter. Other {{site.data.keyword.cloud_notm}} File Storage for VPC `StorageClass` objects, such as `ibmc-vpc-file-3000-iops`, do not round up capacity.

Verify that the `StorageClass` objects are available in your cluster:

```bash
oc get storageclass | grep ocpvirt
```
{: codeblock}

If the output does not list the `StorageClass` objects, update the {{site.data.keyword.cloud_notm}} File Storage for VPC add-on. The add-on does not have a version number that identifies when these `StorageClass` objects were added, and updating {{site.data.keyword.redhat_openshift_notm}} Virtualization does not update the add-on. For instructions, see [Updating the File Storage for VPC cluster add-on](/docs/openshift?topic=openshift-storage-file-vpc-managing#storage-file-vpc-update). After the update, run the command again to verify that the `StorageClass` objects are available.

Consider the earlier example scenario with `ibmc-vpc-file-ocpvirt-3000-iops` as the target `StorageClass`, instead of `ibmc-vpc-file-3000-iops`. The provider rounds up the 30 GiB request of the temporary restore PVC to the 80 GiB minimum for 3000 IOPS. The file share is then created without the `shares_profile_capacity_iops_invalid` error.

You can also configure a custom `StorageClass` to round up capacity by adding the `allowCapacityRoundoffForIops` parameter. To use the parameter, the `StorageClass` must meet the following requirements:

- The `StorageClass` must use the `dp2` profile.
- The `StorageClass` must specify the `iops` parameter.

The following partial example shows the `parameters` section of a `StorageClass`:

```yaml
parameters:
  profile: dp2
  iops: '3000'
  allowCapacityRoundoffForIops: 'true'
```
{: codeblock}

For more information about creating a custom `StorageClass`, see [Creating custom storage classes](#custom-storage-classes).

### Advanced storage configuration concepts
{: #advanced-storage-configuration-concepts}

Advanced storage configuration topics for {{site.data.keyword.redhat_openshift_notm}} Virtualization include clone strategies.

#### Understanding CDI boot volumes
{: #cdi-boot-volumes}

With {{site.data.keyword.redhat_openshift_notm}} Virtualization, you can create and use VM templates to provision system environments consistently. For more information about VM templates, see [Creating virtual machines from Red Hat images](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/advanced-vm-creation#virt-creating-vms-from-rh-images-overview){: external}.

#### Understanding CDI clone strategies
{: #cdi-clone-strategies}

When {{site.data.keyword.redhat_openshift_notm}} Virtualization creates a new VM disk from an existing source, such as a cloned VM or template, the Containerized Data Importer (CDI) uses a clone strategy to copy the data. The clone strategy is defined in the `StorageProfile` and determines how efficiently and reliably the cloning operation is performed.

`CDI` supports three clone strategies: `snapshot`, `copy`, and `csi-clone`. To learn more about the clone strategies, see [Customizing the storage profile default cloning strategy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/storage#virt-customizing-storage-profile-default-cloning-strategy_virt-configuring-storage-profile){: external}.

#### Clone strategy for IBM Cloud File Storage
{: #clone-strategy-vpc-file}

For {{site.data.keyword.cloud_notm}} File Storage for VPC, both the snapshot and host-assisted clone strategies are supported. The host-assisted clone strategy (`cloneStrategy: copy`) is the recommended approach for the following reasons:

- It avoids the snapshot size and IOPS mismatch error that can occur when you clone into a `StorageClass` with a higher IOPS tier.
- It does not require a `Retain` reclaim policy, so you avoid manual cleanup of `PersistentVolume` objects.
- It does not create snapshots. Snapshot-based cloning from a PVC source is limited by the {{site.data.keyword.cloud_notm}} File Storage for VPC rate limit of one snapshot per minute for each file share, which can delay concurrent VM creation.

The `csi-clone` strategy is not supported for this provider.
{: note}

How the host-assisted clone strategy works:

1. CDI creates a temporary pod that mounts both the source and target volumes.
2. The pod copies the data from the source volume to the target volume over the cluster network.
3. After the copy completes, CDI removes the temporary resources, and the target PVC is ready for use.

How the snapshot clone strategy works:

1. CDI requests a `VolumeSnapshot` of the source `PersistentVolume` through the VPC File CSI driver. The driver calls the {{site.data.keyword.cloud_notm}} VPC API to create a snapshot of the underlying file share in the {{site.data.keyword.cloud_notm}} backend.
2. The system creates a new `PersistentVolume` from the snapshot.
3. The system binds the new PV to the target `PersistentVolumeClaim`.

Snapshot-based cloning can fail if the restored volume size and IOPS combination is not valid for the target `StorageClass`. To avoid this, use a `StorageClass` that rounds up capacity, as described in [Using `StorageClass` objects that round up capacity for IOPS](#capacity-roundoff-for-iops), or use the host-assisted clone strategy.

The clone strategy is defined in `StorageProfile` objects. The default clone strategy for {{site.data.keyword.cloud_notm}} File Storage for VPC is `snapshot`. To use the recommended host-assisted clone strategy, set `cloneStrategy` to `copy` for the destination `StorageClass` of the VM disks. Also set `dataImportCronSourceFormat` to `pvc` for the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`. For instructions, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).
{: important}

#### Understanding `dataImportCronSourceFormat`
{: #dataimportcronsourceformat}

The `dataImportCronSourceFormat` setting in a `StorageProfile` controls the format that the Containerized Data Importer (CDI) uses to store the boot volume golden images that `DataImportCron` manages. CDI stores these images in the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`, so set this value in the `StorageProfile` of that `StorageClass`.

The behavior depends on whether the format is set to `pvc` or `snapshot`:

When set to `pvc`
:   CDI stores the boot volume golden image as a PVC. When you provision virtual machines from this golden image by using snapshot-based cloning, CDI creates a temporary volume snapshot (`tmp-snapshot-<uid>`) from the golden PVC for each virtual machine. CDI then provisions the target volume from that snapshot and deletes the temporary snapshot. When you use the host-assisted clone strategy (`cloneStrategy: copy`), CDI copies the data directly from the golden PVC and does not create a snapshot.

    {{site.data.keyword.cloud_notm}} File Storage for VPC enforces a rate limit of one snapshot per minute for each file share. Because of this limit, concurrent virtual machine creations from the same PVC source run one at a time, which can delay provisioning. For more information, see [First-generation file share snapshots](/docs/vpc?topic=vpc-fs-snapshots-about&interface=ui#single-share-snapshots).

When set to `snapshot`
:   CDI creates an initial snapshot from the imported volume and configures the `DataSource` to reference this `VolumeSnapshot` directly. CDI expects the storage backend snapshot to remain usable even after the source PVC is deleted, so it removes the source PVC after the snapshot is created.

    When you create more virtual machines from this `DataSource`, CDI does not create new snapshots. Instead, CDI instructs the CSI driver to provision new file shares directly from the existing snapshot reference (`source_snapshot`).

In {{site.data.keyword.cloud_notm}} File Storage for VPC, snapshots remain linked to their parent file share in the backend infrastructure. They are not detached, standalone objects.
{: note}

##### Behavior across `StorageClass` objects and providers
{: #dataimportcron-storageclass-behavior}

When you provision virtual machines from a snapshot-based `DataSource`, the behavior depends on the CSI driver of the destination `StorageClass`:

`StorageClass` objects that use the same {{site.data.keyword.cloud_notm}} File Storage for VPC CSI driver (`vpc.file.csi.ibm.io`)
:   CDI provisions the new file share directly from the existing snapshot (`POST /shares` with `source_snapshot`). The target file share uses the parameters that the destination `StorageClass` defines, such as the IOPS tier, profile, or encryption key. CDI does not create additional snapshots in the storage backend.

`StorageClass` objects that use a different CSI driver
:   CSI does not support direct backend snapshot restoration across different storage drivers. In this scenario, CDI provisions an intermediate temporary PVC on {{site.data.keyword.cloud_notm}} File Storage for VPC from the snapshot. CDI then runs a host-assisted data copy to the target storage provider by using an importer pod and deletes the temporary PVC after the transfer completes.

#### Clone strategy considerations for IBM Cloud File Storage
{: #clone-strategy-considerations-for-ibm-cloud-storage}

Before you configure {{site.data.keyword.cloud_notm}} File Storage for VPC as the default backend storage for {{site.data.keyword.redhat_openshift_notm}} Virtualization, consider which clone strategy best fits your virtual machine provisioning requirements. Your choice depends on provisioning speed needs and operational preferences. For {{site.data.keyword.cloud_notm}} File Storage for VPC, the host-assisted clone strategy is recommended. Snapshot-based cloning is also supported. Each option fits different situations.

##### Host-assisted clone strategy (recommended)
{: #host-assisted-option}

The host-assisted clone strategy (`cloneStrategy: copy`) is recommended for {{site.data.keyword.cloud_notm}} File Storage for VPC. It does not require a `Retain` reclaim policy and provides flexibility for cross-storage-class cloning.

When to use:

- You want the recommended default configuration for {{site.data.keyword.cloud_notm}} File Storage for VPC.
- You do not need the fastest possible provisioning when you create multiple VMs concurrently from the same boot volume template.
- You need to create virtual machines across different `StorageClass` objects, including `StorageClass` objects with different IOPS tiers.
- You clone a boot volume from a `StorageClass` with a lower IOPS tier into a `StorageClass` with a higher IOPS tier, and you do not use a `StorageClass` that rounds up capacity.
- You want to avoid managing multiple boot volume templates.

Tradeoffs:

- Slower than snapshot-based cloning because data is copied through a temporary pod over the cluster network.
- Network bandwidth and cluster resources can affect cloning performance.

For configuration instructions, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).

##### Fastest provisioning for concurrent VM creation
{: #fastest-provisioning-option}

If you need the fastest virtual machine provisioning when you create multiple VMs concurrently from the same boot volume template, you can use snapshot-based cloning with `dataImportCronSourceFormat` set to `snapshot`.

Requirements:

- Configure a `StorageClass` with a `Retain` reclaim policy as the default `StorageClass` for {{site.data.keyword.redhat_openshift_notm}} Virtualization. You can use any pre-shipped `Retain` reclaim policy `StorageClass`.
- Set `dataImportCronSourceFormat: snapshot` in the `StorageProfile` of the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`.

Tradeoffs:

- Storage classes with `Retain` reclaim policy require manual cleanup of `PersistentVolume` objects after virtual machines are deleted. The underlying file shares in {{site.data.keyword.cloud_notm}} are not deleted automatically. If you do not delete them manually, the file shares remain in your account and continue to incur charges. For more information about the `Retain` reclaim policy, see [Retain](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#retain){: external}.
- Best suited for environments where all virtual machines use the same IOPS tier.

For detailed information, see [Understanding `dataImportCronSourceFormat`](#dataimportcronsourceformat) and [Step 3: Set the {{site.data.keyword.redhat_openshift_notm}} Virtualization default storage class](#set-virt-default).

## Installation and configuration
{: #installation-and-configuration}

Install the File Storage for VPC add-on, configure the default `VolumeSnapshotClass`, and create your first virtual machine. For day-two tasks, such as adjusting IOPS, taking snapshots, and replication, see [Managing and protecting VMs and storage](#managing-vms-and-storage).

### Prerequisites
{: #prerequisites}

Before you set up {{site.data.keyword.filestorage_vpc_full}} with {{site.data.keyword.redhat_openshift_notm}} Virtualization, ensure that you meet the following requirements:

#### Cluster requirements
{: #cluster-requirements}

- {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service cluster running on {{site.data.keyword.cloud_notm}} VPC infrastructure.
- Bare metal worker nodes. Required for {{site.data.keyword.redhat_openshift_notm}} Virtualization. Must run Red Hat CoreOS&reg;.
- {{site.data.keyword.redhat_openshift_notm}} version. Version 4.21.17 or laterfor {{site.data.keyword.redhat_openshift_notm}} Virtualization support.
- Outbound traffic protection. Disabled for pulling required images. For instructions, see [Disable outbound traffic protection](#disable-outbound-protection).
- {{site.data.keyword.redhat_openshift_notm}} Virtualization. Installed and available on the cluster. For installation instructions, see the [{{site.data.keyword.redhat_openshift_notm}} Virtualization installation documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/installing#installing-virt-operator_installing-virt){: external}.

Bare metal nodes that have a `d` suffix, such as `bx2d` or `cx2d`, include an extra NVMe&trade; local disk. This disk is not needed for a File Storage cluster on {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service.
{: note}

{{site.data.keyword.redhat_openshift_notm}} Virtualization on {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service VPC clusters currently supports bare metal worker nodes only. Virtualized (shared vCPU) worker nodes are not supported.
{: important}

#### Access requirements
{: #access-requirements}

- {{site.data.keyword.cloud_notm}} account with appropriate permissions.
- {{site.data.keyword.redhat_openshift_notm}} command-line interface (`oc` CLI).
- Access to the {{site.data.keyword.cloud_notm}} console.
- Sufficient permissions to update `StorageClass` objects, `StorageProfile` objects, `VolumeSnapshotClass` objects, and the `HyperConverged` custom resource.

### Installing the File Storage for VPC add-on
{: #install-addon}

The IBM VPC File CSI driver must be installed as a cluster add-on before you can provision file storage.

For installation instructions for the File Storage for VPC add-on, see [Installing the File Storage for VPC add-on](/docs/openshift?topic=openshift-storage-file-vpc-install#file-vpc-addon-enable).

### Verifying the installation
{: #verify-installation}

After installation, verify that the File Storage CSI driver pods are running:

```bash
oc get pods -n kube-system | grep vpc-file-csi
```
{: codeblock}

The output is similar to:

```bash
ibm-vpc-file-csi-controller-xxxx (two for HA)
ibm-vpc-file-csi-node-xxxxx (one per worker node)
```
{: screen}

### Default storage classes
{: #default-storage-classes}

When you install the {{site.data.keyword.filestorage_vpc_full_notm}} add-on, the provider automatically creates `StorageClass` objects.

For a complete list of default `StorageClass` objects and their characteristics, including IOPS tiers, volume binding modes, and reclaim policies, see [Storage class reference documentation](/docs/openshift?topic=openshift-storage-file-vpc-sc-ref).

#### Creating custom storage classes
{: #custom-storage-classes}

For a list of available features and instructions on creating custom `StorageClass` objects, see [Creating your own storage class](/docs/openshift?topic=openshift-storage-file-vpc-apps#storage-file-vpc-custom-sc).

### Setting up IBM VPC File Storage for Red Hat Openshift Virtualization
{: #setup-virtualization}

{{site.data.keyword.cloud_notm}} File Storage for VPC works with {{site.data.keyword.redhat_openshift_notm}} Virtualization 4.21.17 or later and 4.22.7 or later out of the box. If you use an earlier 4.21 or 4.22 version, you might need to configure the `StorageProfile` objects manually. For more information, see [StorageProfile is incomplete](#storageprofile-incomplete).

The following manual configuration is required:

- Default `VolumeSnapshotClass`. Default `VolumeSnapshotClass` configuration for virtual machine snapshots, data protection, and snapshot-based cloning.

The following manual configuration is recommended:

- Host-assisted clone strategy. `StorageProfile` settings for the host-assisted clone strategy (`cloneStrategy: copy`) and PVC-backed boot volume images. For more information, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).

The following manual configuration is optional:

- VM state `StorageClass`. Custom `StorageClass` for virtual Trusted Platform Module (vTPM) and Unified Extensible Firmware Interface (UEFI) support that is required by Windows&reg; 11 and Windows Server 2022 virtual machines.

If you need to prepare a cluster from scratch or switch the default `StorageClass` objects in the cluster, see [Additional configuration scenarios](#additional-configuration-scenarios).

#### Required configuration
{: #recommended-config-flow}

Before you use {{site.data.keyword.cloud_notm}} File Storage for VPC with {{site.data.keyword.redhat_openshift_notm}} Virtualization, configure the default `VolumeSnapshotClass`. A default `VolumeSnapshotClass` helps ensure that virtual machine snapshots work correctly. It is also required if you use snapshot-based cloning.

Your environment might already use another storage provider, such as [{{site.data.keyword.redhat_openshift_notm}} Data Foundation (ODF)](https://www.redhat.com/en/technologies/cloud-computing/openshift-data-foundation){: external}. In that case, you do not need to change the cluster default `StorageClass` objects to complete the {{site.data.keyword.cloud_notm}} File Storage for VPC-specific configuration.
If you want to switch the default `StorageClass` objects for the cluster or for {{site.data.keyword.redhat_openshift_notm}} Virtualization, see [Default storage class reconfiguration](#default-storageclass-reconfiguration).

To use the recommended host-assisted clone strategy, complete the steps in [Configure the host-assisted clone strategy](#config-host-assisted-clone).

If your virtual machines require persistent state storage in {{site.data.keyword.filestorage_vpc_full_notm}} for features such as vTPM or UEFI, complete the optional steps in [Optional virtual machine persistent state configuration](#optional-vm-persistent-state-configuration).

#### Configure default VolumeSnapshotClass
{: #configure-volumesnapshotclass}

When you install the {{site.data.keyword.filestorage_vpc_full_notm}} add-on, the system automatically creates two `VolumeSnapshotClass` objects, but neither is set as the default. You must configure one as the default so that {{site.data.keyword.redhat_openshift_notm}} Virtualization can use snapshots effectively.

For {{site.data.keyword.filestorage_vpc_full_notm}} snapshot functions in the provider, including configuration and usage instructions, see [Setting up volume snapshots for VPC file storage](/docs/openshift?topic=openshift-vpc-volume-snapshot-file).

Verify that a default `VolumeSnapshotClass` is configured for {{site.data.keyword.filestorage_vpc_full_notm}}:

```bash
oc get volumesnapshotclass -o jsonpath='{range .items[?(@.metadata.annotations.snapshot\.storage\.kubernetes\.io/is-default-class=="true")]}{.metadata.name}{"\t"}{.driver}{"\n"}{end}'
```
{: codeblock}

Validate that the command returns a default `VolumeSnapshotClass` for {{site.data.keyword.filestorage_vpc_full_notm}}. The output must include an `ibmc-vpcfile` snapshot class and the `vpc.file.csi.ibm.io` driver.

A default `VolumeSnapshotClass` is required for {{site.data.keyword.redhat_openshift_notm}} Virtualization virtual machine snapshots and for snapshot-based cloning. Without a default `VolumeSnapshotClass`, those operations, and boot image management operations that rely on snapshots, fail.
{: important}

#### Verifying storage profile configuration
{: #verify-storageprofile}

CDI automatically populates `StorageProfile` objects for {{site.data.keyword.filestorage_vpc_full_notm}} `StorageClass` objects with the correct `claimPropertySets`. Verify that CDI has correctly configured the `StorageProfile` for a File Storage `StorageClass`:

```bash
oc get storageprofile.cdi.kubevirt.io ibmc-vpc-file-500-iops -o yaml
```
{: codeblock}

Confirm that the `status` section includes the expected `claimPropertySets` with `ReadWriteMany` access mode and `Filesystem` volume mode:

```yaml
status:
  claimPropertySets:
  - accessModes:
    - ReadWriteMany
    volumeMode: Filesystem
  - accessModes:
    - ReadWriteOnce
    volumeMode: Filesystem
  cloneStrategy: snapshot
  dataImportCronSourceFormat: snapshot
  provisioner: vpc.file.csi.ibm.io
```
{: screen}

In the example output, both `cloneStrategy` and `dataImportCronSourceFormat` are set to `snapshot`. For {{site.data.keyword.cloud_notm}} File Storage for VPC, the recommended clone strategy is the host-assisted clone strategy. To change the settings, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).
{: note}

If you keep `dataImportCronSourceFormat` set to `snapshot`, you must set a `StorageClass` with a `Retain` reclaim policy as the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`. This option requires manual cleanup of `PersistentVolume` objects and can result in ongoing file share charges. For more information, see [Fastest provisioning for concurrent VM creation](#fastest-provisioning-option) and [Understanding `dataImportCronSourceFormat`](#dataimportcronsourceformat).
{: important}

If the `status.claimPropertySets` field is empty or missing, verify that the File Storage add-on is installed and that the CSI driver pods are running. See [Verifying the installation](#verify-installation). If the add-on and pods are healthy, check your {{site.data.keyword.redhat_openshift_notm}} Virtualization version and see [StorageProfile is incomplete](#storageprofile-incomplete).
{: tip}

### Creating a virtual machine
{: #create-vm}

After you configure {{site.data.keyword.cloud_notm}} File Storage for VPC for {{site.data.keyword.redhat_openshift_notm}} Virtualization, you can create virtual machines by using the web console or a YAML manifest.

#### Using the web console
{: #create-vm-console}

To create a virtual machine by using the {{site.data.keyword.redhat_openshift_notm}} Virtualization web console, perform the following steps:

1. Go to **Virtualization** > **virtual machines**.
2. Click **Create** > **From template** or **From InstanceType**.
3. Select the template or instance type that you want.
4. Configure the VM settings, such as name, namespace, and resources.
5. Select an {{site.data.keyword.cloud_notm}} File Storage for VPC `StorageClass` for the VM disks.
6. Click **Create a virtual machine**.

#### Using a YAML manifest
{: #create-vm-yaml}

Example of a VM definition that uses File Storage:

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: rhel9-vm
  namespace: default
spec:
  running: true
  template:
    spec:
      domain:
        devices:
          disks:
          - disk:
              bus: virtio
            name: rootdisk
          - disk:
              bus: virtio
            name: cloudinitdisk
        resources:
          requests:
            memory: 4Gi
            cpu: 2
      volumes:
      - name: rootdisk
        persistentVolumeClaim:
          claimName: rhel9-vm-rootdisk
      - name: cloudinitdisk
        cloudInitNoCloud:
          userData: |
            #cloud-config
            user: cloud-user
            password: changeme
            chpasswd: { expire: False }
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: rhel9-vm-rootdisk
  namespace: default
spec:
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 30Gi
  storageClassName: ibmc-vpc-file-500-iops
```
{: codeblock}

## Additional configuration scenarios
{: #additional-configuration-scenarios}

Other cluster-level and storage configuration tasks might apply when you use the {{site.data.keyword.cloud_notm}} File Storage for VPC provisioner with {{site.data.keyword.redhat_openshift_notm}} Virtualization. These tasks depend on your environment and goals. Examples include preparing a new cluster, enabling required cluster services, switching the default storage classes, configuring VM persistent state storage, and configuring the host-assisted clone strategy.

### Cluster installation
{: #optional-cluster-preparation}

If you are creating the cluster, see [Setting up your first cluster in your Virtual Private Cloud (VPC)](/docs/openshift?topic=openshift-vpc_rh_tutorial&interface=ui).

While you create the cluster, complete the following tasks:

- Disable outbound traffic protection.
- Enable the default `CatalogSource`.

#### Disable outbound traffic protection
{: #disable-outbound-protection}

Outbound protection must be disabled to help ensure that the cluster has outbound internet access to pull required images from sources such as `registry.redhat.io` and `quay.io`.

```bash
ibmcloud oc vpc outbound-traffic-protection disable -c <cluster-name>
```
{: codeblock}

#### Enable default CatalogSource
{: #enable-catalogsource}

Enable the default CatalogSource in your cluster to install {{site.data.keyword.redhat_openshift_notm}} Virtualization from OperatorHub:

```bash
oc patch operatorhub cluster --type json \
  -p '[{"op": "add", "path": "/spec/disableAllDefaultSources", "value": false}]'
```
{: codeblock}

Verify the CatalogSource status:

```bash
oc -n openshift-marketplace get catalogsource
```
{: codeblock}

The output lists catalog sources, such as `redhat-operators`, in the `READY` state.

### Default storage class reconfiguration
{: #default-storageclass-reconfiguration}

Use the following tasks if you want to switch the default storage classes for the cluster, for {{site.data.keyword.redhat_openshift_notm}} Virtualization, or for both. For example, you can change the defaults that ODF sets, or set an {{site.data.keyword.cloud_notm}} File Storage for VPC `StorageClass` as a default.

#### Step 1: Disable ODF as default, if applicable
{: #disable-odf-default}

If {{site.data.keyword.redhat_openshift_notm}} Data Foundation (ODF) is not installed, proceed to Step 2.

If ODF is installed, it can set its own `StorageClass` objects as the default for both the cluster and {{site.data.keyword.redhat_openshift_notm}} Virtualization, and it enforces these defaults. To use a different `StorageClass` as a default, first disable the ODF defaults. Otherwise, more than one `StorageClass` has the default annotation, and {{site.data.keyword.redhat_openshift_notm}} Virtualization can report errors.

To disable the ODF default `StorageClass` behavior, edit the ODF add-on configuration resource. On {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service, ODF is managed as a cluster add-on. Editing the `StorageCluster` resource directly is not effective because the add-on operator reconciles it back. Instead, edit the `ocscluster` resource, which is the add-on configuration that the operator uses as its source of truth.

1. Edit the ODF add-on configuration:

   ```bash
   oc edit ocscluster ocscluster-auto
   ```
   {: codeblock}

2. Set both `useCephRBDAsDefaultStorageClass` and `setDefaultStorageClassForVirtualization` to `false`:

   ```yaml
   spec:
    useCephRBDAsDefaultStorageClass: false
    setDefaultStorageClassForVirtualization: false
   ```
   {: codeblock}

3. Save and exit the editor.
4. Wait a few seconds for the changes to take effect.

#### Step 2: Set the cluster default storage class
{: #set-cluster-default}

The cluster uses two different default `StorageClass` annotations for different purposes (see [Understanding default storage class annotations](#default-storage-annotations)). First, configure the cluster-wide default for general workloads.

IBM recommends using `ibmc-vpc-file-500-iops` as the cluster default `StorageClass`. Edit the File Storage add-on configuration:

```bash
oc edit cm -n kube-system addon-vpc-file-csi-driver-configmap
```
{: codeblock}

Set the `SET_DEFAULT_STORAGE_CLASS` field:

```yaml
SET_DEFAULT_STORAGE_CLASS: "ibmc-vpc-file-500-iops"
```
{: codeblock}

Apply the cluster default annotation to the `StorageClass` object:

```bash
oc patch storageclass ibmc-vpc-file-500-iops -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```
{: codeblock}

This `StorageClass` uses the `Delete` reclaim policy, which automatically cleans up storage when you delete PVCs. This behavior is appropriate for general application workloads.

This setting applies to general cluster workloads. In Step 3, you set the {{site.data.keyword.redhat_openshift_notm}} Virtualization default, which can be a different `StorageClass`. If you use snapshot-based cloning with `dataImportCronSourceFormat` set to `snapshot`, that `StorageClass` must have a `Retain` reclaim policy.
{: note}

#### Step 3: Set the Red Hat Openshift Virtualization default storage class
{: #set-virt-default}

Before you configure the default `StorageClass` for {{site.data.keyword.redhat_openshift_notm}} Virtualization, review the clone strategy options to determine which approach best fits your virtual machine provisioning requirements. For detailed guidance, see [Clone strategy considerations for {{site.data.keyword.cloud_notm}} File Storage](#clone-strategy-considerations-for-ibm-cloud-storage).

The following example configures `ibmc-vpc-file-1000-iops` as the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`. This `StorageClass` does not use a `Retain` reclaim policy, so it fits the recommended host-assisted clone strategy.

If you use snapshot-based cloning with `dataImportCronSourceFormat` set to `snapshot`, set a `StorageClass` with a `Retain` reclaim policy as the default instead, such as `ibmc-vpc-file-retain-500-iops`. For more information, see [Fastest provisioning for concurrent VM creation](#fastest-provisioning-option).

1. Patch the `StorageProfile` of the `StorageClass` to use the host-assisted clone strategy and PVC-backed boot volume images. Change the `StorageProfile` first, and then set the `StorageClass` as the default.

   ```bash
   oc patch storageprofile.cdi.kubevirt.io ibmc-vpc-file-1000-iops --type=merge -p '{
     "spec": {
       "cloneStrategy": "copy",
       "dataImportCronSourceFormat": "pvc"
     }
   }'
   ```
   {: codeblock}

   If you create VM disks in other `StorageClass` objects, also set `cloneStrategy` to `copy` in their `StorageProfile` objects. For more information, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).

2. Apply the virtualization default annotation:

   ```bash
   oc patch storageclass ibmc-vpc-file-1000-iops -p '{"metadata":{"annotations":{"storageclass.kubevirt.io/is-default-virt-class":"true"}}}'
   ```
   {: codeblock}

The system uses this `StorageClass` for all new virtual machine creations unless you select a different `StorageClass` during virtual machine creation.

By default, {{site.data.keyword.redhat_openshift_notm}} Virtualization creates `InstanceType` templates in the `openshift-virtualization-os-images` namespace with a default size of 30 GiB. The `ibmc-vpc-file-1000-iops` `StorageClass` can provision 30 GiB file shares with valid IOPS for that capacity.

#### Step 4: Wait for boot volume images to migrate
{: #wait-for-datasources}

After you change the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`, the system migrates boot volume images to the new target `StorageClass`. You must wait for all `DataSource` objects to be ready before you can create virtual machines.

1. Get the list of all `DataSource` objects:

   ```bash
   oc get datasource -A
   ```
   {: codeblock}

2. For detailed status information, describe a specific `DataSource` object:

   ```bash
   oc describe datasource <datasource-name> -n openshift-virtualization-os-images
   ```
   {: codeblock}

3. Confirm that the `DataSource` status shows it is ready to be used:

   ```yaml
   status:
     conditions:
     - lastHeartbeatTime: "2026-06-10T01:59:24Z"
       lastTransitionTime: "2026-06-10T01:59:24Z"
       message: DataSource is ready to be consumed
       reason: Ready
       status: "True"
       type: Ready
   ```
   {: screen}

4. In the same output, check the `spec.source` section to confirm the format of the boot volume image. If you set `dataImportCronSourceFormat` to `pvc`, the source is a PVC:

   ```yaml
   spec:
     source:
       pvc:
         name: <boot-volume-pvc-name>
         namespace: openshift-virtualization-os-images
   ```
   {: screen}

   If `dataImportCronSourceFormat` is set to `snapshot`, the source is a `VolumeSnapshot`:

   ```yaml
   spec:
     source:
       snapshot:
         name: <boot-volume-snapshot-name>
         namespace: openshift-virtualization-os-images
   ```
   {: screen}

When all `DataSource` objects are ready, you can proceed to [create virtual machines](#create-vm) by using the new default `StorageClass`.

### Optional virtual machine persistent state configuration
{: #optional-vm-persistent-state-configuration}

Use the following optional tasks only if your virtual machines require persistent state storage for features such as vTPM or UEFI firmware.

#### Configuring storage for VM persistent state
{: #vm-state-storage}

Virtual machines with certain features enabled require dedicated storage for persistent state data. This includes virtual machines with vTPM or UEFI firmware. Standard {{site.data.keyword.cloud_notm}} File Storage `StorageClass` objects are not suitable for virtual machine state storage, so you must create a custom `StorageClass` with specific configuration.

#### Understanding virtual machine persistent state storage
{: #vm-state-storage-overview}

The system uses virtual machine persistent state storage for the following components:

vTPM (virtual Trusted Platform Module)
:   Provides a virtual security chip that stores cryptographic keys and measurements. It is required for Windows 11 and Windows Server 2022 virtual machines. For more information, see [running Windows 11 and 2022 Server virtual machines with {{site.data.keyword.redhat_openshift_notm}} persistent vTPM](https://www.redhat.com/en/blog/running-windows-11-and-2022-server-virtual-machines-red-hat-openshift-persistent-vtpm){: external}.

UEFI firmware variables
:   Stores UEFI firmware configuration and boot settings for virtual machines that use UEFI firmware instead of legacy BIOS.

When you create a virtual machine with persistent state enabled, {{site.data.keyword.redhat_openshift_notm}} Virtualization creates two PVCs for that virtual machine:

Boot disk PVC
:   Stores the operating system disk and application data for the virtual machine. This PVC uses the standard virtual machine `StorageClass` that you select for the boot volume.

Persistent state PVC
:   Stores the virtual machine persistent state data that is required for features such as vTPM and UEFI firmware variables. This PVC uses the `vmStateStorageClass` that you configure in the `HyperConverged` custom resource.

The persistent state PVC has different requirements than the standard virtual machine boot disk PVC:

- It must use the `ext4` file system type instead of the default NFS behavior.
- It requires `ReadWriteOnce` access mode instead of `ReadWriteMany`.
- It needs volume expansion that is enabled.
- It is typically small in size.

#### Live migration with ReadWriteOnce storage
{: #vm-state-rwo-live-migration}

Although virtual machine persistent state storage requires `ReadWriteOnce` access mode, this requirement does not prevent live migration of virtual machines. KubeVirt and {{site.data.keyword.redhat_openshift_notm}} Virtualization handle the orchestration of ReadWriteOnce (RWO) PVCs during live migration through a coordinated handoff process:

1. Migration initiation - When a live migration starts, KubeVirt creates a new target pod on the destination node while the source pod continues running.
2. Memory transfer - The virtual machine memory state is transferred from the source pod to the target pod while the virtual machine continues running on the source node.
3. Coordinated handoff - After memory transfer is complete, KubeVirt runs a coordinated handoff:
   - The source virtual machine is paused.
   - The RWO PVC is detached from the source pod.
   - The PVC is attached immediately to the target pod on the destination node.
   - The target virtual machine resumes execution with the transferred memory state.
4. Cleanup - After successful migration, the source pod is terminated.

This orchestration helps ensure that the RWO PVC is attached to only one pod at a time, while still enabling live migration. The brief pause during the handoff is typically measured in milliseconds.

For more information about live migration in {{site.data.keyword.redhat_openshift_notm}} Virtualization, see [virtual machine live migration](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/live-migration#virt-about-live-migration){: external}.

#### VM state `StorageClass` requirements
{: #vm-state-storage-requirements}

The VM state `StorageClass` must have the following configuration:

File system type
:   `ext4`, specified in the `csi.storage.k8s.io/fstype` parameter.

Volume expansion
:   Enabled by setting `allowVolumeExpansion: true`.

Access mode
:   `ReadWriteOnce` in the StorageProfile.

Profile type
:   Uses `dp2`, which is a zonal profile.

Special parameter
:   `vmState: true` to identify as a VM state `StorageClass`.

#### Create the VM state `StorageClass`
{: #create-vm-state-storageclass}

Create a custom `StorageClass` for virtual machine persistent state storage by using the following template:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ibmc-vpc-file-vm-state
  labels:
    app.kubernetes.io/name: ibm-vpc-file-csi-driver
  annotations:
    revision: '1'
    version: v2.0
provisioner: vpc.file.csi.ibm.io
volumeBindingMode: Immediate
reclaimPolicy: Delete
allowVolumeExpansion: true
mountOptions:
  - hard
  - nfsvers=4.1
  - sec=sys
parameters:
  csi.storage.k8s.io/fstype: ext4
  vmState: 'true'
  classVersion: '1'
  primaryIPID: ''
  encrypted: 'false'
  profile: dp2
  iops: '500'
  isENIEnabled: 'true'
  billingType: hourly
```
{: codeblock}

Key parameters:

`csi.storage.k8s.io/fstype: ext4`
:   Required. Specifies the `ext4` file system instead of the default NFS behavior.

`vmState: 'true'`
:   Required. Identifies this `StorageClass` as intended for virtual machine state storage.

`profile: dp2`
:   Uses zonal file shares for virtual machine state storage.

`allowVolumeExpansion: true`
:   Allows the PVC to be expanded if more space is needed.

Save this YAML to a file such as `vm-state-storageclass.yaml`, and create the `StorageClass`:

```bash
oc apply -f vm-state-storageclass.yaml
```
{: codeblock}

Verify that the `StorageClass` object was created:

```bash
oc get storageclass ibmc-vpc-file-vm-state
```
{: codeblock}

#### Verify the VM state StorageProfile
{: #configure-vm-state-storageprofile}

After you create the VM state `StorageClass`, CDI automatically creates a corresponding `StorageProfile`. Verify that CDI populated the `claimPropertySets` correctly. If it did not, see [StorageProfile is incomplete](#storageprofile-incomplete).

```bash
oc get storageprofile.cdi.kubevirt.io ibmc-vpc-file-vm-state -o yaml
```
{: codeblock}

Confirm that the `status` section reflects the correct access mode for VM state storage:

```yaml
status:
  claimPropertySets:
  - accessModes:
    - ReadWriteOnce
    volumeMode: Filesystem
  provisioner: vpc.file.csi.ibm.io
```
{: screen}

#### Configure Red Hat Openshift Virtualization to use VM state storage
{: #configure-hyperconverged-vm-state}

After you create and configure the VM state `StorageClass`, configure {{site.data.keyword.redhat_openshift_notm}} Virtualization to use it for virtual machine persistent state storage.

Edit the `HyperConverged` custom resource:

```bash
oc edit hyperconverged kubevirt-hyperconverged -n openshift-cnv
```
{: codeblock}

Add or update the `vmStateStorageClass` field in the spec:

```yaml
spec:
  vmStateStorageClass: ibmc-vpc-file-vm-state
```
{: codeblock}

Save and exit the editor. {{site.data.keyword.redhat_openshift_notm}} Virtualization now uses this `StorageClass` for all virtual machine persistent state PVCs, including vTPM and UEFI firmware storage.

If `vmStateStorageClass` is not set, {{site.data.keyword.redhat_openshift_notm}} Virtualization uses the cluster default `StorageClass` for virtual machine state storage. This can cause failures because the default `StorageClass` does not meet the access mode and performance requirements for virtual machine state storage.
{: note}

Verify the configuration:

```bash
oc get hyperconverged kubevirt-hyperconverged -n openshift-cnv -o jsonpath='{.spec.vmStateStorageClass}'
```
{: codeblock}

The output is `ibmc-vpc-file-vm-state`.

### Configure the host-assisted clone strategy
{: #config-host-assisted-clone}

To use the recommended host-assisted clone strategy instead of the default snapshot-based cloning, update the `StorageProfile` objects of the following `StorageClass` objects:

Destination `StorageClass`
:   The `StorageClass` that you use to create the VM disks. Set `cloneStrategy` to `copy` in its `StorageProfile`.

{{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`
:   The `StorageClass` that has the `storageclass.kubevirt.io/is-default-virt-class: "true"` annotation. CDI stores the boot volume golden images in this `StorageClass`. Set `dataImportCronSourceFormat` to `pvc` in its `StorageProfile`. For more information, see [{{site.data.keyword.redhat_openshift_notm}} Virtualization default storage class](#virtualization-default-annotation).

The destination `StorageClass` and the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass` can be the same `StorageClass`.

For the host-assisted clone strategy to succeed, use boot volume images (also called golden images or data sources) that are backed by PVCs, not by snapshots. For more information, see [Understanding `dataImportCronSourceFormat`](#dataimportcronsourceformat).
{: important}

1. Patch the `StorageProfile` of the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass` to set both properties:

   ```bash
   oc patch storageprofile.cdi.kubevirt.io <storage-profile-name> --type=merge -p '{
     "spec": {
       "cloneStrategy": "copy",
       "dataImportCronSourceFormat": "pvc"
     }
   }'
   ```
   {: codeblock}

   Replace `<storage-profile-name>` with the name of the `StorageProfile` for the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass` (for example, `ibmc-vpc-file-1000-iops`). To identify the default, see [Verifying default storage classes](#verify-defaults).

2. If you create VM disks in a different `StorageClass` than the {{site.data.keyword.redhat_openshift_notm}} Virtualization default, patch the `StorageProfile` of each destination `StorageClass` to set only the clone strategy:

   ```bash
   oc patch storageprofile.cdi.kubevirt.io <destination-storage-profile-name> --type=merge -p '{
     "spec": {
       "cloneStrategy": "copy"
     }
   }'
   ```
   {: codeblock}

   Replace `<destination-storage-profile-name>` with the name of the `StorageProfile` for the destination `StorageClass` (for example, `ibmc-vpc-file-3000-iops`).

After you patch the `StorageProfile` of the default `StorageClass`, CDI re-imports the boot volume images in the new format automatically. To verify the format, see [Step 4: Wait for boot volume images to migrate](#wait-for-datasources).

To switch back to snapshot-based cloning, run the same commands with `"cloneStrategy": "snapshot"` and `"dataImportCronSourceFormat": "snapshot"`. If you switch back, set a `StorageClass` with a `Retain` reclaim policy as the {{site.data.keyword.redhat_openshift_notm}} Virtualization default. For more information, see [Fastest provisioning for concurrent VM creation](#fastest-provisioning-option).

## Managing and protecting VMs and storage
{: #managing-vms-and-storage}

After your virtual machines are running, use the following day-two tasks to manage storage. You can select storage for VM disks, adjust file storage performance and capacity, and migrate VMs live. You can also protect your data by using snapshots, replication, and backups.

### Using different storage classes for VM disks
{: #different-storage-classes}

You can use different `StorageClass` objects for different VM disks based on performance requirements:

Boot disk
:   Use reduced IOPS (for example, `ibmc-vpc-file-500-iops`) for cost-effective storage, because system startup is a one-time operation.

Data disk
:   Use higher IOPS (for example, `ibmc-vpc-file-3000-iops`) for better runtime performance where it matters most.

Example VM with multiple disks:

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          disks:
          - disk:
              bus: virtio
            name: bootdisk
          - disk:
              bus: virtio
            name: datadisk
      volumes:
      - name: bootdisk
        persistentVolumeClaim:
          claimName: vm-boot-pvc
      - name: datadisk
        persistentVolumeClaim:
          claimName: vm-data-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: vm-boot-pvc
spec:
  storageClassName: ibmc-vpc-file-3000-iops
  accessModes: [ReadWriteMany]
  resources:
    requests:
      storage: 80Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: vm-data-pvc
spec:
  storageClassName: ibmc-vpc-file-500-iops
  accessModes: [ReadWriteMany]
  resources:
    requests:
      storage: 200Gi
```
{: codeblock}

### VM live migration
{: #vm-live-migration}

{{site.data.keyword.redhat_openshift_notm}} Virtualization supports live migration of VMs between worker nodes. With {{site.data.keyword.cloud_notm}} File Storage for VPC `ReadWriteMany` access mode, multiple nodes can access VM disks simultaneously, which enables live migration.

{{site.data.keyword.cloud_notm}} File Storage for VPC also supports storage migration.

Requirements for live migration:

- VM must be running.
- Source and destination nodes must have network connectivity.
- File storage must be accessible from both nodes (automatically satisfied with {{site.data.keyword.cloud_notm}} File Storage for VPC).

Live migration can be triggered by:

- Node maintenance or updates (automatic).
- Node failures, if configured (automatic).
- Manual migration requests.

Virtual machines with vTPM or UEFI persistent state also use a `ReadWriteOnce` PVC. This PVC does not prevent live migration. For more information, see [Live migration with ReadWriteOnce storage](#vm-state-rwo-live-migration).
{: note}

### Customizing file storage
{: #customizing-file-storage}

After you deploy your virtual machines with {{site.data.keyword.cloud_notm}} File Storage for VPC, you can adjust storage performance and capacity to meet changing workload requirements. You can modify the IOPS and storage capacity of existing file shares.

#### Finding your file share in the IBM Cloud UI
{: #finding-file-share}

To adjust IOPS through the {{site.data.keyword.cloud_notm}} console, locate your file share by using its ID. You can retrieve the file share ID from your PVC:

1. Get the `PersistentVolume` name from your PVC:

   ```bash
   oc get pvc <pvc-name> -n <namespace> -o jsonpath='{.spec.volumeName}'
   ```
   {: codeblock}

2. Get the file share ID from the `PersistentVolume`:

   ```bash
   oc get pv <pv-name> -o jsonpath='{.spec.csi.volumeHandle}' | cut -d: -f1
   ```
   {: codeblock}

3. In the {{site.data.keyword.cloud_notm}} VPC console, go to **Storage** > **File Shares**, and use this file share ID to locate your file share.

#### Adjusting IOPS for zonal file shares
{: #adjusting-iops}

For zonal file shares (`dp2` profile), you can increase or decrease IOPS at any time to optimize performance and cost. IOPS adjustments are made through the {{site.data.keyword.cloud_notm}} console, not from the {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service cluster.

Important considerations:

- IOPS adjustments must be performed through the {{site.data.keyword.cloud_notm}} VPC UI.
- You can both increase and decrease IOPS values.
- IOPS must remain within the valid range for your file share capacity (see [IOPS and capacity relationship for zonal file shares](#iops-capacity)).
- No downtime is required. VMs can continue running during IOPS adjustments.
- Changes take effect immediately after applying.

To adjust IOPS for a zonal file share, see [Adjusting IOPS for file shares](/docs/vpc?topic=vpc-file-storage-adjusting-iops&interface=ui#adjust-vpc-iops-ui-file).

#### Expanding file share capacity
{: #expanding-capacity}

You can expand the capacity of your file shares to accommodate growing data requirements. Unlike IOPS adjustments, capacity expansion is performed by updating the PVC from your {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service cluster.

Important considerations:

- Capacity expansion must be performed by editing the PVC in your {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service cluster.
- Do not resize the file share directly from the {{site.data.keyword.cloud_notm}} VPC UI. Always update the PVC to ensure proper synchronization.
- You can only expand storage capacity. Reducing capacity is not supported.
- No downtime is required. VMs can continue running during capacity expansion.
- The file share must have been created with `allowVolumeExpansion: true` in the `StorageClass`. All default IBM `StorageClass` objects support this setting.

To expand file share capacity, see [Expanding File Storage for VPC volumes](/docs/openshift?topic=openshift-storage-file-vpc-apps#vpc-file-volume-expansion).

Example: Expanding a PVC

1. Edit the PVC to increase the storage size:

   ```bash
   oc edit pvc my-vm-disk
   ```
   {: codeblock}

2. Update the `spec.resources.requests.storage` field to the new size:

   ```yaml
   spec:
     resources:
       requests:
         storage: 100Gi  # Increased from 50Gi
   ```
   {: codeblock}

3. Save the changes. The CSI driver automatically expands the underlying file share to match the new PVC size.

4. Verify the expansion:

   ```bash
   oc get pvc my-vm-disk
   ```
   {: codeblock}

### Snapshots and data protection
{: #snapshots}

{{site.data.keyword.cloud_notm}} File Storage for VPC supports volume snapshots for data protection and recovery.

#### Understanding file storage snapshots
{: #understanding-snapshots}

- Incremental snapshots. The first snapshot is a full backup. Subsequent snapshots capture only changes.
- Backend storage. Snapshots are stored in the File Storage backend and do not use cluster storage.
- Snapshot frequency. Snapshots can be taken as often as needed.
- Retention. Snapshots persist according to the `VolumeSnapshotClass` retention policy.

When a file share is deleted, its snapshots are deleted automatically.
{: important}

#### Taking VM snapshots
{: #take-vm-snapshots}

You can take a VM snapshot by using the web console or the CLI.

##### Using the web console
{: #snapshot-console}

To take a VM snapshot from the {{site.data.keyword.redhat_openshift_notm}} Virtualization web console, perform the following steps:

1. In the navigation menu, go to **Virtualization** > **virtual machines**.
2. Select your VM.
3. Click **Actions** > **Take snapshot**.
4. Provide a snapshot name.
5. Click **Save**.

You might see a warning about the `cloudinitdisk` not being included in the snapshot. This behavior is expected because cloud-init disks are ephemeral configuration drives that are regenerated at startup.
{: note}

Example warning message:

```text
The following disk will not be included in the snapshot
cloudinitdisk - Snapshot is not supported for this volumeSource type [cloudinitdisk]
Edit the disk or contact your cluster admin for further details.
```
{: screen}

##### Using the CLI
{: #snapshot-cli}

Create a VirtualMachineSnapshot:

```yaml
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineSnapshot
metadata:
  name: rhel9-vm-snapshot-1
  namespace: default
spec:
  source:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: rhel9-vm
```
{: codeblock}

Apply the snapshot:

```bash
oc apply -f vm-snapshot.yaml
```
{: codeblock}

Check snapshot status:

```bash
oc get vmsnapshot rhel9-vm-snapshot-1 -n default
```
{: codeblock}

#### Restoring from snapshots
{: #restore-snapshots}

To restore a VM from a snapshot, you must first create a bootable volume from the snapshot, then create a new VM by using that volume.

##### Step 1: Create a bootable volume from a snapshot
{: #create-boot-volume}

To create a bootable volume from an existing volume snapshot, perform the following steps:

1. In the {{site.data.keyword.redhat_openshift_notm}} web console, go to **Virtualization** > **Catalog**.
2. Select the **InstanceTypes** tab.
3. Click **Add volume**.
4. Configure the volume:
   - **Source type**: **Use existing Volume snapshot**.
   - **Snapshot namespace**: Select the namespace that contains your snapshot.
   - **Volume snapshot**: Select your snapshot.
   - **Destination StorageClass**: Choose a `StorageClass`, which can be different from the original.
   - **Size**: Adjust if needed. The size must be valid for the IOPS tier.
   - **Destination project**: Select `openshift-virtualization-os-images`.
5. Click **Save**.

##### Step 2: Create a VM from the bootable volume
{: #create-vm-from-boot-volume}

To start a new virtual machine from your restored bootable volume, perform the following steps:

1. Go to **Virtualization** > **Catalog** > **InstanceTypes**.
2. Find your newly created boot volume.
3. Click **Create virtual machine**.
4. Configure the VM settings.
5. Click **Create**.

##### Step 3: Verify and clean up
{: #verify-cleanup}

To verify the restored virtual machine and clean up temporary artifacts, perform the following steps:

1. Verify that the VM starts successfully.
2. Verify that your data is present on the restored volume.
3. Delete the temporary bootable volume resource after verification is complete.

#### Snapshot best practices
{: #snapshot-best-practices}

- Regular snapshots. Take snapshots before major changes or updates.
- Retention policy. Use `retain` policy for critical VM snapshots.
- Testing. Regularly test snapshot restoration procedures.
- Documentation. Document snapshot schedules and retention policies.
- Monitoring. Monitor snapshot creation and storage consumption.

### File share replication
{: #file-share-replication}

{{site.data.keyword.cloud_notm}} File Shares on VPC support zone-to-zone replication for disaster recovery scenarios.

#### Understanding replication
{: #understanding-replication}

- Replication schedule. Replicas are updated regularly based on your specified schedule, as often as every 15 minutes.
- Replication scope. Within the same VPC, across different zones.
- Replica states. Replicas are read-only by default in the VPC.
- Visibility. Replications are not visible within the {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service cluster.

For more information, see [Replication and failover documentation](/docs/vpc?topic=vpc-file-storage-vpc-about&interface=ui#fs-repl-failover-overview).

#### Using replicas for VM recovery
{: #replica-recovery}

To create a VM from a replica file share, follow these steps:

##### Step 1: Remove the replication relationship
{: #remove-replication}

Before you can use a replica, you must remove the replication relationship to make it writable.

1. In the {{site.data.keyword.cloud_notm}} console, go to **VPC Infrastructure** > **File Shares**.
2. Locate your replica file share.
3. Follow the instructions to [remove the replication relationship](/docs/vpc?topic=vpc-file-storage-manage-replication&interface=ui#fs-remove-replication).

##### Step 2: Create a mount target
{: #create-mount-target}

Create a mount target for the replica file share by using security group access mode:

1. In the {{site.data.keyword.cloud_notm}} console, select your replica file share.
2. Click **Create mount target**.
3. Configure the mount target:
   - **Access mode**: **Security group**.
   - **Security group**: Select `kube-<clusterID>`, which is your cluster's security group.
   - **VNI**: Select the appropriate virtual network interface.
4. Click **Create**.

For detailed instructions, see [Creating a mount target in the console](/docs/vpc?topic=vpc-file-storage-create&interface=ui#fs-create-mount-target-ui).

##### Step 3: Create a static PV and PVC
{: #create-static-pv-pvc}

Create a static `PersistentVolume` and `PersistentVolumeClaim` for the replica file share.

Example static PV:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: replica-pv
spec:
  capacity:
    storage: 100Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ibmc-vpc-file-500-iops
  csi:
    driver: vpc.file.csi.ibm.io
    volumeHandle: <file-share-id>:<mount-target-id>
    volumeAttributes:
      nfsServerPath: <nfs-server-path>
```
{: codeblock}

Example static PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: replica-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Gi
  storageClassName: ibmc-vpc-file-500-iops
  volumeName: replica-pv
```
{: codeblock}

For detailed instructions on creating static PV/PVC, see [Attaching existing file storage to an app](/docs/openshift?topic=openshift-storage-file-vpc-apps#vpc-add-file-static).

##### Step 4: Create a bootable volume from the static PVC
{: #create-boot-from-static}

To generate a bootable volume from your static PVC in the catalog, perform the following steps:

1. Go to **Virtualization** > **Catalog** > **InstanceTypes**.
2. Click **Add volume**.
3. Configure the volume:
   - **Source type**: **Use existing Volume**.
   - **Namespace**: Select the namespace that contains your static PVC.
   - **Volume name**: Select your static PVC.
   - **Destination StorageClass**: Select the appropriate class.
   - **Destination project**: Select `openshift-virtualization-os-images`.
4. Click **Save**.

##### Step 5: Create and verify the VM
{: #create-verify-vm-replica}

To start and validate the recovered virtual machine from the replica bootable volume, perform the following steps:

1. Create a VM from the bootable volume.
2. Verify that the VM starts successfully.
3. Verify that your data from the original file share is present.
4. Delete temporary resources (static PV, static PVC, and bootable volume) after verification is complete.

### Backup solutions
{: #backup-solutions}

Although {{site.data.keyword.cloud_notm}} File Storage for VPC provides snapshots for point-in-time recovery, comprehensive backup solutions offer more protection.

Veeam&reg; Kasten&trade; is validated to work with {{site.data.keyword.cloud_notm}} File Storage for VPC on {{site.data.keyword.redhat_openshift_notm}}. It provides Kubernetes-native data protection with {{site.data.keyword.redhat_openshift_notm}} Virtualization support and incremental snapshot capabilities for {{site.data.keyword.cloud_notm}} File Shares. For more information, see the [Veeam Kasten reference architecture (PDF)](https://www.veeam.com/solution-briefs/veeam-kasten-and-red-hat-openshift-virtualization-reference-architecture_wp.pdf){: external}.

## Monitoring and troubleshooting
{: #monitoring-troubleshooting}

Use this decision tree to identify the right troubleshooting section:

- PVC is not binding? → See [PVC remains in pending state](#pvc-pending).
- VM is not starting? → See [Virtual machine creation fails with a clone error](#vm-clone-error).
- `CDIStorageProfilesIncomplete` alert or VM creation fails with an incomplete `StorageProfile` error? → See [StorageProfile is incomplete](#storageprofile-incomplete).
- Cannot access file share? → See [File share mount fails](#mount-failures).
- Slow VM performance? → See [Storage performance is degraded](#performance-issues).

### Monitoring file storage
{: #monitoring-storage}

#### Check PVC status
{: #check-pvc-status}

```bash
oc get pvc -A
```
{: codeblock}

Look for PVCs in `Bound` status. PVCs stuck in `Pending` indicate provisioning issues.

#### Check File Storage CSI pods
{: #check-csi-pods}

```bash
oc get pods -n kube-system | grep vpc-file-csi
```
{: codeblock}

All CSI pods need to be in the `Running` state.

#### View PVC events
{: #view-pvc-events}

```bash
oc describe pvc <pvc-name> -n <namespace>
```
{: codeblock}

Check the events section for error messages.

### Common issues and solutions
{: #common-issues}

#### PVC remains in pending state
{: #pvc-pending}

Symptoms:

- PVC remains in `Pending` state
- VM fails to start

Common causes:

1. Invalid IOPS and capacity combination

   Error message:

   ```bash
   failed to provision volume with StorageClass "ibmc-vpc-file-3000-iops":
   rpc error: code = InvalidArgument desc = {RequestID: xxx,
   BackendError: {Code:shares_profile_capacity_iops_invalid,
   Description:The capacity or IOPS specified in the request is not valid for the 'dp2' profile}}
   ```
   {: screen}

   Solution: Delete the PVC and re-create it with a valid capacity or IOPS combination according to the [dp2 profile specifications](/docs/vpc?topic=vpc-file-storage-profiles&interface=ui#dp2-profile).

   Prevention: To avoid this error for future PVCs, use a `StorageClass` that rounds up the PVC capacity to the minimum for the IOPS tier, such as `ibmc-vpc-file-ocpvirt-1000-iops` or `ibmc-vpc-file-ocpvirt-3000-iops`. For more information, see [Using `StorageClass` objects that round up capacity for IOPS](#capacity-roundoff-for-iops).

2. CSI driver not running

   Solution: Check CSI driver pods and restart them if necessary:

   ```bash
   oc get pods -n kube-system | grep vpc-file-csi
   oc delete pod <csi-pod-name> -n kube-system
   ```
   {: codeblock}

3. Resource group mismatch

   Solution: If your cluster and VPC are in different resource groups, create a custom `StorageClass` with the VPC resource group ID.

#### StorageProfile is incomplete
{: #storageprofile-incomplete}

Symptoms:

- The **Overview** page in the {{site.data.keyword.redhat_openshift_notm}} web console shows an informational alert named `CDIStorageProfilesIncomplete`.
- VM creation fails.

The alert message is similar to:

```text
CDIStorageProfilesIncomplete
Incomplete StorageProfile <ibmc-vpc-file-...-storage-class>, accessMode/volumeMode cannot be inferred by CDI for PVC population request.
```
{: screen}

Cause: The CDI fix that recognizes the `vpc.file.csi.ibm.io` provisioner is available only in {{site.data.keyword.redhat_openshift_notm}} Virtualization 4.21.17 or later and 4.22.7 or later. Without the fix, CDI cannot infer the `accessModes` and `volumeMode` values, and the `StorageProfile` stays incomplete. Clusters that run earlier versions, including clusters that are upgraded from 4.21 to 4.22, might not include the fix.

Solution: Verify the `StorageProfile` and, if it is incomplete, configure it manually.

1. Check the installed {{site.data.keyword.redhat_openshift_notm}} Virtualization version:

   ```bash
   oc get csv -n openshift-cnv
   ```
   {: codeblock}

2. Check whether CDI populated the `StorageProfile` status. For example:

   ```bash
   oc get storageprofile.cdi.kubevirt.io ibmc-vpc-file-500-iops -o yaml
   ```
   {: codeblock}

   If the `status` section includes `claimPropertySets` with the `accessModes` and `volumeMode` values, as shown in [Verifying storage profile configuration](#verify-storageprofile), no action is needed.

3. If `claimPropertySets` is missing from the `status` section, patch all {{site.data.keyword.filestorage_vpc_full_notm}} `StorageProfile` objects:

   ```bash
   for sp in $(oc get storageprofile.cdi.kubevirt.io -o json | \
     jq -r '.items[] | select(.status.provisioner == "vpc.file.csi.ibm.io") | .metadata.name'); do
     oc patch storageprofile.cdi.kubevirt.io "$sp" --type=merge -p '{
       "metadata": {
         "annotations": {
           "cdi.kubevirt.io/minimumSupportedPvcSize": "10Gi"
         }
       },
       "spec": {
         "claimPropertySets": [
           {
             "accessModes": ["ReadWriteMany"],
             "volumeMode": "Filesystem"
           },
           {
             "accessModes": ["ReadWriteOnce"],
             "volumeMode": "Filesystem"
           }
         ],
         "cloneStrategy": "copy"
       }
     }'
   done
   ```
   {: codeblock}

4. Run the command from step 2 again to confirm that the `StorageProfile` is populated.

#### Virtual machine creation fails with a clone error
{: #vm-clone-error}

Symptoms:

- VM creation fails when the VM disk uses a different `StorageClass` than the boot volume template.
- The clone operation fails with the `shares_profile_capacity_iops_invalid` error.

Cause: The boot volume template was created in a `StorageClass` with a lower IOPS tier and a smaller size, such as 30 GiB on 500 IOPS. The VM disk uses a `StorageClass` with a higher IOPS tier, such as 3000 IOPS, which requires a larger minimum capacity. With snapshot-based cloning, CDI creates a temporary restore PVC that keeps the source snapshot size. As a result, the size is not valid for the target `StorageClass`. For more information, see [Understanding minimum PVC size annotation](#minimum-pvc-size-concept).

Solution: Use one of the following options:

- Use a `StorageClass` that rounds up capacity for the VM disk, such as `ibmc-vpc-file-ocpvirt-1000-iops` or `ibmc-vpc-file-ocpvirt-3000-iops`. For more information, see [Using `StorageClass` objects that round up capacity for IOPS](#capacity-roundoff-for-iops).
- Use the host-assisted clone strategy. Set `cloneStrategy` to `copy` for the `StorageClass` of the VM disk, and set `dataImportCronSourceFormat` to `pvc` for the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`. For more information, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).

#### File share mount fails
{: #mount-failures}

Symptoms:

- Pods cannot mount file shares.
- Mount errors in pod events.

Common causes:

1. Security group misconfiguration

   Solution: Verify that the file share is in the correct security group (`kube-<clusterID>`).

2. Network connectivity issues

   Solution: Verify that worker nodes can reach the file share mount target IP address.

#### Storage performance is degraded
{: #performance-issues}

Symptoms:

- Slow VM startup times.
- High I/O latency.

Solutions:

1. Increase the IOPS. Adjust the IOPS of the file share. For more information, see [Adjusting IOPS for zonal file shares](#adjusting-iops).
2. Check file share utilization. Verify that the file share is not at capacity.
3. Review VM resource allocation. Verify that VMs have adequate CPU and memory.

## Best practices and recommendations
{: #best-practices}

Follow these architectural recommendations to optimize performance, storage tiering, data protection, and operational efficiency for File Storage on {{site.data.keyword.redhat_openshift_notm}} Virtualization.

### Storage class selection
{: #storageclass-selection}

- Data disks. Match IOPS to workload requirements based on application needs.
- Development and test. Use lower IOPS tiers for cost-effective nonproduction workloads.
- Clone strategy. Use the host-assisted clone strategy. Set `cloneStrategy: copy` for the destination `StorageClass` of the VM disks, and set `dataImportCronSourceFormat: pvc` for the {{site.data.keyword.redhat_openshift_notm}} Virtualization default `StorageClass`. This strategy does not require a `Retain` reclaim policy. For more information, see [Configure the host-assisted clone strategy](#config-host-assisted-clone).

### Capacity planning
{: #capacity-planning}

- Size VMs appropriately. Plan VM disk sizes based on workload requirements and application data needs.
- Validate IOPS. Always verify that capacity and IOPS combinations are valid for the dp2 profile. For more information, see [IOPS and capacity relationship for zonal file shares](#iops-capacity).
- Plan for growth. Account for snapshot storage and data growth over time.
- Optimize costs. Use appropriate IOPS tiers to balance performance and cost.

### High availability
{: #high-availability}

- Multi-zone deployment. Deploy worker nodes across multiple zones for high availability.
- WaitForFirstConsumer. Use this binding mode to help ensure that VMs and storage are colocated in the same zone.
- Replication. Consider file share replication for critical workloads. For more information, see [File share replication](#file-share-replication).
- Regular backups. Implement automated backup policies by using tools such as Veeam Kasten.

### Security
{: #security}

- Security groups. Verify that file shares are assigned to the `kube-<clusterID>` security group.
- Access control. Use Kubernetes RBAC to control PVC access and permissions.
- Data encryption. Ensure default provider encryption at rest meets compliance requirements.
- Network isolation. Use VPC network ACLs for additional network security.

## Migration from VMware
{: #vmware-migration}

If you migrate from VMware&reg; to {{site.data.keyword.redhat_openshift_notm}} Virtualization with {{site.data.keyword.cloud_notm}} File Storage for VPC, review the following storage comparison and migration considerations.

### Storage comparison
{: #storage-comparison}

The following table compares VMware vSphere storage concepts with their equivalents in {{site.data.keyword.redhat_openshift_notm}} Virtualization.

| VMware vSphere | {{site.data.keyword.redhat_openshift_notm}} Virtualization with File Storage |
| ---------------- | ------------------------------------------- |
| VMFS / vSAN | NFS-based {{site.data.keyword.cloud_notm}} File Storage for VPC |
| Storage policies | `StorageClass` objects |
| vMotion | Live migration (with `ReadWriteMany`) |
| Storage vMotion | Supported by using Migration Toolkit for Containers Operator |
| Snapshots | `VolumeSnapshot` objects |
| Linked clones | Not supported by File Storage |
{: caption="Storage feature comparison between VMware vSphere and {{site.data.keyword.redhat_openshift_notm}} Virtualization" caption-side="bottom"}

### Migration considerations
{: #migration-considerations}

- Storage type. {{site.data.keyword.filestorage_vpc_full_notm}} provides NFS-based storage versus block storage in vSAN.
- Performance. Evaluate IOPS requirements and select appropriate `StorageClass` objects.
- Snapshots. Plan snapshot strategies for data protection. For more information, see [Snapshots and data protection](#snapshots).
- Backup tools. Veeam Kasten provides VMware-like backup capabilities.
- Testing. Thoroughly test migrated workloads for performance and function.

## Summary
{: #summary}

{{site.data.keyword.cloud_notm}} File Storage for VPC provides NFS-based storage for {{site.data.keyword.redhat_openshift_notm}} Virtualization workloads on {{site.data.keyword.redhat_openshift_notm}} Kubernetes Service. Key takeaways:

- Add-on installation. Install the add-on by using the {{site.data.keyword.cloud_notm}} console or CLI.
- Flexible performance. Multiple IOPS tiers to match workload requirements.
- Clone strategy. Use the host-assisted clone strategy (`cloneStrategy: copy`) for VM disk cloning.
- Data protection. Built-in snapshots and replication capabilities.
- High availability. Multi-zone access with `ReadWriteMany` support.

## Additional resources
{: #additional-resources}

- [File Storage for VPC documentation](/docs/openshift?topic=openshift-storage-file-vpc-install)
- [{{site.data.keyword.redhat_openshift_notm}} Virtualization documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/index){: external}
- [Storage class reference](/docs/openshift?topic=openshift-storage-file-vpc-sc-ref)
- [File Storage profiles](/docs/vpc?topic=vpc-file-storage-profiles&interface=ui#dp2-profile)
- [Troubleshooting File Storage](/docs/containers?topic=containers-ts-storage-vpc-file-eit-pvc-fails)
- [IBM Developer tutorial](https://developer.ibm.com/tutorials/openshift-virtualization-ibm-cloud/){: external}
