For some reason the performance of Windows through VNC is very poor.  There is significant mouse lag.  That is why Guacamole is the preferred browser connection method.  We have included a VNC console over websockify for convenience in troubleshooting issues with booting Windows images on cluster nodes.  

To turn VNC access on and off, use the following code in submit.yml.erb

    - "--iso-netns-options"
    - "guacamole=1,vnc=1"

Set vnc to 1 to enable vnc, and set it to 0 to disable VNC.  If disabled, it will disable websockify from running, and remove the button from the job card as well.