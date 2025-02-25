Using 7lbd, users have access to all of their network files from inside of the Windows VM.  

7lbd launches smbd inside the network namespace as the user who ran the Open OnDemand job.  There are two key reasons why smbd is run inside a network namespace:

1)  It will not be possible to run smbd as a non-root user unless launched inside a network namespace.  

2)  The smbd process running as the user inside the network namespace shares these samba shares with wide open permissions... to all VMs (and other processes) running inside the network namespace.  This means that the generic "user1" on the Windows VM with a randomly generated password for the job can access the user's files.

The smbd server running in the OOD job has no access to network resources outside the namespace, BUT it has access to all files on the host compute node that the job owner has access to.  The smbd process is very locked down as far as network communication, but it can access every file on that server that the job owner has access to.  This is a very similar paradigm to how file access through Globus works. 