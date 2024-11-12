
![out](https://github.com/user-attachments/assets/c80958e3-4266-4b68-b7e3-a0707fe18437)
Apologies for the oversight earlier. Below is the documentation in **Markdown** format, suitable for your GitHub wiki. Since you already have the diagram in PNG format, I've included a placeholder for the image.

---

# 7lbd ("Seven Layer Bean Dip") Architecture Documentation

## Overview

**7lbd** allows users to launch and access a Microsoft Windows Desktop via Open OnDemand without requiring additional Windows infrastructure. It treats Microsoft Windows as "just another application," similar to JupyterLab, MATLAB, or VSCode, and provides users with access to their files in a secure and isolated environment.

---

## Background

- **Objective**: Run Windows VMs on cluster nodes and make interactive sessions available through Open OnDemand.
- **Challenge**: Traditional methods like VNC provided poor performance for Windows desktops.
- **Solution**: Utilize Apache Guacamole to provide RDP access over the web, improving performance and maintaining security without client-side software.

---

## System Architecture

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
     - An isolated environment where the job processes run.
     - Ensures processes cannot reach outside the namespace.
   - **Processes within the Namespace**
     - **Windows VM (QEMU)**
       - Runs the Windows operating system instance.
       - Uses an overlay file in `/tmp` for temporary changes.
     - **SMBD Server (Samba)**
       - Provides file access to the user's files.
       - Shares mounted directories with the Windows VM.
     - **Apache Guacamole Components**
       - **guacd (Apptainer Container)**
         - Translates Guacamole protocol to RDP.
         - Connects to the Windows VM over RDP.
       - **7lbd_server.js (Node.js Server)**
         - Handles WebSocket connections from the user's browser.
         - Communicates with `guacd`.
     - **Spank Plugin (Slurm)**
       - Runs certain job components with elevated privileges.
       - Opens a random port for communication outside the namespace.

---

### Architecture Diagram

![7lbd System Architecture](path/to/7lbd_architecture.png)

*Replace `path/to/7lbd_architecture.png` with the actual path to your image in the repository.*

---

## Data Flow and Interactions

### 1. User Authentication and Job Submission

- The user logs into Open OnDemand with 2FA.
- Submits a job to launch a Windows VM session.

### 2. Job Initialization

- **Slurm** schedules the job on a compute node.
- The **Spank plugin** sets up the network namespace and necessary ports.
- `7lbd_server.js` starts listening for connections.
- The **Windows VM** is launched with an overlay file.
- **SMBD server** starts to provide access to user files.

### 3. Establishing the Connection

- The user clicks "Connect to Windows" in Open OnDemand.
- The browser loads client-side Guacamole JavaScript files.
- A WebSocket connection is established through the reverse proxy to `7lbd_server.js`.

### 4. Remote Desktop Interaction

- `7lbd_server.js` communicates with `guacd`.
- `guacd` connects to the Windows VM over RDP.
- The user's browser displays the Windows desktop.
- User interactions are transmitted back and forth securely.

---

## Security Measures

- **Network Isolation**

  - The network namespace prevents processes from reaching outside networks.
  - Only `7lbd_server.js` listens on an external port, secured via the Spank plugin.

- **Authentication**

  - Open OnDemand's 2FA ensures only authorized access.
  - Each session uses a randomly generated password.

- **File Access Control**

  - SMBD server shares are accessible only within the namespace.
  - Windows VM accesses files as the user's identity.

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

- **Slurm with Spank Plugin**

  - Schedules jobs and manages compute resources.
  - Spank plugin allows for elevated privileges when necessary.

- **QEMU**

  - Emulates the Windows VM.

- **Apache Guacamole (Guacamole-lite)**

  - Facilitates RDP over HTTP(s) without client software.

- **Node.js**

  - Runs `7lbd_server.js` for WebSocket communications.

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
  - **7lbd web code** (stored in `/apps`)
  - **VM images** (stored in `/apps`)

---

## How to Build the Server and Client Web Code

### 1. Gather Required Files

- `7lbd_server.js`
- `7lbd_client.js`
- `index.html`
- JavaScript files from the Guacamole client project.

### 2. Project Setup

```bash
mkdir -p public/js/guacamole
```

- Place `index.html` in the `public` directory.
- Place `7lbd_server.js` in the root of your project.
- Place `7lbd_client.js` in `public/js/`.

### 3. Download Guacamole Client JS Files

- Download from [Apache Guacamole Website](https://guacamole.apache.org/).
- Copy the required JS files into `public/js/guacamole`.

### 4. Install Node Modules

- Initialize the project:

  ```bash
  npm init -y
  ```

- Install required packages:

  ```bash
  npm install express http crypto guacamole-lite
  ```

### 5. Test the Code

- Ensure all modules are installed.
- Run `7lbd_server.js` and verify functionality.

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

---

*Note: Adjust any paths, URLs, or references to match your specific project structure and repository.*

---

Feel free to copy this Markdown-formatted documentation into your GitHub wiki. If you have any questions or need further assistance, please let me know!