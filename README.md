# Ansible_Project
<img width="1096" height="571" alt="image" src="https://github.com/user-attachments/assets/2d6d8429-ad73-4c87-a654-67927aceda91" />
using main server we will control all the other servers
<img width="1120" height="586" alt="image" src="https://github.com/user-attachments/assets/5f81c09c-68c7-42fb-9979-61e95cfc2e2b" />
Provisioning means we can create the servers using this tool
This slide breaks down the five main reasons DevOps teams use **Configuration Management (CM)** tools (like Ansible, Chef, Puppet, or SaltStack) instead of SSHing into servers and configuring everything by hand:

* **Configuration Management (ongoing state):** Keeps settings, users, permissions, and config files (like Tomcat's `tomcat-users.xml` or `context.xml`) consistent across servers over time. It helps prevent **configuration drift**—where Server A works and Server B breaks simply because someone edited a file manually.
* **Provisioning:** Prepares fresh servers with the packages, runtimes, directories, and services they need—for example, installing Java, Maven, and Tomcat on a new EC2 instance with one automated script instead of repeating shell commands manually.
* **Application Deployment:** Rolls out new artifacts (such as `.war` files), updates application configs, and restarts services in a repeatable way, whether you are updating 1 server or 50.
* **Orchestration:** Coordinates multi-step tasks across multiple servers in a specific order—for example, draining traffic from a node at the load balancer, running a database migration, deploying the new app version, checking health, and putting the node back in service.
* **Uptime and Site Reliability:** Reduces manual mistakes (like config typos or missed restarts), speeds up rollbacks when a release fails, and lets you rebuild a crashed server into a known-good state quickly.



**How CM fits alongside tools you already use**

| Tool / Layer | Main Job | Example |
| --- | --- | --- |
| **IaC (Terraform, CloudFormation)** | Creates cloud infrastructure | Provisioning EC2 instances, VPCs, security groups |
| **CM (Ansible, Chef, Puppet)** | Configures what runs inside servers | Installing Tomcat, setting up users, keeping configs aligned |
| **CI/CD (Jenkins)** | Automates build and delivery pipelines | Pulling from GitHub, running Maven builds, triggering deploys |

A key concept interviewers typically connect to this slide is **idempotency**: running the same CM script or Ansible playbook multiple times leaves the server in the same desired state rather than duplicating config lines or breaking running services.

CM Tools
<img width="1147" height="640" alt="image" src="https://github.com/user-attachments/assets/7e686348-dd17-4bcd-bfe7-ba49812628dd" />

<img width="1132" height="622" alt="image" src="https://github.com/user-attachments/assets/d1014d8c-4927-43ec-97de-596f16f80b3d" />
<img width="1152" height="652" alt="image" src="https://github.com/user-attachments/assets/71ac3959-8f43-4280-adc5-5dae2a1ea389" />
<img width="1005" height="637" alt="image" src="https://github.com/user-attachments/assets/5c91cb76-7803-4c3b-9022-4ac2c722c5de" />
<img width="1111" height="606" alt="image" src="https://github.com/user-attachments/assets/a6f46e3e-8f13-4224-87b0-86591d633650" />
<img width="1132" height="607" alt="image" src="https://github.com/user-attachments/assets/fb0085a0-f31b-4a8e-87a8-9f590677eee1" />
<img width="1140" height="645" alt="image" src="https://github.com/user-attachments/assets/e12e4ef5-2034-4579-af68-ce9573fa519e" />
<img width="871" height="491" alt="image" src="https://github.com/user-attachments/assets/bd2b5b5e-f412-40eb-a20f-72aa889e7adb" />
<img width="837" height="595" alt="image" src="https://github.com/user-attachments/assets/4c295b74-e88e-48cb-a0e7-ef95f1c652d6" />

Steps to Install and configure Ansible
Pre-requisite - create an ec2 instance name it as Ansible-control-node
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/b8853323-3195-4298-a77a-dbf5e446e7a2" />
connect the instance > create hostname Ansible-control-node > sudo su - to switch to the user(hostname) we created
<img width="1915" height="1101" alt="image" src="https://github.com/user-attachments/assets/b85f9800-e9be-4995-96d3-df1627ee7455" />

1. Create an user called ansadmin
   useradd ansadmin
   <img width="577" height="67" alt="image" src="https://github.com/user-attachments/assets/cf6d64f9-cb54-46c5-a23d-5a1f61016fc4" />

2. Setup the passoword for ansadmin
   passwd ansadmin  --  enter passoword
   password is ansadmin123
   <img width="758" height="277" alt="image" src="https://github.com/user-attachments/assets/a020cd43-6fdd-4744-97a7-220cbb9550b8" />

4. Add ansadmin user to sudoers file
   visudo
   ansadmin  ALL=(ALL)       NOPASSWD: ALL
   
5. Enable passoword based authentication in sshd_config file
   vi /etc/ssh/sshd_config
   PasswordAuthentication yes
   
6. Reload sshd_config file
   service sshd reload
      
7. Change to ansadmin user
   su - ansadmin
   
8. Create ssh keys
   ssh-keygen
   
9. Install Ansible
   yum install ansible
   
   Default path is 
   cd /etc/ansible
   
10. Repeat step 1 to 6 in all the target nodes


10.Copy the public key to Target Nodes
   ssh-copy-id ansadmin@PrivateIP
   
10. Check if your ansible node is able to communicate with the target nodes
    ansible all -m ping





