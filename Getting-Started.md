It is highly recommended to use this guide to get 7lbd up and running. There are many pieces to this system, and it is best to work on it one layer at a time.  This guide provides instructions to build a quick, insecure, proof of concept implementation of 7lbd that will get a Windows VM running on a cluster node, and connect to it in a webpage through Apache Guacamole.  Security and additional functionality will be added throughout the process.

The following apply to this initial proof of concept build:
- There will be no network namespace
- The Windows VM will be on your local network
- The Windows VM will use whatever accounts and passwords created when building the VM
- The guacd container will also be accessible on your network
- Samba will not be available

## Prerequisites
These prerequisites are only for the "getting started" portion of the install which does not include integration with Slurm, Samba, Open OnDemand, the [[custom proxy| OOD Proxy]] or the security of a network namespace.  

### On cluster node(s)
- Virtualization must be enabled
- qemu-kvm
- container support (apptainer or similar)
- node.js

### On OnDemand server(s)
- Reverse proxy enabled to test connections to guacamole server running on cluster node

## Step 1:   Build a Windows VM and get it to run on a compute node
This is probably the most time consuming part of the install, getting a Windows VM built and running on a cluster node.
- [[Create a Windows VM|Create-a-Windows-VM-Image]] with all of the necessary components.  As explained in the [[instructions|Create-a-windows-VM-Image]], you most likely will not be able to create this VM on a cluster node.  It will need to be created elsewhere, and then copied to cluster storage.
- Make a working copy of the new Windows VM to play with on the cluster.  This copy is just in case something gets corrupted so you don't have to start over installing Windows again.  Make sure to shut down the VM gracefully if at all possible.  Killing the process of a read-write VM can cause the OS to have issues at next boot.
- In the 7lbd_getting_started directory of the downloaded code, edit the vm_test.sh script.  The purpose of this step is just to verify that your Windows VM will boot successfully on your cluster.  It may take some tweaking to get it to work.  Realize that the noVNC connection here is not encrypted.  This is a quick, temporary situation just to verify that the VM is booting.  There are two options here for connecting to the VNC console of the Windows VM, either using Open OnDemand's noVNC client, or vncviewer run on the cluster node.

Next, update the code in vm_test.sh with your relevant information:

To use noVNC, update the following with your Open OnDemand server to use the OOD reverse proxy to access your VNC console:
```
ONDEMAND_SERVER="https://ondemand.rc.byu.edu"
```
Update the following paths in vm_test.sh: 
- QEMU_EXEC: Path to the qemu-kvm binary
- OVMF_FIRMWARE: Path to the UEFI boot code
- DISK_IMAGE: Path to the qemu disk image to boot
- MACHINE_TYPE: Type of VM hardware.  Must be recent enough to support Windows 11.
```
# Set environment variables for VM paths and parameters
QEMU_EXEC="/usr/libexec/qemu-kvm"
OVMF_FIRMWARE="/usr/share/edk2/ovmf/OVMF_CODE.fd"
DISK_IMAGE="/home/ja56/win11/win11test_no_msoffice.qcow2"
MACHINE_TYPE="pc-q35-rhel9.4.0"
```
Once vm_test.sh has been updated with your information, run vm_test.sh.  If everything is working correctly, this script should:
- Run the Windows VM using qemu-kvm
- Start websockify and provide a URL to access the VNC console of the VM
If everything is running correctly, connect either through a web browswer via the OOD reverse proxy, or use vncviewer to 127.0.0.1:1.  The output of the vm_test.sh script will give the addresses to connect to for both methods.
- All we are looking for here is that you have graphical access to the VNC console of the VM you copied over.

## Step 2:  Add networking and RDP to the Windows VM

## Step 3:  Build and configure guacamole

- Download 7lbd
- On a node with Internet, compile, download, and build all of the code by running the build script in the 7lbd_apps folder:
```bash
build_7lbd_apps.sh.
```  
Internet is only required to download containers, NodeJS modules and other steps contained in the build_7lbd_apps.sh script.  Once this step is complete, you can run the remaining installation steps on any node.
- Update config.sh with relevant information.  There is help and context in the config.sh file.


## Step 3:  Test guacamole
- Run the guacd test program in the 7lbd_getting_started folder.  This command will run the VM, the RDP Connector for Guacamole, and guacd.  It has a reasonable amount of error checking to help diagnose problems.
```bash
guacd-test-suite.sh --start-all
```
- Test the Guacamole tool chain by copying the link from the output of the guacd-test-suite.sh into a browser:
```
URL for HTML5 Guacamole session: https://ondemand.example.edu/node/server1.example.edu/8080/?authtoken=YMgxouwxfsp001QEkY1PnyyNmYAOP3uO
```
## Debug issues (if necessary)
- Output from starting qemu-kvm should go to stdout where you invoked the guacd-test-suite.sh
- Output from the guacd container should also go to stdout
- Output from the RDP connector will go to a log file in the job tmp folder.  The location of the log will be output to the stdout terminal.

## Step 4:  Put the Guacamole client / server code and the VM in a shared location
In case not done previously, the next step is to copy or move the 7lbd files to a location that all users and nodes that need to run 7lbd can read them.  We are still not running slurm jobs yet, just making the "application" work for all users and all nodes.
- The 7lbd_apps folder contains the Guacamole connector, the guacd container and the Guacamole web client.  It is over 100 MB and should belong where all of your other apps are located.
- The read-only Windows VM image should also be placed in a network share somewhere that can be accessed by all nodes and users that will be running 7lbd jobs.  Make sure that the permissions to the VM file is set to read-only and production jobs point to a soft link of the VM file.  See the article on [[the qemu kvm overlay file|qemu-overlay-file]] for more information.
- Update your config.sh in the 7lbd_getting_started folder and re-run guacd-test-suite.sh as in step 3 above to make sure that everything still works with all of the new paths.
