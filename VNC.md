# VNC Access

VNC provides alternate remote desktop access to Windows instances through 7lbd but has notable performance limitations:

- Significant mouse lag and poor overall performance
- Guacamole is the recommended browser connection method
- VNC console (via websockify) is provided only for troubleshooting VM boot issues

## Configuration

Enable/disable VNC access in `submit.yml.erb`:

```yaml
- "--iso-netns-options"
- "guacamole=1,vnc=1"
```

Setting `vnc=1` enables VNC access, while `vnc=0`:
- Disables websockify service
- Removes VNC button from job card interface

Setting the --iso-netns-options flag in Slurm causes the Spank plugin to set the xxx environment variable in the Open OnDemand job that is used to decide if guacamole or vnc should be run.