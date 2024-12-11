7lbd provides three methods to connect to a virtual machine (VM) running inside a network namespace. Each method offers different advantages in terms of user convenience, compatibility, and security. You can enable any combination of these methods when submitting a job through Open OnDemand.

## Available Connection Methods

Below is the updated Guacamole-based RDP section, incorporating the edits and clarifications:

---

### 1. Guacamole-Based Web RDP (Browser-Based RDP)
**Description:**  
This solution provides a browser-based RDP (Remote Desktop Protocol) connection to Windows-based VMs. Users simply open their browser, click on the Open OnDemand job card, and view the Windows desktop—no additional software is required on their local machine. While it leverages Apache Guacamole’s underlying code, this is not a full Guacamole installation. Instead, a custom, streamlined server-side application is built and installed for this specific environment.

**Key Points:**  
- **User Setup:** No additional user-side software installation required.  
- **Server Setup:** Requires building some server-side code and installing the Open OnDemand 7lbd application.  
- **Integration:** Uses the standard Open OnDemand reverse proxy with no additional configuration changes, similar to other web-based Open OnDemand apps (e.g., JupyterLab, VSCode).  
- **Ideal Use Case:** General desktop access to Windows VMs with a zero-installation solution, without the overhead of a full Apache Guacamole deployment.

### 2. VNC Through noVNC (Web-Based Console Access)
**Description:**  
VNC through noVNC provides direct access to the VM’s console, just like sitting at the VM’s own monitor. This method is particularly useful for system administrators who need to troubleshoot boot issues or interact with the VM at a low level.

**Key Points:**
- **User Setup:** No additional user-side software; accessed through a web browser.
- **Server Setup:** Requires installing the 7lbd Open OnDemand app. No modifications to Open OnDemand configuration.
- **Integration:** Uses the existing websockify and reverse proxy infrastructure, similar to other noVNC-based Open OnDemand apps (e.g., MatLab).
- **Ideal Use Case:** Troubleshooting and low-level maintenance of VMs.

### 3. (Yet to be Named) Custom RDP Proxy (Remmina or Equivalent)
**Description:**  
This method introduces a custom proxy server that allows Remmina (or similar RDP clients) to connect directly to the VM. It provides greater flexibility and enhanced security options beyond the standard Open OnDemand reverse proxy.

**Key Points:**
- **User Setup:** Requires an RDP client like Remmina.
- **Server Setup:** Install and configure a custom proxy server on the Open OnDemand servers (outside standard Open OnDemand code).
- **Integration:** Does not alter Open OnDemand code and can tighten security for both this new RDP connection and other applications.
- **Ideal Use Case:** Enhanced security and flexible RDP access.
- **More Information:** See [xxxx] for details on the custom proxy server.

## Selecting Job Connection Options

When submitting a job through Open OnDemand, you can enable or disable each connection method in the `submit.yml.erb` file.

**Example Configuration in `submit.yml.erb`:**
```bash
"--iso-netns-options"
    - "guacamole=1,vnc=0,xxxx=1"
```

**How it Works:**
- Each connector (guacamole, vnc, xxxx) is either enabled (1) or disabled (0).
- Enabled connectors appear as buttons on the job card and the job waits for these services to start before being considered "Running" instead of "Starting."

**Ways to Set These Options:**
- **Administrator-Defined:** Hardcode the options in `submit.yml.erb`.
- **User-Selectable:** Expose the options as form variables in `form.yml` so that users can choose their preferred connection method at job submission time.