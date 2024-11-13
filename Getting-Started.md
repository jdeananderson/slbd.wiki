## Prerequisites

### On the OnDemand Server
- Open OnDemand Server with Slurm scheduler
- Slurm spank plugin support

### On cluster nodes
- Virtualization must be enabled
- qemu-kvm
- smbd must be installed, but not configured or running
- container support (apptainer or similar)
- node.js
- Slurm spank plugin support
## Quick Start Guide
It is highly recommended that you follow the following steps to create a working 7lbd system. There are many pieces to this system, and it is best to work on it one layer at a time.   Each step will make the project more complete and more secure.  It is recommended to start this project manually running each piece from a cluster node interactively until the instructions recommend that it is time to start using Open OnDemand or Slurm.
### Get windows running
- Create a Windows VM with the minimum requirements
- Make a read-only copy of the Windows VM available to your cluster nodes and make an qemu overlay file
- Get the read-only Windows VM running on your cluster node from a qemu-kvm command line.
- Connect to the Windows VM via RDP to verify RDP functionality.  Use Remmina or similar.
### Get guacamole working
- Download guacd docker container.  Convert as needed and get running on cluster node
- Run insecure_test_server.js on cluster node.  Test guacamole functionality by connecting directly to the insecure_test_server.js on the compute node.
- Test remote access by accessing insecure_test_server.js through the Open OnDemand reverse proxy
### Get samba working
It is not necessary to get samba working in order to test Guacamole.  It is however, much easier to test issues with samba running as an unprivileged user before running it in a network namespace.
- Install smbd on cluster node(s).  It does not need any services running on the cluster node.
- Alter start_samba.sh.erb to include relevant shares and try running the commands from the script to start the samba server
- RDP/VNC to Windows VM and attempt to connect to configured shares by UNC path.



- Add entry for samba server in Windows VM hosts file
- Add mapped drives for Windows user

## Basic Concepts
- Core concept 1: Brief explanation
- Core concept 2: Brief explanation
- Core concept 3: Brief explanation

