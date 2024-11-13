## Prerequisites
These prerequisites are only for the "getting started" portion of the install that does not include integration with Open OnDemand or the security of a network namespace.  The getting started guide is meant to be a starting point to get a Windows VM running in your environment, and connect to it via Guacamole.  These instructions are meant as a starting point, but be warned that this will put a Windows VM on your cluster network that can be accessed by RDP.

### On cluster node(s)
- Virtualization must be enabled
- qemu-kvm
- container support (apptainer or similar)
- node.js
- (Optional) smbd must be installed, but not configured or running

## Quick Start Guide
It is highly recommended that you use the following steps to create a working 7lbd system. There are many pieces to this system, and it is best to work on it one layer at a time. It is recommended to start this project running each piece manually from a cluster node interactively until the instructions recommend that it is time to start using Open OnDemand or Slurm.

### Get windows running
- Create a Windows VM with the minimum requirements
- Make a read-only copy of the Windows VM available to your cluster nodes and make an qemu overlay file
- Get the read-only Windows VM running on your cluster node from a qemu-kvm command line.
- Connect to the Windows VM via RDP to verify RDP functionality.  Use Remmina or similar.
### Get guacamole working
- Download guacd docker container.  Convert as needed and get running on cluster node
- Run insecure_test_server.js on cluster node.  Test guacamole functionality by connecting directly to the insecure_test_server.js on the compute node.
- Test remote access by accessing insecure_test_server.js through the Open OnDemand reverse proxy
### Get samba working (optional)
It is not necessary to get samba working in order to test Guacamole.  It is however, much easier to test issues with samba running as an unprivileged user before running it in a network namespace.
- Install smbd on cluster node(s).  It does not need any services running on the cluster node.
- Use the insecure_smbd_test.sh to create a test share from /tmp on the host and verify that it can be accessed from the Windows VM.




- Add entry for samba server in Windows VM hosts file
- Add mapped drives for Windows user

## Basic Concepts
- Core concept 1: Brief explanation
- Core concept 2: Brief explanation
- Core concept 3: Brief explanation

