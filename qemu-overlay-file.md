# Windows Image Management with 7lbd

## Overview

7lbd simplifies Windows management by utilizing a single base image with temporary, user-specific overlays. This approach ensures that all production Windows VMs start from an identical state, while individual user changes throughout a job are stored in separate overlay file within the `/tmp` directory.  

## Creating Overlay Files

When executed through Open OnDemand, the following command runs within each Slurm job immediately before VM startup:

```bash
qemu-img create -f qcow2 -b /apps/directory/containing/symlink_to_windows_image.qcow2 -F qcow2 /temp/location/for/overlay_image.qcow2
```
This overlay file starts out very small, and will grow in size as a user makes changes to the VM or copies files to the local hard drive of the VM.
## Base Image Management

The Windows image referenced in the `qemu-img` command above should be implemented as a symbolic link. This implementation enables base image updates without disrupting active VM sessions. QEMU only reads the base image file descriptor when `qemu-kvm` initializes, meaning:

- Existing sessions continue unaffected when the base image is updated
- New sessions automatically use the latest image version
- Previous versions of the base image must be retained until all VMs using them have terminated

## Important Considerations

While users could technically create persistent overlay files across multiple jobs, this practice is not recommended. When the base image is updated, any existing overlay files will become corrupted if used with the new base image. The symbolic link implementation cannot prevent this issue, as each new job automatically references the latest base image version.  

Also note that the use of a temporary overlay file means there are no repercussions to terminating a job running a VM as long as all work has been saved to a network drive.  There will be no corruption of the OS image when skipping a graceful shutdown and simply killing the qemu-kvm process.  

---
*Last updated: [current_date]*