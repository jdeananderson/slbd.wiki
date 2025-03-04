The VNC Console Connector provides direct access to the qemu console.  This is very useful to diagnose boot issues.  Unfortunately, accessing Microsoft Windows through the qemu console has significant lag and poor overall performance

## Configuration

Enable/disable VNC access in `before.sh.erb`:
```bash
export ws_console_enabled=1
```

Setting `ws_console_enabled=1` enables VNC access, while `vnc=0`:
- Disables websockify service from running as part of the Open OnDemand job
- Removes VNC button from job card interface

## Additional considerations
Automatic logins through VNC were not included in the code.  You will need to use a password to login.