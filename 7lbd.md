
![out](https://github.com/user-attachments/assets/c80958e3-4266-4b68-b7e3-a0707fe18437)
7lbd ("Seven Layer Bean Dip") Architecture Documentation
Overview

7lbd allows users to launch and access a Microsoft Windows Desktop via Open OnDemand without requiring additional Windows infrastructure. It treats Microsoft Windows as "just another application," similar to JupyterLab, MATLAB, or VSCode, and provides users with access to their files in a secure and isolated environment.
Background

    Objective: Run Windows VMs on cluster nodes and make interactive sessions available through Open OnDemand.
    Challenge: Traditional methods like VNC provided poor performance for Windows desktops.
    Solution: Utilize Apache Guacamole to provide RDP access over the web, improving performance and maintaining security without client-side software.

System Architecture
High-Level Components

    User's Web Browser
        Accesses the Windows desktop via Open OnDemand's web interface.
        Communicates over HTTPS.

    Open OnDemand Server
        Authentication & Job Management
            Provides Two-Factor Authentication (2FA) for secure access.
            Allows users to submit jobs that launch necessary services.
        Reverse Proxy
            Facilitates secure communication between the user's browser and compute nodes.
            Handles HTTPS requests and forwards them to appropriate services.

    Compute Node
        Network Namespace (Isolation Layer)
            An isolated environment where the job processes run.
            Ensures processes cannot reach outside the namespace.
        Processes within the Namespace
            Windows VM (QEMU)
                Runs the Windows operating system instance.
                Uses an overlay file in /tmp for temporary changes.
            SMBD Server (Samba)
                Provides file access to the user's files.
                Shares mounted directories with the Windows VM.
            Apache Guacamole Components
                guacd (Apptainer Container)
                    Translates Guacamole protocol to RDP.
                    Connects to the Windows VM over RDP.
                7lbd_server.js (Node.js Server)
                    Handles WebSocket connections from the user's browser.
                    Communicates with guacd.
            Spank Plugin (Slurm)
                Runs certain job components with elevated privileges.
                Opens a random port for communication outside the namespace.