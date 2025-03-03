## Prerequisites to "Build and test a Windows VM"
These prerequisites are for the initial portion of the install to build and test a Windows VM.  This section which does not include integration with Slurm, Samba, Open OnDemand, the [[custom proxy| OOD Proxy]] or the security of a network namespace.  These prerequisites and sections are separate so systems administrators and managers can preview the remote access technology once it is up and running before going through the steps to integrate it with Open OnDemand, and make it secure.  

### On cluster node(s)
- Virtualization must be enabled
- qemu-kvm
- container support (apptainer or similar)
- node.js

### On OnDemand server(s)
- Reverse proxy enabled to test connections to guacamole server running on cluster node

## Prerequisistes for "Get Windows jobs running in Open OnDemand"


## Optional prerequisites