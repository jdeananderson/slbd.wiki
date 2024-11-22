Creating a Windows VM can be easier graphically through virt-manager.  Start virt-manager on any machine where it is installed.  This could be on a desktop, or other server.  It just needs to be somewhere where you have all the tools installed and can create a VM.

You will need:
Windows 11 ISO
A machine with virt-manager installed

Inside virt-manager, the following are adequate for a minimum install:
* Memory: 8192
* CPUs:  4
* Disk Image: 64G
* Virtual network 'default': NAT
Boot the VM from the installation disk
* Select languages, and install.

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
If your VM does not have internet access, it will now go to a screen that will finally say that it couldn't find internet access.  Retry?
* Do NOT press retry.  There is no network.
* Press Shift+F10.  This will bring up a command prompt.
* In the command prompt type oobe\bypassnro.  This will send you back to selecting your country of region.  Go through those prompts again, except this time it will not require Internet.
* Who is going to use this device?  This is the username that every user will be sharing.  Choose something appropriate.  Don't complicate the usernames with characters or punctuation that migh2 confuse scripts.
*Enter a password.  This password will be the password for your image when not changed by Open OnDemand jobs.  You can change it later from inside the OS if needed.
* Choose privacy settings
* Updates will be applied.  This may take a long time.
* Machine will reboot and will finally come up with a login prompt.
* Log in using username and password set earlier.


