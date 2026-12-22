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

<img width="1033" height="578" alt="image" src="https://github.com/user-attachments/assets/48bf558a-dd75-4b9f-a6b9-33cd44e2e138" />
Inventory file or Host File - contains the ip address of all the managed nodes
The default directory of ansible is /etc/ansible/
cd into the /etc/ansible/
we need to create the Host file in this path or directory only , ansible playbook also need to create in this directory only
<img width="801" height="201" alt="image" src="https://github.com/user-attachments/assets/270075c2-aac6-4098-a413-8be85f8d6f2b" />
Create a Host file in this directory using the below command sudo vi hostfile
<img width="816" height="236" alt="image" src="https://github.com/user-attachments/assets/6a7c3d3a-a848-4f42-833f-560935304627" />
copy and paste the private ip address of all the webservers or nodes and save the file
<img width="1930" height="1087" alt="image" src="https://github.com/user-attachments/assets/800a4ce7-2998-4ba5-b05c-b6874bab9581" />
Now configuration is completed.
Re-name the hostfile to hosts using the command sudo mv hostfile hosts
<img width="870" height="242" alt="image" src="https://github.com/user-attachments/assets/46395f02-dfbf-442a-bb08-e8e420ecb11f" />
check if your ansible node is able to communicate with the target nodes using the below command
ansible all -m ping
<img width="1921" height="1091" alt="image" src="https://github.com/user-attachments/assets/152cea5e-c777-48fb-861c-78216ea4f4e9" />
failed to ping to the two hosts
Run the below three commands
Replace the public IPs with private IPs in the inventory file
sudo sed -i 's/13\.127\.176\.118/172.31.2.200/; s/16\.4\.38\.239/172.31.4.25/' /etc/ansible/hosts
Trust the two private IPs' SSH host keys
ssh-keyscan -t ed25519 172.31.2.200 172.31.4.25 >> ~/.ssh/known_hosts
Test Ansible connectivity across all managed nodes
ansible all -m ping
<img width="1930" height="1102" alt="image" src="https://github.com/user-attachments/assets/d275d0e6-f911-4d00-9de7-de5b04395cfb" />
we can see that the control node can able to communicate to the all the other nodes sucessfully.
<img width="935" height="532" alt="image" src="https://github.com/user-attachments/assets/15809502-a676-4725-b35b-1421c27f3ef5" />
<img width="1087" height="472" alt="image" src="https://github.com/user-attachments/assets/68c28276-4131-4fdc-ae77-fc325b1d5532" />
<img width="1058" height="567" alt="image" src="https://github.com/user-attachments/assets/822cfe8f-8ff5-4fa8-a7b4-dc4bfbf7f8b8" />
<img width="736" height="305" alt="image" src="https://github.com/user-attachments/assets/0c1555dc-df06-457b-800c-84dc47bd356e" />
if we execute ansible prod -m ping = it will execute in the prod environment
if we execute ansible test -m ping = it will execute in the test environment
ping is the module
-a and -m are the attributes
<img width="990" height="370" alt="image" src="https://github.com/user-attachments/assets/306d4a84-22b2-431b-9e99-e0d725c775b6" />
Run the command ansible all -a "uname -a"   = it will give the properties of the hosts
<img width="1933" height="1097" alt="image" src="https://github.com/user-attachments/assets/1714ace1-be24-45d3-bf37-7a7ebfb6ff82" />
Run the below command to view the Disk space of all the servers or hosts running
ansible all -a "df -h"
<img width="1934" height="1102" alt="image" src="https://github.com/user-attachments/assets/4701880b-28e4-4d54-8a4c-571081d98aa3" />
so using this ansible control node we can install or uninstall or create a file or delete a file anything on all the nodes at a time.
<img width="653" height="236" alt="image" src="https://github.com/user-attachments/assets/f8c550a8-14b0-4b5d-b417-997afee07ce1" />
<img width="1040" height="235" alt="image" src="https://github.com/user-attachments/assets/95a5e716-bcfe-424f-a36d-8a77494fb55c" />
now run the command systemctl status httpd in all the nodes = it will show message as service not found
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/dbef8557-ac66-4329-a868-5da3eb5a3dfd" />
Now we use the ansible control node to install the httpd service in all the nodes using the below command
ansible all -m yum -a "name=httpd state=present" -b
all = all nodes
-m = module
yum = module name
-a = attribute
name = service name
state = present means installing the software absent means uninstalling the software
-b = means become a root user
<img width="1917" height="1087" alt="image" src="https://github.com/user-attachments/assets/8d53db0e-4fea-413a-bee4-6831306d4880" />
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/d9cb5da3-3949-42fe-8d25-4939a280555f" />
we see that the ansible installed the httpd service in all the nodes
Now go back to the nodes and check the status of httpd service
<img width="1910" height="1140" alt="image" src="https://github.com/user-attachments/assets/3fa3a767-1e30-487c-b708-818f6b4c4a6c" />
httpd service is installed in all the nodes.
Go to the link to koow about the ansible commands
<img width="1917" height="882" alt="image" src="https://github.com/user-attachments/assets/2774b530-00aa-49e0-ace8-177cf76d3892" />
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/service_module.html
Let us start the httpd service installed in all the nodes using ansible control node.
ansible all -m service -a "name=httpd state=started" -b
<img width="1917" height="1085" alt="image" src="https://github.com/user-attachments/assets/478b05a4-f5e0-44ad-98a0-41fc79f650fd" />
httpd service is started in all the nodes
Now go to the nodes and verify the httpd service status
<img width="1896" height="1147" alt="image" src="https://github.com/user-attachments/assets/d2cfe6f7-5668-447b-a43f-8d5e50633972" />
Let us try to deploy a simple file in all the nodes
Go to the root directory in all the nodes using command 
cd /var/www/html
run the ls command
<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/4ba3916f-46c8-4b00-bc44-c1fb3d869167" />
we dont have any  files here
now in security group of the webserver1 > open the port http in security group
<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/5ccff25f-799a-4dd2-aa2e-fe80f3a46213" />
open the ip address of the webserver 1 in any browser and check it is working with http or not
<img width="911" height="256" alt="image" src="https://github.com/user-attachments/assets/e9f23f88-8d75-4808-82e1-a90fada9e7c2" />
it is working fine
now let us deploy a web application into all the nodes using ansible control node
sudo vi index.html
<img width="1917" height="1091" alt="image" src="https://github.com/user-attachments/assets/55b87ac7-f55a-4475-9c78-66497249e4ed" />
<img width="1934" height="1082" alt="image" src="https://github.com/user-attachments/assets/526421c2-4891-47e5-b251-499aa333ccbe" />
ansible all -m copy -a "src=/etc/ansible/index.html dest=/var/www/html/index.html mode=0644" -b
<img width="1917" height="1096" alt="image" src="https://github.com/user-attachments/assets/84f2f38b-41dc-49d4-b80f-3f8a06e3e15b" />
<img width="797" height="182" alt="image" src="https://github.com/user-attachments/assets/9b4d1e22-b039-486d-9b31-c2dac69512da" />

Date - 16/12/2026
Start the httpd service in all the nodes.
<img width="1917" height="1090" alt="image" src="https://github.com/user-attachments/assets/27b6bfe5-3600-4d40-a1ca-9ba832c53179" />
httpd service started in all the nodes
verify the httpd service started or not in all the nodes.
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/72a5bd8f-fff8-46b9-b8e9-e54f531c9cba" />
httpd service is started in all the nodes.

Ansible Playbook
<img width="1483" height="775" alt="image" src="https://github.com/user-attachments/assets/1400de98-8fbc-44b8-ab24-6a7d12e09879" />
<img width="1153" height="612" alt="image" src="https://github.com/user-attachments/assets/736a2050-8f59-4b1e-816b-5b19358e665a" />
<img width="1072" height="540" alt="image" src="https://github.com/user-attachments/assets/03f3333f-021a-4e53-b800-91308dba8154" />
<img width="1462" height="786" alt="image" src="https://github.com/user-attachments/assets/b0b91b0c-05b6-4f98-be41-a392bfc25854" />
<img width="1425" height="800" alt="image" src="https://github.com/user-attachments/assets/b90dff32-3136-46ef-94a6-2dfb8eb26451" />
Let us create the user using the playbook
run the command sudo vi creating_user.yml
<img width="761" height="202" alt="image" src="https://github.com/user-attachments/assets/84a9918f-aede-45ca-96eb-300d90bf6c0d" />
link for the ansible modules
https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/user_module.html
<img width="1917" height="1105" alt="image" src="https://github.com/user-attachments/assets/f6f0d0b5-ed83-49be-ac6a-0bf1acd43665" />
<img width="1932" height="1082" alt="image" src="https://github.com/user-attachments/assets/5d403f59-7b50-4ff5-85ed-bc1b454477ce" />
we create the playbook to create the user
now run the playbook using the command ansible-playbook creating_user.yml
<img width="1920" height="1095" alt="image" src="https://github.com/user-attachments/assets/62944f7b-3dbd-4ebd-a39c-87731326b5c3" />
created the user sucessfully in all the nodes using playbook yaml file in the control-node.
now verify the user is created in all the nodes by running the command 
cat /etc/passwd
<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/dcfadc27-9029-4cef-84ad-760f043645d7" />
now cd into the cd /var/www/html than run the ls command  and remove the index.html file using the command sudo rm index.html
<img width="1917" height="1126" alt="image" src="https://github.com/user-attachments/assets/bcc51a37-ee63-461e-88a8-3b52078ea85f" />

Remove the httpd service from all the nodes - using the ansible control node
ansible all -m yum -a "name=httpd state=absent" -b
<img width="1917" height="1082" alt="image" src="https://github.com/user-attachments/assets/16936675-3daa-44f5-8faa-a70d8e83b82c" />
verify the httpd service is removed in all the nodes.
<img width="1917" height="1146" alt="image" src="https://github.com/user-attachments/assets/69e423c2-50c6-4c3c-a584-ad49d82a6f9e" />
httpd service is removed from all the nodes.

Let us Install the JAVA in all the nodes using the playbook in control node
Let us create the file name install_java.yml using below command
sudo vi install_java.yml
<img width="1923" height="1082" alt="image" src="https://github.com/user-attachments/assets/85f0285b-2fde-4cdb-8a41-d12a50fd169a" />
<img width="1935" height="1077" alt="image" src="https://github.com/user-attachments/assets/0482a73d-8e28-4b50-88d4-d1b0ab0299a2" />
we created the playbook to install the java on all the nodes and saved it but we did not executed the playbook
check the java --version in all the nodes
it will show command not found as output.
<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/952bd3f7-897a-4f87-9435-e71eead68568" />
view the yml file created using below command
cat install_java.yml
<img width="1936" height="1077" alt="image" src="https://github.com/user-attachments/assets/2716e44e-8ab2-43fc-ab40-4b5100afc4f5" />
Now run the playbook usinhg the below command
ansible-playbook install_java.yml
<img width="1928" height="1102" alt="image" src="https://github.com/user-attachments/assets/0580b7ff-41fd-4d7b-95cd-eb9bbfaefc77" />
installed the java on all the nodes
verify the java installation in all the nodes
<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/319f6cd7-7b70-4bde-9d00-5c9f9a25badb" />
Java is installed in all the nodes sucessfully

Let us create another yaml file and place the source code inside it.
Generate the html source code using the chatgpt
<img width="1917" height="1100" alt="image" src="https://github.com/user-attachments/assets/85f0b302-43bf-401f-90db-adf2fdf9b546" />
before creating the new index.html file remove the old index.html file first
sudo rm index.html
<img width="772" height="256" alt="image" src="https://github.com/user-attachments/assets/ea374aa3-bc3c-48ed-afba-70b642d6e0a0" />
we removed the index.html file sucessfully.
Let us create the new index.html file and deploy the code into the file.
run the command sudo vi index.html
<img width="697" height="166" alt="image" src="https://github.com/user-attachments/assets/56a2623f-9604-4f3c-8d92-7aaa49606c2e" />
<img width="1937" height="1086" alt="image" src="https://github.com/user-attachments/assets/9bef2716-07d0-4fe0-adcd-f3bcb64bf11d" />
Now we will write the playbook to copy this source code from the ansible control node and deploy it into all the nodes.
first copy the below playbook script
<img width="577" height="592" alt="image" src="https://github.com/user-attachments/assets/48b20758-e833-43aa-a165-2e62562b80ea" />
run the below command to create the yml file in the control node > paste the above yml script inside it and save the file.
sudo vi app_deploy.yml
<img width="745" height="312" alt="image" src="https://github.com/user-attachments/assets/6cf1a488-7e5c-4a31-9c8c-52eb13a803e5" />
<img width="1936" height="1091" alt="image" src="https://github.com/user-attachments/assets/fbc1c559-4533-47c4-8296-975dbd2ee1c2" />
<img width="715" height="130" alt="image" src="https://github.com/user-attachments/assets/549b6c1e-c94a-4478-a193-483284205990" />
we sucessfully created the file and put the playbook script inside the yml file.
Now run the ansible playbook using the below command
ansible-playbook app-deploy.yml --check
--check is used to check the playbook script is written correctly or not.
if we remove the check than the playbook will directly execute.
<img width="971" height="332" alt="image" src="https://github.com/user-attachments/assets/791751c8-be3a-4944-8b43-dc4b953f953e" />
<img width="982" height="95" alt="image" src="https://github.com/user-attachments/assets/3cb0e2d8-b205-4b88-b98a-11533ed745b6" />
showing some error
ansible-playbook app_deploy.yml --check
<img width="1941" height="1072" alt="image" src="https://github.com/user-attachments/assets/be58d248-1f69-491f-97e3-faebe120fff0" />
done the checks and executed the dry run of the code.
it is failed because the httpd service is not found in the server.
<img width="1911" height="1197" alt="image" src="https://github.com/user-attachments/assets/8a2bb611-8538-4f99-bac7-80401abbb377" />
currently httpd service is not found in all the nodes
<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/1214c98b-734b-464e-b69c-9cf1299bcfc1" />
currently no application is deployed in any of the nodes
Run the command without --check
ansible-playbook app_deploy.yml
<img width="1937" height="1092" alt="image" src="https://github.com/user-attachments/assets/b17df066-0969-4543-b21e-0adc20e5eaa9" />
now we deploy the code in all the nodes sucessfully using the playbook.
Now verify the httpd service is running or not in all the nodes using the command systemctl status httpd
<img width="1917" height="1150" alt="image" src="https://github.com/user-attachments/assets/67c29577-dc84-4a53-b2dc-4fcb1cff5bde" />
httpd service is up and running in all the nodes.
run the ls command and check the index.html is deployed or not
<img width="1917" height="1155" alt="image" src="https://github.com/user-attachments/assets/ea8ba62e-0f93-4d6a-aa69-f303bc65b6d4" />
all the nodes showing the index.html
Now copy the ip address of any of the node and verify the code is deployed or not
<img width="1917" height="876" alt="image" src="https://github.com/user-attachments/assets/d5376dcf-e368-4977-8830-f7b2f24bf897" />
<img width="1917" height="855" alt="image" src="https://github.com/user-attachments/assets/239eef3a-4a46-44a3-8ee7-93bbbef8d3c2" />
<img width="1917" height="875" alt="image" src="https://github.com/user-attachments/assets/fcf8aa06-2909-4b82-9a30-2545ec5fc40c" />
We saw that the code is deployed sucessfully in all the nodes.
we can  integrate the jenkins with ansible to deploy the code automatically in all the nodes.
