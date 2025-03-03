
<img align="right" src="https://github.com/user-attachments/assets/343c6666-e3a0-4ce4-94ab-fc391e4f1b1f" width="250">

**7lbd** ("Seven Layer Bean Dip") allows users to launch and access a Microsoft Windows Desktop via [Open OnDemand](https://openondemand.org/) without requiring any additional Windows infrastructure. It treats Microsoft Windows as "just another Open OnDemand application," similar to JupyterLab, MATLAB, or VSCode, and provides users with access to their files in a secure and isolated environment.

## Project Status
[![Build Status](placeholder-badge-url)]()
[![Latest Release](placeholder-badge-url)]()
[![License](placeholder-badge-url)]()

## Features
- Run Windows VMs on cluster nodes and make interactive sessions available through Open OnDemand.
- Utilizes [[3 different optional methods to deliver a desktop| Connecting to a VM in a Network Namespace with 7lbd]]; web-based RDP for speed and convenience, web-based VNC console access intended for systems administrators, and direct RDP access through standard clients through a [[custom proxy| OOD Proxy]] for maximum performance and utility.
- The Windows VM, desktop visualization processes, and the integrated samba server all run in a network namespace, limiting job network traffic to job processes only.  
- User files on the host node are available through an integrated samba server.
- Access into the network namespace is provided only for an incoming guacamole connection, or from an RDP client accessed through the [[ custom proxy|OOD Proxy]]. .

## Getting started
The [[getting started guide|Getting Started]] is a a commentary by the author about the install process to give you an idea of what to expect to get 7lbd running without having to read through the [[Installation Guide|Installation-Guide]].  The installation process has many steps, and this guide will give a 10,000 ft view of what to expect.

## License Information
[Include license text or link]