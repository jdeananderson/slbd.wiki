The VNC Console Connector provides alternate remote desktop access to Windows instances through 7lbd but has notable performance limitations:
- Significant mouse lag and poor overall performance 
- Guacamole is the recommended browser connection method
- VNC console (via websockify) is provided only for administrators to troubleshoot VM boot issues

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