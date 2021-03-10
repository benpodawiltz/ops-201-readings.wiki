# VEEAM 
> How to: Get Started with Veeam Backup Free Edition

### What is it?
1. Free tool for backing up VMs
2. Recently released v7 which includes __12__ powerful features
    1. VeeamZIP Backup
    2. Veeam Explorer for Exchange
    3. Veeam Explorer for Storage Snapshots
    4. Veeam Explorer for SharePoint
    5. Quick Migration for VMware
    6. File Copy Job
    7. VM Copy Job
    8. FastSCP Editor
    9. Native tape support
    10. File level recovery from backup
    11. Whole VM recovery from backup
    12. VM file recovery from backup (VMX, VHD, VMDK, etc.)

**Most Popular Features**
1. VeeamZip - adhoc backup of a running VM, easily copy a backup to another host without having to power off OG
2. Powerful and flexible restores - recovery scenarios such as recovery of entire VM, guest OS files, and individual application items
3. Quick Migration - migrates a live VM between hosts or datastores with minimal downtimes and w/o required clusters

## VeeamZIP
1. Create backups of running VMs
2. Specify two things - the VM backup and where resulting file will go
3. Compressed ~about 1/2 of actual usage
4. VeeamZIP is helpful when:
***you need to update a VM***
***You need to archive a VM***
***you need to copy a VM to a remote host/testlab***

## Powerful and Flexible Restores
1. Restoring VM files (.vdmk, .vmx, .vhd, .vhdx, .xml, and others for Hyper-V)
2. Restoring an entire VM
3. Restoring VM disks (VMware)
4. Restore guest OS files (NFTS/FAT) on WIN including a Wizard and virtual helper

## Quick Migration
1. Migrate live VMs between hosts or datastores w/o clusters, shared storage or advanced functionality
2. Good with slow or high latency connections

## Additional v7 Features
1. Native tape support: store individual files and VM backups on standalone tape drives and tape libraries (physical or virtual)
    a. Good replacement for NTBackup, supports formats from NTBackup

2. Advanced Support for VMware vCloud Director - enhanced backup and recovery support for VMware vCLoud
Director (vCD). Restore VMs and vApps directly back to OG vCD location or to a new vCD location

3. Veeam Explorer for Microsoft SharePoint
    a. search for individual items
    b. recover items quickly w/o agents
    c. send restored items as email attachments

**Recovers items without pulling the whole VM image into production storage**

4. Veeam Explorer for Microsoft Exchange - quick and easy restore of items from backups of MS Exchange VMs. Search for individual Exchange items (emails, notes, task, etc) save mailbox items as .msg files and send as attachments via email

5. Parallel processing of virtal disks within VMs - simultaneously handle several virtual disks inside one VM

6. Ignoring empty blocks - v7 VeeamZIP detects and does not backup empty blocks

7. Hardware-accelerated compression - new compression algorithm takes into account CPU resources on a backup server using SSE extensions. Reduces workload on backup proxies, server usage up to 10x compared to previous compression level. Increased performance as a result

[Source:https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html ]

