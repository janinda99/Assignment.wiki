#Log Into the AWS Management Console using the URL https://console.aws.amazon.com/
Sign in with your AWS account credentials.

![image](https://github.com/janinda99/Assignment/assets/167833378/d4ca9e7d-e810-4430-b079-7ccfe11a2c77)

In the AWS Management Console, use the search bar to find “EC2” (Elastic Compute Cloud).
Click on “EC2” to open the EC2 Dashboard.

![image](https://github.com/janinda99/Assignment/assets/167833378/c9e6fdde-f917-4343-ac91-db0ca856b2d0)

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

![image](https://github.com/janinda99/Assignment/assets/167833378/f7487243-eb91-4a41-bda1-5b26a372cbf2)

Key Pair:
If you don’t have an existing key pair, create a new one.
Download the private key file (.pem) and keep it secure.

![image](https://github.com/janinda99/Assignment/assets/167833378/e57900a8-84b9-4e00-a2b5-36e2a6ac8c45)


Launch Instance:
Click “Launch Instances” to start the instance.
Your CentOS 8 EC2 instance will be provisioned.

![image](https://github.com/janinda99/Assignment/assets/167833378/5afa97f5-1cd8-4ef6-a55f-ebae74358a64)

SSH Login:
Open your terminal or command prompt.
Use the following command to log in via SSH (replace <your-instance-ip> with your actual instance’s public IP address):
ssh -i /path/to/your/key.pem ec2-user@<your-instance-ip>
If you’re using CentOS 8, the default user is usually ec2-user.
Serial Console:
In the AWS Management Console, navigate to your EC2 instance.
Click on the “Connect” button.
Choose “Session Manager” or “Serial Console” (if available).

![image](https://github.com/janinda99/Assignment/assets/167833378/72fb35ae-2d8a-4921-a81f-4e4cea7706b4)
