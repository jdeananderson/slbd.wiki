
<img align="right" src="https://github.com/user-attachments/assets/343c6666-e3a0-4ce4-94ab-fc391e4f1b1f" width="250">

**7lbd** ("Seven Layer Bean Dip") allows users to launch and access a Microsoft Windows Desktop via [Open OnDemand](https://openondemand.org/) without requiring additional Windows infrastructure. It treats Microsoft Windows as "just another Open OnDemand application," similar to JupyterLab, MATLAB, or VSCode, and provides users with access to their files in a secure and isolated environment.

## Project Status
[![Build Status](placeholder-badge-url)]()
[![Latest Release](placeholder-badge-url)]()
[![License](placeholder-badge-url)]()

## Features
- Run Windows VMs on cluster nodes and make interactive sessions available through Open OnDemand.
- Utilize Apache Guacamole to provide RDP access over the web, through an already existing Open OnDemand reverse proxy, without client-side software.
- Windows VM has access to user files on host cluster node, but no other network access.

## Getting started
The [[getting started guide|Getting Started]] walks a systems administrator though the process of installing and testing all vital components of the 7lbd project without any of the security or Open OnDemand features included.  It simply allows a technology preview to see if the performance and features of the system matches expectations before spending the time to complete the necessary security and Open OnDemand integration tasks.

## License Information
[Include license text or link]