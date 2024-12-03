## Prerequisites
These prerequisites are only for the "getting started" portion of the install that does not include integration with Open OnDemand or the security of a network namespace.  The getting started guide is meant to be a starting point to get a Windows VM running in your environment, and connect to it via Guacamole.  These instructions are meant as a starting point, but be warned that this will put a Windows VM on your cluster network that can be accessed by RDP.

### On cluster node(s)
- Virtualization must be enabled
- qemu-kvm
- container support (apptainer or similar)
- node.js

## Quick Start Guide
It is highly recommended that you use the following steps to create a working 7lbd system. There are many pieces to this system, and it is best to work on it one layer at a time. It is recommended to start this project running each piece manually from a cluster node interactively before introducing the complexity of launching the processes in a Slurm job inside a network namespace.

### Get windows running
- [[Create a Windows VM|Create-a-Windows-Image]] with the minimum requirements
- Make a read-only copy of the Windows VM available to your cluster node(s) and make a [[qemu overlay file|qemu-overlay-file]]
- Get the read-only Windows VM running on your cluster node from a [[qemu-kvm command line|qemu‐kvm-command-line]].
- Connect to the Windows VM via RDP to verify RDP functionality.  Use Remmina or similar.
### Get guacamole working
- Download guacd docker container.  Convert as needed and get running on cluster node.
- [[Build the 7lbd Guacamole client and server:build-the-7lbd-guacamole-client-and-server]].
- Run insecure_test_server.sh on cluster node.  Test guacamole functionality by connecting directly to the insecure server started on the compute node.
- Test remote access by accessing insecure_test_server.js through the Open OnDemand reverse proxy.


