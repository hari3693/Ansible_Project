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
   Now let us try to login by using Mobaxterm - using public ip , username = ansadmin and password = ansadmin using ssh session in mobaxterm
   <img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/50782f00-4b48-4914-8d29-196dd67d92ca" />
   it is not asking the password to login.
   it is showing the error - we need to enable the ssh based authentication(password based authentication) in the server.
   Note - if you login as root user than you can able to switch to other user using su command
   su ansadmin
   <img width="1923" height="1077" alt="image" src="https://github.com/user-attachments/assets/9505f2f7-5b83-450a-ad18-89ecedd6d821" />
   If you try to insfall any software now with other user - it will shaw error
   <img width="1929" height="1101" alt="image" src="https://github.com/user-attachments/assets/82303cc4-4295-4706-bf40-42a722b864f5" />
   So we need to add this ansadmin user to the sudoers file to allow this user access as a admin user.
   run the command to exit from the ansadmin user to root user
   Now run the visudo command to add the ansadmin user to sudo file as shown below.
   <img width="432" height="96" alt="image" src="https://github.com/user-attachments/assets/12643e72-0bce-45e3-b85f-3cb7cbf094b0" />
   <img width="1928" height="1086" alt="image" src="https://github.com/user-attachments/assets/100cf223-ddac-4f59-a735-b23288b31805" />
   now run the ctrl + x than y than press enter button to save and exit.
   <img width="432" height="96" alt="image" src="https://github.com/user-attachments/assets/23f24539-cf21-4ca2-b4bf-dfb32595556f" />
   now we added the user to sudo file and given the admin permissions to the user
   Now try to install any software like git - it will not show any error and it will not ask for any password
   <img width="1929" height="579" alt="image" src="https://github.com/user-attachments/assets/37d522a7-cb4b-44ae-a77f-ebfea8a66fd6" />

   <img width="1883" height="307" alt="image" src="https://github.com/user-attachments/assets/17df45f6-01e6-4ff7-b5df-cd4c2da7eb48" />
   Note - we have seen earlier that the system is not allowing the user(ansadmin) to login in mobaxterm - so we need to enable the passwordauthentication to yes   so every user can able to login with their own  password without any errors as before.
   first run exit command to exit from the normal user(ansadmin)
   <img width="597" height="99" alt="image" src="https://github.com/user-attachments/assets/d9154689-e11e-4a25-ba60-bbc6ee452e4c" />
   <img width="1926" height="1090" alt="image" src="https://github.com/user-attachments/assets/88fc91a7-c02b-43b9-8426-3f5529bd48a6" />
   Note - We can login into the server using the connect button in the server browser or via key pair(public and private key) that we create while launching the server. As we cant share this key pair with anyone so we create the user ansadmin and added him to visudo file and now enabling the PasswordAuthentication yes and save
   <img width="1942" height="1081" alt="image" src="https://github.com/user-attachments/assets/f15f3c7e-2c70-4349-be81-097c9d3ad333" />
   <img width="645" height="72" alt="image" src="https://github.com/user-attachments/assets/9437d490-4c2c-4c13-bc0a-793b64c46907" />
   now Reload sshd_config file
   service sshd reload
   <img width="579" height="115" alt="image" src="https://github.com/user-attachments/assets/08221c23-6198-4a7b-b9b7-effc5298ecb2" />
   now login into the server using mobaxterm
   <img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/1a6555b7-fce6-43a0-9d6b-c2eab544e87f" />
   it will ask the password > give password > click no 
   <img width="1912" height="1125" alt="image" src="https://github.com/user-attachments/assets/fe2d3a14-470a-4c27-90a6-f76fcb4403cf" />
   login sucess
   <img width="1521" height="871" alt="image" src="https://github.com/user-attachments/assets/822b61fa-0afb-42b0-aafd-f7e941533738" />
   <img width="1032" height="616" alt="image" src="https://github.com/user-attachments/assets/4ef62c1d-d4e9-4527-9495-dfd6cbf77eaa" />
   we need to create the key pair to this ansadmin user so that it can able to communicate with other servers.
   run the below command to create the keypair
   ssh-keygen
   <img width="1917" height="1132" alt="image" src="https://github.com/user-attachments/assets/5e05f1e3-2067-4893-892c-0cda460da75c" />
   now run the ls -la command - we see that the key pair is created inside the .ssh file
   <img width="690" height="225" alt="image" src="https://github.com/user-attachments/assets/9e957f41-276b-4899-ba92-54943437f005" />
   now cd into the .ssh and run the ls command > we see the key pair that is private and public key pairs
   <img width="460" height="110" alt="image" src="https://github.com/user-attachments/assets/f992a0d8-5c70-4ee1-881f-5aeac3806a1f" />
   we need to give the private key to all the servers to communicate with them.
   now run the cd command
   than install the ansible
   <img width="1917" height="1125" alt="image" src="https://github.com/user-attachments/assets/d64ab3ff-1b7d-444d-b153-51d1b9530206" />
   now we need to create the multiple servers and create the same user in all the servers for easy communication.
   we need to repeat the steps upto 6 step in all the serverrs.

   
   give me AWS ec2 user data for the following 1. Create an user called ansadmin
   useradd ansadmin
   
2. Setup the passoword for ansadmin
   passwd ansadmin  --  ansadmin123
   
3. Add ansadmin user to sudoers file
   visudo
   ansadmin  ALL=(ALL)       NOPASSWD: ALL
   
4. Enable passoword based authentication in sshd_config file
   vi /etc/ssh/sshd_config
   PasswordAuthentication yes
   
5. Reload sshd_config file
   service sshd reload
      
6. Change to ansadmin user
   su - ansadmin
   <img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/7c1eb17f-e54a-41c2-ad3a-66808da0e16b" />
   now hit enter on chatgpt.
   <img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/8e4555fb-551a-42a2-b38e-6abb97d5c674" />
   now copy the script given by the chatgpt
   now click on launch instance in the ec2 service and give the script given by the chatgpt in the userdata field and select the number of instances as 3
   <img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/119e3445-31c6-4fba-b59d-8666430cb5a7" />
   <img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/2fed44cf-d940-4238-bfc0-5e5b0688eed2" />
   the 3 instances are launched.
   connect the instance webserver3 > sudo -i > cat /etc/passwd
   check the user is created or not
   <img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/9dde7ebc-5967-4375-8bc4-89c7b683e112" />
   we see that the user is not created.

 We will login into each instance Webserver 1,2,3 with public ip and private key pair and connect all these instances and run the 6 steps to create the user in all three servers
 Webserver1
 <img width="1915" height="1117" alt="image" src="https://github.com/user-attachments/assets/e1760603-b8fc-4f38-b8fe-21b9bb8bf224" />

Webserver2
<img width="1917" height="1117" alt="image" src="https://github.com/user-attachments/assets/9f696a28-bf5b-4768-bc08-2da52e97fa35" />

Webserver3
<img width="1915" height="1135" alt="image" src="https://github.com/user-attachments/assets/10b3e913-8e56-4b3d-8b78-b77ad6782f8d" />

Now click on the button Multi-Execute in the Mobaxterm app > It will run the commands in all the servers Webserver 1,2,3
<img width="1917" height="1125" alt="image" src="https://github.com/user-attachments/assets/901f344d-df98-4081-b7c3-3555e401f6ad" />
switch to root user 
<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/f840318e-70f7-45fd-a676-f24012d4f022" />
create user and set password in all the webservers 
<img width="1917" height="1150" alt="image" src="https://github.com/user-attachments/assets/e98827f4-502f-4991-93e5-ed92fdd50c37" />
we created the user - ansadmin and set the password as ansadmin123 sucessfully in all the servers.

now add the user to sudo file - execute visudo command
<img width="1917" height="1125" alt="image" src="https://github.com/user-attachments/assets/af35dbeb-844d-4042-924c-9de2ba2a3ae7" />
<img width="1912" height="1135" alt="image" src="https://github.com/user-attachments/assets/39441207-6347-40f2-8b62-12177f589322" />
press ctrl + x and ctrl + y to save the file and exit.
<img width="1917" height="1125" alt="image" src="https://github.com/user-attachments/assets/a07bb9c6-4bc5-4042-9480-3458f61bc618" />
now execute the command vi /etc/ssh/sshd_config
<img width="1916" height="1145" alt="image" src="https://github.com/user-attachments/assets/c4040061-7e29-494e-a98a-4f4c7883b2a8" />
now set the passwordauthentication yes > save the file and exit
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/e1412b08-3f55-4ad7-af51-32755b995109" />
now reload the config file using the command service sshd reload
<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/e336b9eb-b15a-40f9-bc4b-25e381b38f43" />
now switch to ansadmin user using command su ansadmin
<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/bc086715-beea-43aa-b3c4-44a45a6748aa" />

Now we need to give the keypair of ansible control node using ip address to all the servers - it is a one time configuration
<img width="1916" height="1112" alt="image" src="https://github.com/user-attachments/assets/87e8e7e2-13e2-4d12-a1d1-bef4a92b2139" />
connect to your ansible control node > switch to ansible user using command su ansible 
<img width="1921" height="1085" alt="image" src="https://github.com/user-attachments/assets/9f9debf0-82e5-4735-aaf7-5bdc4cffa242" />
check the ansible version using command ansible --version
<img width="1930" height="1080" alt="image" src="https://github.com/user-attachments/assets/bd705aca-5560-4811-b33b-b897ca703e7e" />
this is the ansible control node main server
<img width="1912" height="1141" alt="image" src="https://github.com/user-attachments/assets/211c2d78-6f08-4a00-9a68-c4df68d49e57" />
All these three are the webservers.
We are managing all these web servers using the ansible control node.
Run ls -la command in ansible control node to see the keygen pair generated in .ssh file
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/c0223b79-8ec2-48ec-bcbf-2ba76b8e04fa" />
cd into the .ssh directory and run the ls command > we see the public key and private key inside the .ssh directory.
<img width="1923" height="1090" alt="image" src="https://github.com/user-attachments/assets/5be2068f-9e86-45b3-aace-62284fab62db" />
Run the below command to copy the public key to the target nodes. We need to give the public key in .ssh directory to all the webservers
ssh-copy-id ansadmin@13.232.93.7  this is the public ip address of webserver 1 
so we are giving the public key present in .ssh directory of the ansible control node to all the webservers - present giving to webserver1
<img width="1936" height="1082" alt="image" src="https://github.com/user-attachments/assets/def93c42-5181-4261-a363-7a8485f62202" />
<img width="1917" height="1152" alt="image" src="https://github.com/user-attachments/assets/33eb3b15-fd6f-497b-b34c-46ae0718a000" />
we see the .ssh directory present only in webserver 1 because we shared the public key present in .ssh directory of ansible control node to only webserver 1
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/14586cff-3a2f-441c-9a61-5b7476b1a5a9" />
now let us give the public key to webserver 2
<img width="1939" height="1086" alt="image" src="https://github.com/user-attachments/assets/748dbdb6-0ff9-4f7c-9981-3dc281e81325" />
now let us give the public key to webserver 3
<img width="1933" height="1087" alt="image" src="https://github.com/user-attachments/assets/673bbc58-9ea7-4260-a2ba-fb98d4a2016f" />
now we configured our ansible control with all the webservers so now this control node can communicate with all the webservers.




