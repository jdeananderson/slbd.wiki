# Installation Guide

[[Getting Started|Getting Started]]

7lbd has a large number of moving parts.  This installation guide will help break down the process.  
### Build a Windows VM
Instructions to [[build a Windows VM| Windows VM]] with all of the necessary drivers and OOD integration.  This most likely cannot be done on your cluster.
### Run a Windows VM on your cluster
- Customize a pre-made script to [[get a Windows VM to boot on your cluster|Boot Windows VM on cluster]].  This will not be in a Slurm job yet.
### Build and test Guacamole
- Use pre-made scripts to [[build the Guacamole client and server code | Build and test Guacamole]] and test for RDP connectivity to VM.  This will also not be in a Slurm job.
### [[Install ISO NETNS Spank Plugin| ISO NETNS Install]]
- Install, configure, and test the ISO NETNS plugin to create a network namespace for Slurm jobs.

### [[Install the 7lbd Open OnDemand application| 7lbd OOD Install]]

### [[Run test jobs|Run test jobs]]

[[Configure Samba on the VM|Configure Samba on the VM]]

