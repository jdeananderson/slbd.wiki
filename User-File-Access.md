Using 7lbd, users have access to all of their files inside of the Windows VM.  

7lbd launches smbd inside the network namespace as the user who ran the Open OnDemand job.  There are two key reasons why smbd is run inside a network namespace:

1)  It will not be possible to run smbd as a non-root user unless launched inside a network namespace.  

2)  The network shares for