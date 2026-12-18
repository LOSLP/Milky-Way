# Incorrect Storage Partitioning

## Date

22/10/2026

## Symptom

During the Rocky Linux installation on my data center server, I did not properly plan the storage architecture. This oversight eventually led 
to a problem in a later stage of the lab.

By default, the Rocky Linux installer created two partitions: `/dev/sda1`, containing the `/boot` filesystem, and `/dev/sda2`, configured with 
LVM and containing the logical volumes used for `/`, `swap`, and `/home`.

This became an issue because my goal was to keep the Incus storage pool separate from the rest of the operating system, making backup 
operations, container management, and general administration easier.

The following image shows the initial storage layout:

<img width="725" height="190" alt="image" src="https://github.com/user-attachments/assets/407953b9-3f48-4b58-8604-38047531c87a" />

## Diagnosis

After examining the partition layout in more detail, I noticed that `/dev/sda2` had been configured as an LVM Physical Volume. This was 
potentially convenient for my requirements because LVM allows multiple logical volumes to be created within a Volume Group, each functioning 
independently from the others, similar to separate partitions.

This meant I could potentially create a dedicated Logical Volume for Incus without needing an additional physical partition.

However, I identified another problem. During the operating system installation, all available space in the Volume Group had already been 
allocated to the logical volumes created by the installer: `/`, `swap`, and `/home`.

As a result, there was no free space available in the Volume Group to create the dedicated Logical Volume for Incus.

Furthermore, the logical volumes had been created using the XFS filesystem by default. Since XFS does not support filesystem shrinking, reducing 
the size of the existing filesystems was not a viable option.

To investigate the storage configuration, I used the following commands:

### Storage inspection commands

```bash
lsblk -f
```

```bash
pvs
```

```bash
vgs
```

```bash
lvs
```

The following image shows the storage information collected during the investigation:

<img width="1020" height="424" alt="image" src="https://github.com/user-attachments/assets/1b535fe4-77ef-4f55-a42c-fdca51b45fda" />

## Correction

One possible alternative would have been to remove the `/home` Logical Volume, back up its contents, and use the released space to create the 
dedicated Incus Logical Volume. At the time, `/home` occupied 70.5 GiB, despite containing only approximately 32 KiB of data. This would have 
provided more than enough space for the lab.

However, since the lab was still in its early stages and there were no relevant files that needed to be preserved, reinstalling the system was 
a more straightforward approach. It also allowed me to apply what I had learned about storage analysis, partition planning, and filesystem 
management.

I do not consider this decision a technical failure. Instead, it was a valuable learning experience that reinforced the importance of planning 
the server's storage architecture before installation.

During the reinstallation, I planned the storage layout more carefully, allocating most of the available storage capacity to Incus.

The new layout was configured as follows:
### Physical partitions

|Partition|Size|Type|Purpose|
|---|---|---|---|
|`/dev/sda1`|1 GiB|XFS|`/boot`|
|`/dev/sda2`|149 GiB|LVM2|LVM Physical Volume|
### Logical volumes

|Logical Volume|Size|Filesystem|Mount point / Purpose|
|---|---|---|---|
|Root|25 GiB|XFS|`/`|
|Swap|8 GiB|Swap|Swap space|
|Incus|100 GiB|XFS|Dedicated Incus storage|

I intentionally left approximately 16 GiB unallocated within the Volume Group. This provides additional flexibility for future storage 
requirements, such as expanding existing logical volumes or handling unexpected situations.

The following image shows the final storage layout after the reinstallation:

<img width="1016" height="557" alt="image" src="https://github.com/user-attachments/assets/dec2403f-b18d-469b-aa47-bb52efe59b17" />
