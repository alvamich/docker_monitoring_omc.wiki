* Configuration the GUI and VNC service for Oracle Linux 7  
Enter root user with  
`sudo bash`  

`yum group list`  
`yum group install "Server with GUI"`  
`yum install tigervnc-server -y`  
exit the root user, we are going to create the password for opc user in VNC.  

`cd`  
`vncpasswd`  

Enter your password  

`Password:`  
Would you like to enter a view-only password (y/n)? n  
`sudo bach`  

`cp /lib/systemd/system/vncserver@.service /etc/systemd/system/vncserver@\:1.service `  

`nano /etc/systemd/system/vncserver@\:1.service`  

Replace the token `<USER>` by opc.
```  
ExecStartPre=/bin/sh -c '/usr/bin/vncserver -kill %i > /dev/null 2>&1 || :'
ExecStart=/usr/bin/vncserver_wrapper <USER> %i
ExecStop=/bin/sh -c '/usr/bin/vncserver -kill %i > /dev/null 2>&1 || :'  
```
`systemctl daemon-reload`  

`systemctl enable vncserver@\:1.service`  

`systemctl start vncserver@\:1.service`  

Configuring firewall  
`firewall-cmd --list-all`  

`firewall-cmd --add-service=vnc-server`  

`firewall-cmd --add-service=vnc-server --permanent`  
`firewall-cmd --list-all `  
 
Now we can go to the client side and test our connection with a VNC viewer app.  
Write the ip address with the display identifier.  
`myipaddress:1`  

* Deploy a Web page from a Docker File  
  






