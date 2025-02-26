The 7lbd_ood folder contains the Open OnDemand code that will need to go on your web server.  The code will need to be altered for your HPC center.

### submit.yml.erb
- We found that these jobs for light office work ran well with 8 cores and about 12G of RAM.  The VMs themselves were run with 8G of RAM and 5 cores.  The overhead there is for the guacd container, guacd connector and the Samba server.  In our experience, with less resources, login times are much longer and the GUI can be sluggish.
- iso-netns-listeners is a directive for the ISO NETNS Spank plugin to specify how many ports to listen on.  By default we specify 3; one for Guacamole, one for noVNC and one for the TLS Proxy.  Just because this port is opened by the ISO NETNS plugin does not mean that there is a connector daemon listening on that port.  The connectors are enabled and disabled in the before.sh script.

