7lbd provides three methods to connect to a virtual machine (VM) running inside a network namespace on 7lbd. Each method offers different advantages in terms of user convenience, compatibility, and security. You can enable any combination of these methods when submitting a job through Open OnDemand.

## Why are connectors necessary?
One of the main security features of 7lbd is that all job processes are run in a network namespace with no external routes.  That means that all processes run in a 7lbd Open OnDemand job have a completely separate network stack set up by the ISO NETNS Spank plugin just for each job. These network stacks are 100% independent from each other with their own interfaces, routing tables,etc.  They don't share anything with the operating system's network stack running on the host.  At BYU on our 7lbd network namespaces, we do not set up ANY external routes for network traffic to get in our out of a job's network namespace.  This means there is absolutely NO way for ANY cluster or internet network traffic to talk to any of these job processes, and there is absolutely NO way for any job processes to reach out to any network or internet resource.  This means there is no email, no Internet, no DNS, no Active Directory.  Nothing.  The only possible network connectivity for 7lbd job processes is to contact other processes within the same job.  These job processes include our Windows VM, a guacd container, a samba server, and the specially designed connectors written and provided with 7lbd.  There are three provided connectors that specifically allow for remote desktop access to the Windows VM running in namespace.  These are a Guacamole Connector, a noVNC connector for admins, and a TLS proxy connector for direct RDP access.  


Before the network namespace is created for a job, the ISO NETNS Spank plugin opens 3 sockets and binds a port to each of these sockets.    Any time when Linux opens a file, a socket, a pipe, etc the process that calls the open command stores the open item in what is called a file descriptor table.  The operating system associates an integer with each of these open files, sockets, etc.  When a process forks, the file descriptor table is inherited by the new process.  In the case of our Slurm job, the ISO NETNS Spank plugin opens a socket on our public network interface and binds a port to it.  The plugin then finds the file descriptor number associated with that open port.  The network namespace is created, and the 3 listeners are launched.  That same file descriptor table is available to each of the 3 listeners whose network is inside the network namespace.  The listeners are each assigned a file descriptor to listen to inside the namespace.  Those file descriptors have access to the full outside network because they were set up outside the network namespace.  

These port numbers are passed to the Open OnDemand job through environment variables.

## Available Connection Methods
---
### 1. Guacamole-Based Web RDP (Browser-Based RDP)
**Description:**  
This solution provides a browser-based RDP (Remote Desktop Protocol) connection to Windows-based VMs. Users simply open their browser, click on the Open OnDemand job card, and view the Windows desktop—no additional software is required on their local machine. While it leverages Apache Guacamole’s underlying code, this is not a full Guacamole installation. Instead, a custom, streamlined server-side application is built and installed for this specific environment.

**Key Points:**  
- **User Setup:** No additional user-side software installation required.  
- **Server Setup:** Requires building some server-side code and installing the Open OnDemand 7lbd application.  
- **Integration:** Uses the standard Open OnDemand reverse proxy with no additional configuration changes, similar to other web-based Open OnDemand apps (e.g., JupyterLab, VSCode).  
- **Ideal Use Case:** General desktop access to Windows VMs with a zero-installation solution, without the overhead of a full Apache Guacamole deployment.
- **Performance and Features:** Performance is near the level of a dedicated RDP client.  Some features like audio may not be configured.

### 2. VNC Through noVNC (Web-Based Console Access)
**Description:**  
VNC through noVNC provides direct access to the VM’s console, just like sitting at the VM’s own monitor. This method is particularly useful for system administrators who need to troubleshoot boot issues or interact with the VM at a low level.

**Key Points:**
- **User Setup:** No additional user-side software; accessed through a web browser.
- **Server Setup:** Requires installing the 7lbd Open OnDemand app. No modifications to Open OnDemand configuration.
- **Integration:** Uses the existing websockify and reverse proxy infrastructure, similar to other noVNC-based Open OnDemand apps (e.g., MatLab).
- **Ideal Use Case:** Troubleshooting and low-level maintenance of VMs.
- **Performance:** Noticeable mouse lag.  Not recommended for general use.

### 3. BYU TLS Proxy (FreeRDP, Remmina, MSTSC)
**Description:**  
This method introduces a custom proxy server that allows Remmina, FreeRDP, or MSTSC to connect directly to the VM. It provides greater flexibility and enhanced security options beyond the standard Open OnDemand reverse proxy.

**Key Points:**
- **User Setup:** Requires an RDP client like FreeRDP, Remmina or MSTSC on Microsoft Windows.  Additionally requires the installation of stunnel and a browser tunnel to manage the connections.
- **Server Setup:** Install and configure a custom proxy server on the Open OnDemand servers (outside standard Open OnDemand code).
- **Integration:** Does not alter Open OnDemand code and can tighten security for both this new RDP connection and other applications.
- **Ideal Use Case:** Enhanced security and flexible RDP access.
- **Performance and Features:** Performance and features depend on the RDP client used to connect.
- **More Information:** See [xxxx] for details on the custom proxy server and client software.

## How do these connectors contact listeners in a network namespace that has no external routes?

