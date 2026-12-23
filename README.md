# ACME | Azure cloud migration lab

A December 2026 cloud infrastructure project for CPSC 253 at California State University, Fullerton. ACME is a simulated enterprise. The migration plan covered 20 VMs. The pilot deployed three in Azure West US 2, with validation still open.

## Network design

One Azure virtual network separated the three workloads into subnets with network security groups. Effective firewall behavior still required testing.

![Diagram of the pilot network](docs/01-Azure-Network.png)

## Disk migration

The first direct upload failed. The alternative was to convert a split VMware disk to a fixed VHD with QEMU, stage the compressed archive in Blob Storage, then extract it on a temporary Ubuntu VM and use AzCopy to transfer it to managed storage. The 2.37 minutes measured only the final cloud-side copy.

![Transfer summary and AzCopy output](docs/02-Disk-Transfer.png)

## Verification

| Workload | Observed | Outstanding |
| --- | --- | --- |
| Windows Server 2022 | New Active Directory domain, DNS and NTDS running | Review DNS warning. Existing identities were outside this pilot. |
| Kali Linux | 20 GiB disk copied successfully, VM deployed | Verify complete boot and SSH access |
| Metasploitable 2 | Login screen observed on the isolated lab VM | Verify private connectivity and file checks |

![Windows service status](docs/03-Domain-Services.png)

This portfolio contains a diagram and selected lab evidence. It excludes VM images, keys and account details. The other 17 VMs were planned for later waves.
