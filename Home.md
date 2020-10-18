# Welcome to the docker monitoring with oracle managment cloud wiki!
by Marcos Alvarado  

Octubre 2020
### Cloud Specialist Security and Manageability

Oracle managment cloud, it is addressing the need to troubleshoot an incident in rapid time in an IT infrastructure, being able to monitor your performance from different perspectives, if you are a developer, a sys admin or maybe focus on IT governance, OMC could be just what you are looking for to address some specific need in your use case in complex heterogenous, hibrid enviroments.
So lets start from scratch, with Docker on OL7, yes, will we work with Oracle on Oracle on Oracle!

### Setting up Oracle Linux 7 and Docker Engine
1. Checking OS version
> After creation of compute instance, this is what i got:  

> `cat /etc/oracle-release`     
> _Oracle Linux Server release 7.8_ 

2. Update Oracle Linux

> `sudo yum update`

3. Enable your repo. (docker-engine is the package we want to install as some other versions conflict with this one)  

> `sudo yum-config-manager --enable ol7_addons`

4. Install your docker container  
> `sudo yum install docker-engine docker-cli`

5.  Start your docker and enable it to start at boot. All in one command  

 > `sudo systemctl enable --now docker`  
6.  Let´s make sure everything is running ...
> `sudo systemctl status docker `  
 
> `sudo docker info`

### Deployment of cloud agent 
1. Make sure of the prerequisites to install the linux cloud agent 
   [Prerequisites Installing Agents](https://docs.oracle.com/en/cloud/paas/management-cloud/emaig/generic-prerequisites-deploying-oracle-management-cloud-agents.html)

2. Download Agent
   From OMC > Administration > Agent > Download Agents > Linux Cloud Agent  
   copy the agent to your linux VM

3.  Installing the agent
 
 




