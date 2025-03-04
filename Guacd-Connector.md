
## Overview
---
There are several ways to connect to a VM launched through Open Ondemand in 7lbd; guacd through a web browser, noVNC through a web browser, or with an RDP client through a [[custom proxy| OOD Proxy]].  This article explains the 7lbd guacd connector architecture.  Guacamole supports RDP, VNC and SSH, but 7lbd code has only been written to support RDP.

## System Architecture
<img align="right" src="https://github.com/user-attachments/assets/c80958e3-4266-4b68-b7e3-a0707fe18437" width="250">

### High-Level Components

1. **User's Web Browser**

   - Accesses the Windows desktop via Open OnDemand's web interface.
   - Communicates over HTTPS.

2. **Open OnDemand Server**

   - **Authentication & Job Management**
     - Provides Two-Factor Authentication (2FA) for secure access.
     - Allows users to submit jobs that launch necessary services.
   - **Reverse Proxy**
     - Facilitates secure communication between the user's browser and compute nodes.
     - Handles HTTPS requests and forwards them to appropriate services.

3. **Compute Node**

   - **Network Namespace (Isolation Layer)**
     - An isolated network environment where the job processes run.
     - Ensures processes cannot communicate outside the network namespace.
   - **Processes within the Namespace**
     - **Windows VM (QEMU)**
       - Runs the Windows operating system instance.
       - Uses an overlay file in `/tmp` for temporary changes.
     - **SMBD Server (Samba)**
       - Provides file access to the user's files.
       - Shares mounted directories with the Windows VM.
     - **Apache Guacamole Components**
         - **guacd_connector.js (Node.js Server)**
         - Handles WebSocket connections from the user's browser.
         - Communicates with `guacd (Apptainer Container)`.       
         - **guacd (Apptainer Container)**
         - Translates Guacamole protocol to RDP.
         - Connects to the Windows VM over RDP.
       
     - **ISO NETNS Spank Plugin for Slurm**
       - Temporarily runs certain administrative job components provided by systems administrators with elevated privileges.
       - Opens a random port for communication outside the namespace.

---

## Data Flow and Interactions

### 1. User Authentication and Job Submission

- The user logs into Open OnDemand with 2FA.
- Submits a job to launch a Windows VM session.

### 2. Job Initialization

- **Slurm** schedules the job on a compute node.
- The **Spank plugin** sets up the network namespace and necessary ports.
- `guacd_connector.js` starts listening for connections.
- The **Windows VM** is launched with an overlay file.
- **SMBD server** starts to provide access to user files.

### 3. Establishing the Connection

- The user clicks "Web" on the job card in Open OnDemand.
- The browser loads client-side Guacamole JavaScript files.
- A WebSocket connection is established through the reverse proxy to `guacd_connector.js`.

### 4. Remote Desktop Interaction

- `guacd_connector.js` communicates with `guacd`.
- `guacd` connects to the Windows VM over RDP.
- The user's browser displays the Windows desktop.
- User interactions are transmitted back and forth securely.

---

## Security Measures
See the [[security page|Security]] for a full discussion.


---

## External Systems and Integrations

- **No External Network Access**

  - Windows VMs cannot access the internet or networks outside the namespace.
  - Enhances security by containing potential threats.

- **Shared Storage**

  - VM images and web code are stored on a shared `/apps` directory.
  - Ensures consistency and ease of maintenance.

---

## Deployment Environment

- **Compute Nodes**

  - Hosts the Windows VM and associated services.
  - Utilizes Slurm for job scheduling and resource management.

- **Network Infrastructure**

  - Open OnDemand server connects to compute nodes via secure channels.
  - Reverse proxy handles all web traffic through HTTPS.

---

## Technologies and Frameworks Used

- **Open OnDemand**

  - Provides web-based access to HPC resources.
  - Manages authentication and job submissions.

- **Slurm with ISO NETNS Spank Plugin**

  - Schedules jobs and manages compute resources.
  - ISO NETNS Spank plugin sets up network namespace for the Windows VM, the guacd container, and smbd to communicated securely.  This is required for the users to access files using this model.

- **QEMU**

  - Emulates the Windows VM.

- **Apache Guacamole (Guacamole-lite)**

  - Facilitates RDP over HTTP(s) without client software.
  - Does not use a full Guacamole implementation, but instead uses a custom abbreviated version based on guacamole-lite.

- **Node.js**

  - Runs `guacd_connector.js` for WebSocket communications.

- **Samba (SMBD)**

  - Enables file sharing between the Windows VM and the user's files.

---

## Workflow Processes

### 1. Job Submission and Initialization

- User submits a job via Open OnDemand.
- The job initializes the network namespace and starts all services.

### 2. Session Management

- Users access the Windows desktop through their browser.
- Each user's changes are stored in an overlay file in `/tmp` and are temporary.

### 3. Job Termination

- When the job ends, all processes are terminated.
- Temporary data in overlay files is deleted.

### 4. Maintenance Mode

- Separate OnDemand application for VM maintenance.
- Allows read-write access to VM images for updates.

---

## Maintenance

- **VM Image Updates**

  - Use a "maintenance" OnDemand app to access VM images in read-write mode.

- **Code and Files Location**

  - **7lbd Open OnDemand application**
  - **7lbd guacd web code** (stored in `/apps`)
  - **VM images** (stored in `/apps`)

---

## Additional Resources

- **Open OnDemand Documentation**: [https://openondemand.org/](https://openondemand.org/)
- **Apache Guacamole**: [https://guacamole.apache.org/](https://guacamole.apache.org/)
- **QEMU Documentation**: [https://www.qemu.org/documentation/](https://www.qemu.org/documentation/)
- **Slurm with Spank Plugin**: [https://slurm.schedmd.com/spank.html](https://slurm.schedmd.com/spank.html)

---

## License and Contributions

- **License**: Specify the license under which 7lbd is released (e.g., MIT, GPL).
- **Contributions**: Outline how others can contribute to the project.

