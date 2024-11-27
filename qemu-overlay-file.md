Part of keeping Windows management easy with 7lbd is only maintaining one base image, and having all of the users have their own, temporary copy of their changes to that image.  That is what the overlay file is. All of the Windows machines will all be identical when they boot, and any changes made to each machine will be saved in the user's overlay file in /tmp.  

This is the command used to create an overlay file.  When run through Open OnDemand, this is run in each Slurm job right before the VM is started.

qemu-img create -f qcow2 -b /apps/directory/containing/symlink_to_windows_image.qcow2 -F qcow2 /temp/location/for/overlay_image.qcow2


The windows image specified in the qemu-img command should be a symlink.  This allows the base image to be updated without disturbing running VMs.  Qemu only checks the file descriptor of the base image when qemu-kvm is loaded, so if the base image is updated, existing sessions are not disturbed and new sessions get the latest image.  This means you need to leave old versions of the base image around for as long as there are VMs running that were started with that base image.

Although it would be theoretically possible for a user to create an overlay file that could last over multiple jobs, realize that once you update your base image, that user's overlay files will get corrupt once they are booted with a new base image.  The symlinks mentioned above will not help because each new job will look for the latest base image.  