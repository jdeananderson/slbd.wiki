Creating a Windows VM can be easier graphically through virt-manager.  Start virt-manager on any machine where it is installed.  This could be on a desktop, or other server.  It just needs to be somewhere where you have all the tools installed and can create a VM.

You will need:
Windows 11 ISO
A machine with virt-manager installed

Inside virt-manager, the following are adequate for a minimum install:
* Memory: 8192
* CPUs:  4
* Disk Image: 64G
* Virtual network 'default': NAT

Select languages, and install.

Select the version of Windows you want to run.
* You will need Professional if you want more than 64 cores.  
* N versions do not have some of the media players and other media-related software.
* Enterprise has options for active directory, and group policy.

Continue through the install process:
* Custom Install Windows only
* Select "allocated space" hard drive created earlier
* Install
* Select country or region
* Select keyboard layout
* Name your machine
* 

