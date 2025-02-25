7lbd provides three methods to connect to a virtual machine (VM) running inside a network namespace. Each method offers different advantages in terms of user convenience, compatibility, and security. You can enable any combination of these methods when submitting a job through Open OnDemand.

## Available Connection Methods
---
There are over a dozen possible connection methods, but only 3 have been implemented for use at BYU.  Others have been tested to work, but have not been refined or tested extensively.  The following 3 connectors are used in production.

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

### 3. BYU OOD Proxy (FreeRDP, Remmina, MSTSC)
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

The main security feature of 7lbd is that all job processes run in a network namespace with no external routes.  That means that all processes run by the OOD job have their own network stack set up by the ISO NETNS Spank plugin.  At BYU we do not set up any external routes or any way for network traffic to get into our out of the network namespace, except for a file descriptor for each of the 3 custom connectors; Guacamole, noVNC and direct RDP via the TLS proxy.  Before the network namespace is created, the Spank plugin opens 3 sockets and binds a port to each of these sockets.  These port numbers are known to the Open OnDemand job.  Any time when Linux opens a file, a socket, a pipe, etc the process that calls the open command stores the open item in what is called a file descriptor table.  The operating system associates an integer with each of these open files, sockets, etc.  When a process forks, the file descriptor table is inherited by the new process.  In the case of our Slurm job, the ISO NETNS Spank plugin opens a socket on our public network interface and binds a port to it.  The plugin then finds the file descriptor number associated with that open port.  The network namespace is created, and the 3 listeners are launched.  That same file descriptor table is available to each of the 3 listeners whose network is inside the network namespace.  The listeners are each assigned a file descriptor to listen to inside the namespace.  Those file descriptors have access to the full outside network because they were set up outside the network namespace.  