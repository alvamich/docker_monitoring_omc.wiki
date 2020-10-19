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




