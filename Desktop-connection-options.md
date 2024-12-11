7lbd offers 3 ways to connect to a VM running in a network namespace
- VNC through noVNC
- Apache Guacamole
- Remmina (or equivalent) through a custom proxy server

## Apache Guacamole
The Apache Guacamole option allows users to connect to a Windows desktop from a web browser. This option is highly convenient and requires no additional software installation by the user.  This option requires building some code on the server side, and installing the Open OnDemand application, but does not involve any software installation or configuration for users. It requires no configuration changes to Open OnDemand and uses the standard reverse proxy already used by all other web-based applications like JupyterLab or VSCode.

## VNC through noVNC
The VNC option connects to the qemu-kvm console of the VM.  This is a great way for systems administrators to troubleshoot boot issues with a VM.  This option uses the same websockify and reverse proxy as other Open OnDemand applications such as MatLab.  This option also requires no configuration changes or modifications of Open OnDemand, just the installation of the 7lbd Open OnDemand app.

## (Yet to be named)
(Yet to be named) connects Remmina directly to the VM via RDP via a custom proxy.  This option requires installing a custom proxy server on the Open OnDemand servers.  This option does not alter any Open OnDemand code, but offers a new proxy option that sits outside of the Open OnDemand code offering new functionality.  This new proxy will not only allow RDP connections from Remmina, but can also be used with existing applications to tighten security significantly compared to the existing reverse proxy shipped with Open OnDemand.  See xxxx for more information about this proxy server.