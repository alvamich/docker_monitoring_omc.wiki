# Monitor Docker with Oracle Management Cloud 

Published: Marcos Alvarado  
Cloud Specialist Security and Manageability    
October 2020

Oracle management cloud, it is addressing the need to troubleshoot an incident in rapid
time in an IT infrastructure, being able to monitor your performance from different
perspectives, if you are a developer, a sys admin or maybe focus on IT governance,
OMC could be just what you are looking for to address some specific needs in your use
case dealing with complex heterogeneous and hybrid environments. So let's start from
scratch, with Docker on OL7, yes, the hands on will be Oracle on Oracle on Oracle!


### Setting up Oracle Linux 7 and Docker Engine
 1.  Checking OS version    
    
     ``cat /etc/oracle-release``    
   _Oracle Linux Server release 7.8_ 
   

2. Update Oracle Linux

   `sudo yum update`

3. Enable your repo. (docker-engine is the package we want to install as some other versions conflict with this one)  

   `sudo yum-config-manager --enable ol7_addons`

4. Install your docker container  
   `sudo yum install docker-engine docker-cli`

5.  Start your docker and enable it to start at boot. All in one command  

    `sudo systemctl enable --now docker`  
6. Let´s make sure everything is running ...  

   `sudo systemctl status docker `  
 
   `sudo docker info`

### Deployment of cloud agent 
1. Make sure of the prerequisites to install the linux cloud agent 
   [Prerequisites Installing Agents](https://docs.oracle.com/en/cloud/paas/management-cloud/emaig/generic-prerequisites-deploying-oracle-management-cloud-agents.html)

2. Download Agent  
   From OMC > Administration > Agent > Download Agents > Linux Cloud Agent  
   copy the agent to your linux VM

3.  Unzip downloaded agent  
    unzip  
    `unzip cloudagent_linux.x64_1.51.0.zip -d /home/opc/cloud_agent`
 
4.  Editing the response file (agent.rsp) located in the unzip folder.
    Edit the response file with the information to connect with OMC - Information needed are Registration Key - Tenant_Name - OMC URL. Get the 
    connection details from the download agent page and in the registration key area.  
    
   ``` Registration Parameters 

   TENANT_NAME=XXXXXXX

   AGENT_REGISTRATION_KEY=XXXXXXXXXXX

   AGENT_BASE_DIRECTORY=

   Communication Parameters 

   OMC_URL=  https://omc-XXXXXXXXX.api.omc.ocp.oraclecloud.com/

   GATEWAY_HOST=
   ```  
5. Installing Cloud Agent  

   `./AgentInstall.sh`

6. Checking Agent Status
   In the install folder _/home/opc/cloud_agent/omcagent/agent_inst/bin_
   Execute the command  

    `./omcli status agent`  

   
```   Oracle Management Cloud Agent
Copyright (c) 1996, 2020 Oracle Corporation.  All rights reserved.
---------------------------------------------------------------
Version                : 1.51.0
State Home             : /home/opc/cloud_agent/omcagent/agent_inst
Log Directory          : /home/opc/cloud_agent/omcagent/agent_inst/sysman/log
Binaries Location      : /home/opc/cloud_agent/omcagent/core/1.51.0
Process ID             : 22004
Parent Process ID      : 21945
URL                    : https://XXXXX.subnet.vcn.oraclevcn.com:4459/emd/main/
Started at             : 2020-10-18 16:49:01
Started by user        : opc
Operating System       : Linux version 4.14.35-2025.401.4.el7uek.x86_64 (amd64)
Data Collector enabled : false
Sender Status              : FUNCTIONAL
Gateway Upload Status      : FUNCTIONAL
Last successful upload     : 2020-10-18 16:55:18
Last attempted upload      : 2020-10-18 16:55:17
Pending Files (MB)         : 0.01
Pending Files              : 9
Backoff Expiration         : (none)
Dispatched Work Encryption : ENABLED

---------------------------------------------------------------
Agent is Running and Ready
```  

7.  Creating a script so that the agent automatically starts at startup. (This is for systemd OS, as for init Linux systems you can find script example in oracle documentation [init startup script](https://docs.oracle.com/en/cloud/paas/management-cloud/emaig/configure-automatic-restart-cloud-agent.html).

    create a omc service file in the path _/etc/systemd/system/_ with the following text. (adjust to your own agent install path)
```
    [Unit]
Description=OMC_agent_service
After=syslog.target network.target

[Service]
Type=forking
ExecStart=/home/opc/cloud_agent/omcagent/agent_inst/bin/omcli start agent
ExecStop=/home/opc/cloud_agent/omcagent/agent_inst/bin/omcli stop agent
User=opc
KillMode=control-group
Environment=SYSTEMD_KILLMODE_WARNING=true
SuccessExitStatus=143
LimitNOFILE=5000
Restart=always
RestartPreventExitStatus=1

[Install]
WantedBy=multi-user.target
```  
   Copy the above text with your own properties and path in the _omc_agent.service_  
   `sudo nano omc_agent.service`  

   Test your service and enable it.  
   `sudo systemctl start omc_agent.service`  
   `sudo systemctl status omc_agent.service`  
   `sudo systemctl enable omc_agent.service`  

   Reboot the system and check that your agent is back and running, also you can check in _OMC > Administrator > Agent_, if the cloud agent is      running.

### Administration task: Monitor the linux host  
1. To start monitoring we need to enable the licence
   In _OMC > Administration > Entity Configuration > Licensing_
   check that the linux host and the agent are license to standard.
   Now you should be able to see in _OMC > Monitoring_ the two new entities, linux host and cloud agent.  

2. Enable log collection for linux host from selected sources.
   In _OMC > Administration > Log Admin > Entities > New Association > Linux Host >_ select the logs you want to collect for OMC. 
   After the process there is a warning message indicating _"file not found"_ meaning the _"opc"_ user is not able to read the log path.  
   It need recursive access to _/var/log_ , you can grant permision to the _agent user_ in my case _opc_ to read the _/var/log_ . If it comply with your security policy, this can be a workarroud solution.  
   `sudo setfacl -R -m u:opc:rX log` -R(recursive) -m(grant access) r(read) X(listing)  
     `sudo getfacl /var/log`

### Administration task: Adding Container Entity for Infrastructure Monitoring  
1. Setting up Docker Container for monitor  
   Create a connection to unix socket by creating a file in /etc/systemd/system/docker.service.d with the content below. In my case I needed to create the directory docker.service.d after system. and then created a file docker.conf in the directory docker.service.d.  
After creating this file, I created another in /etc/docker called daemon.json
There is conflicts if you want to apply this startup script in the daemon.json, the explanation can be found [Troubleshoot the daemon](https://docs.docker.com/config/daemon/#troubleshoot-conflicts-between-the-daemonjson-and-startup-scripts)  

   daemon.json  in /etc/docker
```
{
        "hosts": ["fd://", "tcp://0.0.0.0:2375"]
}
```
   docker.conf in /etc/systemd/system/docker.service.d
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd
```  

   check that there is a new listening port 2375 - make sure you do not use a port that is being used.

 
reload and restart docker service  

``sudo systemctl daemon-reload``  

``sudo systemctl restart docker``  


``docker ps``   


```
sudo netstat -ltup
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 localhost:39143         0.0.0.0:*               LISTEN      1584/containerd
tcp6       0      0 [::]:2375               [::]:*                  LISTEN      27190/dockerd
```  

2.  Add Entity a Docker Engine entity in Oracle Managment Cloud  
Use the UI but we can use a JSON file to add the docker engine also.  
In OMC > Administration > Discovery > Add Entity

![](https://user-images.githubusercontent.com/4790863/96448094-2e930e00-1213-11eb-8a4d-9da90dfc2539.png)  

To start monitoring a new entity, you will need to assign the license. OMC > Adminitration > Entity configuration > Licensing

![](https://user-images.githubusercontent.com/4790863/97289900-1e4ce580-1848-11eb-8d1b-8f1d0a23a56e.jpg)
 
![](https://user-images.githubusercontent.com/4790863/97289948-2dcc2e80-1848-11eb-8024-384351798332.jpg)  

## Conclusions  


Remember to review the prerequisites, evaluate the type of Oracle Management agent that you need, download the agent, customize the response file, and define entities for monitoring analysis, and license your entities. Hope this blog helps you to speed up your deployment, as well as OMC helps you to eliminate multiple information silos in the infrastructure data and resolve issues faster. All these things are an issue as the time of developers and IT personnel in general is one of the most valuable assets in an enterprise.
The blog is opinion-based and does not reflect ideas, or points of view of any organization where I am potentially affiliated with. The information may be prone to errors and there could be absence of some key information, it is for informative purposes, not to be perceived as professional advice.



