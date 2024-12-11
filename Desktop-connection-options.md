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

## Selecting job connection options
Which connectors run in a job is chosen in the submit.yml.erb when an Open OnDemand job is submitted.

```bash
"--iso-netns-options"
    - "guacamole=1,vnc=0,xxxx=1"
```
Each connector is enabled or disabled for the job by selecting a 1 or 0 for that option in the submit.yml.erb.  These options can be set by systems administrators as shown here by changing the code, or can be set as form variables so they can be user select-able from the form.yml.  If a connection option is set to 1, that connector will be run as part of the job, a connector button will appear on the job card, and the job will wait for those services to start before OnDemand will consider the job to be "Running" instead of "Starting".