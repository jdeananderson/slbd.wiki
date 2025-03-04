This line of code in the script.sh.erb is key to this next step:

```
-netdev user,id=net0,net=169.254.100.0/24,dhcpstart=169.254.100.15,host=169.254.100.2,hostfwd=tcp::3389-:3389 \
```
Among other things, this directive in the qemu setup states what IP address the host computer will use inside the network namespace.  In this case, the host IP address is set to 169.254.100.2.  That means our samba shares will be accessed at the address \\169.254.100.2\sharename.

This won't look exceptionally great to our users, so let's edit the c:\windows\system32\drivers\etc\hosts file as Administrator and create an entry for 169.254.100.2.  This is the same concept as editing the /etc/hosts file in Linux as root.  In our case we added the following line at the end of the hosts file:
```
169.254.100.2  orc
```

Now our shares are accessible at the path \\orc\sharename, which represents for us, the "Office of Research Computing".

Now as user1, in the File browser, right click on "This PC" and select "Map Network Drive"
![map_drive](https://github.com/user-attachments/assets/fd3bdc44-08d9-4c00-baf2-1116eaee7e65)
