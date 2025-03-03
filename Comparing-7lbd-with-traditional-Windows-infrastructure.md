<html><head></head><body><p>Below is the revised GitHub Wiki page with the updated traditional infrastructure details in the comparative analysis table:</p>
<hr>
<h1>Comparison of Windows VM Deployment in HPC: 7lbd vs. Traditional Infrastructure</h1>
<h2>Overview</h2>
<p>Running Windows virtual machines in high-performance computing (HPC) environments comes with unique challenges. Traditional Windows infrastructure often requires maintaining dedicated user accounts, managing Active Directory, and making each session or server unique on the network (e.g., via sysprep, custom scripts, etc). Furthermore, most traditional environments require Windows Server operating systems—with their associated licensing costs and structural requirements—adding additional complexity. In contrast, the <a href="https://github.com/your-repo/7lbd">7lbd</a> open source project offers a new approach tailored to HPC needs by leveraging standard HPC resources, Open OnDemand, and network namespaces. This approach uses Windows 11 licenses on a per-seat basis, providing a different and often less expensive connection paradigm.</p>
<h2>7lbd: A New Approach for HPC Windows VMs</h2>
<p>7lbd introduces several innovative ideas to simplify Windows VM deployment in HPC centers:</p>
<ul>
<li>
<p><strong>Dynamic VM Deployment:</strong></p>
<ul>
<li>Uses QEMU-KVM to run Windows VMs on any available cluster node.</li>
<li>VMs are instantiated within a network namespace based on a read-only VM image, with an overlay file stored in the job’s <code>/tmp</code> space.</li>
<li>All changes to the VM are temporary and are deleted with the VM overlay file at the end of the job.</li>
</ul>
</li>
<li>
<p><strong>User Access &amp; Account Management:</strong></p>
<ul>
<li>Users do not receive individual Windows accounts. Instead, a generic Windows account is used on each VM.</li>
<li>Only one user is allowed to log into each VM, mitigating the security implications of having multiple users on the same machine.</li>
<li>The shared account’s password is dynamically changed by Open OnDemand each time the VM boots.</li>
</ul>
</li>
<li>
<p><strong>Integrated File Access:</strong></p>
<ul>
<li>A wide-open Samba server is launched as part of the job (running under the job owner’s privileges) to provide seamless access to the user's own files on the host node.</li>
<li>Since the Samba server runs as the user, <code>smbd</code> can only access files that the user is permitted to access.</li>
<li>Running Samba within a network namespace ensures that no process outside this namespace can reach the Samba server.</li>
</ul>
</li>
<li>
<p><strong>VM Maintenance:</strong></p>
<ul>
<li>Maintenance of the VMs is managed by periodically booting a read-write copy of the VM.</li>
<li>Windows Update is run on this image, and once updated, the image is used for subsequent jobs.</li>
</ul>
</li>
<li>
<p><strong>Administrative Simplification:</strong></p>
<ul>
<li>There is no need to maintain multiple Windows user accounts.</li>
<li>There is also no need for Active Directory or any of its associated overhead—the VMs do not interact with any other machines on the network, have no internet access, and will never see another Microsoft client or server.</li>
<li>Eliminates the need for sysprepping, further reducing administrative overhead.</li>
</ul>
</li>
</ul>
<h2>Traditional Windows Infrastructure in HPC</h2>
<p>In contrast, the traditional approach to providing Windows desktops in an HPC environment typically involves:</p>
<ul>
<li>
<p><strong>Physical Windows Servers:</strong></p>
<ul>
<li>Instead of deploying multiple Windows 11 VMs, traditional setups utilize physical Windows Servers.</li>
<li>Users connect to these servers via Remote Desktop Protocol (RDP), with multiple sessions allowed on a large server.</li>
</ul>
</li>
<li>
<p><strong>Windows Server Environment:</strong></p>
<ul>
<li>These environments use Windows Server operating systems, which come with specific licensing costs and require a dedicated licensing structure.</li>
<li>These setups generally involve higher costs compared to using Windows 11 licenses on a per-seat basis.</li>
</ul>
</li>
<li>
<p><strong>Individual Account Management:</strong></p>
<ul>
<li>Each user is given a separate Windows account, which must be managed and synchronized with an Active Directory environment.</li>
</ul>
</li>
<li>
<p><strong>Centralized Management Tools:</strong></p>
<ul>
<li>Systems administrators rely on centralized services (e.g., Active Directory, group policies) to maintain and secure the environment.</li>
</ul>
</li>
<li>
<p><strong>File Sharing:</strong></p>
<ul>
<li>File access is typically managed via standard network shares or mapped drives, requiring additional configuration and security measures.</li>
</ul>
</li>
</ul>
<h2>Comparative Analysis</h2>
<p>Below is a summary table that highlights the key differences between 7lbd and traditional infrastructure:</p>

Aspect | 7lbd (HPC-based Windows VMs) | Traditional Windows Infrastructure
-- | -- | --
VM Deployment | Dynamic deployment via QEMU-KVM on any cluster node; VM changes are temporary and discarded at job end | Deployed on physical Windows Servers where users connect via RDP sessions on large servers
OS & Licensing | Uses Windows 11 licenses (one seat per VM), lowering licensing costs | Relies on Windows Server OS with higher licensing costs and more complex licensing structures
User Account Model | Shared generic Windows account; password changed dynamically via Open OnDemand; one user per VM | Individual Windows accounts managed via Active Directory
Administrative Overhead | Low – No need for per-user management or Active Directory; simplified maintenance through periodic updates | High – Involves maintaining multiple user accounts and centralized management tools
File Access | Integrated wide-open Samba server provides access to job owner’s files in the job namespace | Standard network file sharing requiring explicit configuration and user permissions
Flexibility & Scalability | Highly flexible; deploys on available nodes without dedicated hardware provisioning | Less flexible; dependent on physical servers and static configuration


<h2>Benefits of the 7lbd Approach</h2>
<ul>
<li>
<p><strong>Reduced Administrative Complexity:</strong><br>
Systems administrators avoid the burden of managing individual Windows accounts and maintaining an Active Directory environment.</p>
</li>
<li>
<p><strong>Cost Efficiency:</strong><br>
Lower licensing costs through the use of Windows 11 licenses on a per-seat basis compared to the traditional Windows Server environment.</p>
</li>
<li>
<p><strong>Optimized HPC Resource Utilization:</strong><br>
By dynamically launching VMs on any available cluster node, HPC centers can maximize resource usage.</p>
</li>
<li>
<p><strong>Enhanced Security &amp; User Experience:</strong><br>
With only one user per VM and dynamic account management, security risks associated with shared user environments are minimized, while users receive a consistent desktop experience via Open OnDemand.</p>
</li>
</ul>
<h2>Considerations for Traditional Infrastructure</h2>
<ul>
<li>
<p><strong>Stability &amp; Familiarity:</strong><br>
Organizations already invested in traditional Windows management practices may find comfort in the established processes.</p>
</li>
<li>
<p><strong>Centralized Control:</strong><br>
Traditional setups offer tight control over user accounts and policies via Active Directory, which may be essential for some regulatory or security contexts.</p>
</li>
</ul>
<h2>Conclusion</h2>
<p>For HPC centers looking to modernize and streamline their Windows desktop deployment, 7lbd offers a compelling alternative. Its dynamic, user-friendly approach eliminates many of the overheads associated with traditional Windows infrastructure, making it particularly well-suited for high-demand, flexible computing environments. However, organizations must weigh these benefits against any specific requirements for centralized control and long-standing management practices.</p>
<hr>
<p>Feel free to further adjust or expand any sections to best fit your needs.</p></body></html>Below is the revised GitHub Wiki page with the updated traditional infrastructure details in the comparative analysis table:

---

# Comparison of Windows VM Deployment in HPC: 7lbd vs. Traditional Infrastructure

## Overview

Running Windows virtual machines in high-performance computing (HPC) environments comes with unique challenges. Traditional Windows infrastructure often requires maintaining dedicated user accounts, managing Active Directory, and making each session or server unique on the network (e.g., via sysprep, custom scripts, etc). Furthermore, most traditional environments require Windows Server operating systems—with their associated licensing costs and structural requirements—adding additional complexity. In contrast, the [[7lbd](https://github.com/your-repo/7lbd)](https://github.com/your-repo/7lbd) open source project offers a new approach tailored to HPC needs by leveraging standard HPC resources, Open OnDemand, and network namespaces. This approach uses Windows 11 licenses on a per-seat basis, providing a different and often less expensive connection paradigm.

## 7lbd: A New Approach for HPC Windows VMs

7lbd introduces several innovative ideas to simplify Windows VM deployment in HPC centers:

- **Dynamic VM Deployment:**  
  - Uses QEMU-KVM to run Windows VMs on any available cluster node.
  - VMs are instantiated within a network namespace based on a read-only VM image, with an overlay file stored in the job’s `/tmp` space.
  - All changes to the VM are temporary and are deleted with the VM overlay file at the end of the job.

- **User Access & Account Management:**  
  - Users do not receive individual Windows accounts. Instead, a generic Windows account is used on each VM.
  - Only one user is allowed to log into each VM, mitigating the security implications of having multiple users on the same machine.
  - The shared account’s password is dynamically changed by Open OnDemand each time the VM boots.

- **Integrated File Access:**  
  - A wide-open Samba server is launched as part of the job (running under the job owner’s privileges) to provide seamless access to the user's own files on the host node.
  - Since the Samba server runs as the user, `smbd` can only access files that the user is permitted to access.
  - Running Samba within a network namespace ensures that no process outside this namespace can reach the Samba server.

- **VM Maintenance:**  
  - Maintenance of the VMs is managed by periodically booting a read-write copy of the VM.
  - Windows Update is run on this image, and once updated, the image is used for subsequent jobs.

- **Administrative Simplification:**  
  - There is no need to maintain multiple Windows user accounts.
  - There is also no need for Active Directory or any of its associated overhead—the VMs do not interact with any other machines on the network, have no internet access, and will never see another Microsoft client or server.
  - Eliminates the need for sysprepping, further reducing administrative overhead.

## Traditional Windows Infrastructure in HPC

In contrast, the traditional approach to providing Windows desktops in an HPC environment typically involves:

- **Physical Windows Servers:**  
  - Instead of deploying multiple Windows 11 VMs, traditional setups utilize physical Windows Servers.
  - Users connect to these servers via Remote Desktop Protocol (RDP), with multiple sessions allowed on a large server.

- **Windows Server Environment:**  
  - These environments use Windows Server operating systems, which come with specific licensing costs and require a dedicated licensing structure.
  - These setups generally involve higher costs compared to using Windows 11 licenses on a per-seat basis.

- **Individual Account Management:**  
  - Each user is given a separate Windows account, which must be managed and synchronized with an Active Directory environment.

- **Centralized Management Tools:**  
  - Systems administrators rely on centralized services (e.g., Active Directory, group policies) to maintain and secure the environment.

- **File Sharing:**  
  - File access is typically managed via standard network shares or mapped drives, requiring additional configuration and security measures.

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

## Benefits of the 7lbd Approach

- **Reduced Administrative Complexity:**  
  Systems administrators avoid the burden of managing individual Windows accounts and maintaining an Active Directory environment.

- **Cost Efficiency:**  
  Lower licensing costs through the use of Windows 11 licenses on a per-seat basis compared to the traditional Windows Server environment.

- **Optimized HPC Resource Utilization:**  
  By dynamically launching VMs on any available cluster node, HPC centers can maximize resource usage.

- **Enhanced Security & User Experience:**  
  With only one user per VM and dynamic account management, security risks associated with shared user environments are minimized, while users receive a consistent desktop experience via Open OnDemand.

## Considerations for Traditional Infrastructure

- **Stability & Familiarity:**  
  Organizations already invested in traditional Windows management practices may find comfort in the established processes.

- **Centralized Control:**  
  Traditional setups offer tight control over user accounts and policies via Active Directory, which may be essential for some regulatory or security contexts.

## Conclusion

For HPC centers looking to modernize and streamline their Windows desktop deployment, 7lbd offers a compelling alternative. Its dynamic, user-friendly approach eliminates many of the overheads associated with traditional Windows infrastructure, making it particularly well-suited for high-demand, flexible computing environments. However, organizations must weigh these benefits against any specific requirements for centralized control and long-standing management practices.

---

Feel free to further adjust or expand any sections to best fit your needs.