This project presents a comprehensive monitoring solution designed to track and manage critical environment and host statistics in EC2 instances. The solution offers real-time monitoring, threshold alerts, data recording, weekly summaries, error logging, and configurability without code changes.

# Creating EC2 Instances

Log Into the AWS Management Console using the URL https://console.aws.amazon.com/
Sign in with your AWS account credentials.

![image](https://github.com/janinda99/Assignment/assets/167833378/b5dd4236-5c2d-440f-8c06-f73a382aac01)

In the AWS Management Console, use the search bar to find “EC2” (Elastic Compute Cloud).
Click on “EC2” to open the EC2 Dashboard.
![image](https://github.com/janinda99/Assignment/assets/167833378/98cedd85-43a8-4e11-847f-788220fa36f0)

On the EC2 Dashboard, click the “Launch Instance” button.
You’ll be guided through a series of steps to configure your instance. Here are the key details to fill in:
Choose an Amazon Machine Image (AMI):
Search for “CentOS 8” in the search bar.
Select the CentOS 8 AMI that best suits your requirements.

Choose an Instance Type:
Select an instance type based on your workload needs (e.g., t2.micro for testing).
Configure Instance Details:
Set the number of instances, network settings, and other details.
Add Storage:
Specify the storage volume size and type.
Add Tags (optional):
Add any relevant tags for better organization.
Configure Security Group:
Create or select a security group to control inbound and outbound traffic.
Review and Launch:
Review your settings and click “Launch” if everything looks correct.
![image](https://github.com/janinda99/Assignment/assets/167833378/83c25ca0-47e9-4d21-8e11-e490cc280427)

Key Pair:
If you don’t have an existing key pair, create a new one.
Download the private key file (.pem) and keep it secure.
![image](https://github.com/janinda99/Assignment/assets/167833378/aeb00833-8e2e-4581-89d4-474b36a57dff)

Launch Instance:
Click “Launch Instances” to start the instance.
Your CentOS 8 EC2 instance will be provisioned.
![image](https://github.com/janinda99/Assignment/assets/167833378/e314328d-de81-4725-a400-b8f6e1e8448e)

SSH Login:
Open your terminal or command prompt.
Use the following command to log in via SSH (replace <your-instance-ip> with your actual instance’s public IP address):
ssh -i /path/to/your/key.pem ec2-user@<your-instance-ip>
If you’re using CentOS 8, the default user is usually ec2-user.
Serial Console:
In the AWS Management Console, navigate to your EC2 instance.
Click on the “Connect” button.
Choose “Session Manager” or “Serial Console” (if available).
![image](https://github.com/janinda99/Assignment/assets/167833378/9eacc890-94c4-4082-8315-2574b1038261)

# Setting up the server
Log into the server and update the server by using the command yum update
![image](https://github.com/janinda99/Assignment/assets/167833378/71364a06-fe43-4079-9cdd-ab3f9f104e99)

Install the required packages 

* yum install vim
* yum install lrzsz
* yum install wget
* yum install stress
* yum install nano
* yum install netstat
* yum install net-tools
* yum install openssl-devel
* yum install bc
* yum install mailutils
* yum install sendmail
* yum install python3

# Installing Monitoring Agent (Nagios)

Install Nagios on the Main server
`yum-config-manager     --add-repo     https://download.docker.com/linux/centos/docker-ce.repo
yum install https://download.docker.com/linux/centos/7/x86_64/stable/Packages/containerd.io-1.2.6-3.3.el7.x86_64.rpm
yum install docker-ce docker-ce-cli
systemctl start docker
systemctl status docker
systemctl enables docker
systemctl enable docker
docker run -dit --restart always -p 8085:80 -v /opt/nagios/etc:/opt/nagios/etc -v /opt/nagios/libexec:/opt/Custom-Nagios-Plugins -v /etc/localtime:/etc/localtime:ro -v postfix-configurations:/etc/postfix --name nagios jasonrivers/nagios:4.4.6
docker ps
systemctl status firewalld
mkdir /opt/nagios
hostnamectl set-hostname main-server
reboot
`








