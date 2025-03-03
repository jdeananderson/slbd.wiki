

# Comparison of Windows RDP Desktop deployment in HPC: 7lbd vs. Traditional Infrastructure

## Overview

Providing end users RDP access to Microsoft Windows in a high-performance computing (HPC) environments comes with unique challenges. Traditional Windows infrastructure often requires maintaining dedicated hardware, Microsoft user accounts and profiles, and managing an Active Directory. Furthermore, most traditional environments require Windows Server operating systems—with their associated licensing costs and structural requirements—adding additional complexity. In contrast, the [[7lbd](https://github.com/your-repo/7lbd)](https://github.com/your-repo/7lbd) open source project offers a new approach tailored to HPC needs by leveraging standard HPC resources, Open OnDemand, and network namespaces. This approach uses individual Windows 11 VMs running in network namespaces on your cluster using a completely different connection paradigm.

## Comparative Analysis

Below is a summary table that highlights the key differences between 7lbd and traditional infrastructure:

| **Aspect**             | **7lbd (HPC-based Windows VMs)**                                                     | **Traditional Windows Infrastructure**                                              |
|------------------------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **VM Deployment**      | Dynamic deployment via QEMU-KVM on any cluster node; VM changes are temporary and discarded at job end | Deployed on physical Windows Servers where users connect via RDP sessions on large servers |
| **OS & Licensing**     | Uses Windows 11 licenses (one seat per VM), lowering licensing costs                     | Relies on Windows Server OS with higher licensing costs and more complex licensing structures  |
| **User Account Model** | Shared generic Windows account; password changed dynamically via Open OnDemand; one user per VM | Individual Windows accounts managed via Active Directory                                |
| **Administrative Overhead** | Low – No need for per-user management or Active Directory; simplified maintenance through periodic updates | High – Involves maintaining multiple user accounts and centralized management tools     |
| **File Access**        | Integrated wide-open Samba server provides access to job owner’s files in the job namespace | Standard network file sharing requiring explicit configuration and user permissions     |
| **Flexibility & Scalability** | Highly flexible; deploys on available nodes without dedicated hardware provisioning | Less flexible; dependent on physical servers and static configuration          |





