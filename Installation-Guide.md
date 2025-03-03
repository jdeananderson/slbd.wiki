7lbd has a large number of moving parts.  This installation guide will help break down the process. 
## Prerequisites
These prerequisites are only for the "getting started" portion of the install which does not include integration with Slurm, Samba, Open OnDemand, the [[custom proxy| OOD Proxy]] or the security of a network namespace.  

### On cluster node(s)
- Virtualization must be enabled
- qemu-kvm
- container support (apptainer or similar)
- node.js

### On OnDemand server(s)
- Reverse proxy enabled to test connections to guacamole server running on cluster node

[[Getting Started|Getting Started]]
## Build a VM and get it running and tested
The following instructions will assist with building a VM and get it running on your cluster.  In these initial steps, we are not using Slurm to run jobs, and we are not going to be overly concerned about the security of the setup.  We are first making sure things are installed and running properly before adding layers of security.
The following apply to this initial proof of concept build:
- There will be no network namespace
- The Windows VM will be on your local network
- The Windows VM will use whatever accounts and passwords created when building the VM
- The guacd container will also be accessible on your network
- Samba will not be available
### Build a Windows VM
Instructions to [[build a Windows VM|Create-a-Windows-VM-image]] with all of the necessary drivers and OOD integration.  This most likely cannot be done on your cluster.
### Run a Windows VM on your cluster
Customize a pre-made script to [[get a Windows VM to boot on your cluster|Boot Windows VM on cluster]].  This will not be in a Slurm job yet.
### Build and test Guacamole
Use pre-made scripts to [[build the Guacamole client and server code | Build and test Guacamole]] and test for RDP connectivity to VM.  This will also not be in a Slurm job.

## Get Windows running in OOD with Slurm
### Install ISO NETNS Spank Plugin
Install, configure, and test the [[ISO NETNS plugin|ISO NETNS plugin]] to create a network namespace for Slurm jobs.

### Install 7lbd to Open OnDemand
[[Install the 7lbd Open OnDemand application| 7lbd OOD Install]]

### Run test jobs on Open OnDemand
[[Run test jobs|Run test jobs]]


## Windows customizations
### Configure Samba
[[Configure Samba on the VM|Configure Samba on the VM]]

