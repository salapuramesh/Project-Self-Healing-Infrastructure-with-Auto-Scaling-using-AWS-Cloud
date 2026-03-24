Project: Self-Healing Infrastructure with Auto Scaling using AWS Cloud

1. AWS Account Setup
A. Create an account on AWS Console.
B. Login to the AWS Management Console.
C. Select the appropriate region (example: ap-south-1 – Mumbai).
1. Create an AWS Account  
1.	Go to the official website: https://aws.amazon.com/ 
2.	Click on “Create an AWS Account” 
 
3.	Enter: 
o	Email address 
o	Password 
o	AWS account name 
4.	Choose Account Type: 
o	Personal (recommended for students) 
o	Business 
5.	Add your details: 
o	Full name 
o	Phone number 
o	Address 
6.	Enter payment details (card required, but free tier available) 
7.	Verify your identity: 
o	Enter OTP sent to your phone 
8.	Choose a Support Plan: 
o	Select Basic (Free) 


 

 B.Login to AWS Management Console
1.	Go to: https://aws.amazon.com/console/ 
2.	Click “Sign In” 
3.	Choose: 
o	Root user (email) 
4.	Enter: 
o	Email 
o	Password 

 C. Select Region (Important Step)
After login:
1.	Look at the top-right corner of the console 
2.	Click the region dropdown 
3.	Select: 
o	Asia Pacific (Mumbai) 
o	This corresponds to: ap-south-1


Network Configuration (VPC Setup)
________________________________________
🟢 Step 1: Create VPC
1.	Go to AWS Console → VPC Dashboard 
2.	Click Create VPC 
3.	Select VPC only 
4.	Enter details: 
o	Name: SelfHealing-VPC 
o	CIDR Block: 10.0.0.0/16 
5.	Click Create VPC 
🟡 Step 2: Create Subnets
🔹 Public Subnet
•	Go to Subnets → Create subnet 
•	Select your VPC: SelfHealing-VPC 
•	Enter: 
o	Name: Public-Subnet 
o	CIDR: 10.0.1.0/24 
👉 Used for: Load Balancer / Internet-facing resources
🔹 Private Subnet
•	Create another subnet: 
o	Name: Private-Subnet 
o	CIDR: 10.0.2.0/24 
👉 Used for: EC2 instances (secure backend)
📷 Reference


 Step 3: Internet Gateway (IGW)
 Create & Attach
1.	Go to Internet Gateways 
2.	Click Create Internet Gateway 
3.	Name it: SelfHealing-IGW 
4.	Click Attach to VPC 
5.	Select SelfHealing-VPC 


Update Route Table
1.	Go to Route Tables 
2.	Select your VPC route table 
3.	Edit routes: 
o	Add route: 
	Destination: 0.0.0.0/0 
	Target: Internet Gateway 
 This allows internet access

 Final Architecture (Simple View)
VPC (10.0.0.0/16)
│
├── Public Subnet (10.0.1.0/24) → Load Balancer → Internet Gateway
│
└── Private Subnet (10.0.2.0/24) → EC2 Instances (No direct internet)






EC2 Instance Configuration (Step-by-Step)
------------------------------------------------------------------
🔹 Step 1: Launch EC2 Instance
1.	Go to AWS Console → EC2 → Launch Instance 
2.	Configure: 
o	Name: Web-Server-1 
o	AMI: Amazon Linux 2 
o	Instance Type: t2.micro (Free Tier) 
o	Key Pair: Create or select (for SSH login) 
o	Network: 
	VPC: Your custom VPC 
	Subnet: Private Subnet 
o	Security Group: 
	Allow: 
	SSH (port 22) 
	HTTP (port 80) 
 Click Launch Instance
________________________________________
🔹 Step 2: Connect to EC2 (SSH)
From your terminal:
ssh -i your-key.pem ec2-user@<private-ip>
Note:
•	If it’s in a private subnet, you cannot connect directly 
•	You need: 
o	Bastion Host (Public EC2) OR 
o	VPN / NAT setup 
________________________________________
🔹 Step 3: Update System
sudo yum update -y
✔ Updates all packages to latest versions
________________________________________
🔹 Step 4: Install Apache Web Server
sudo yum install httpd -y
✔ Installs Apache (httpd)
________________________________________
🔹 Step 5: Start and Enable Server
sudo systemctl start httpd
sudo systemctl enable httpd 
✔ Start → runs server now
✔ Enable → runs automatically after reboot
________________________________________
🔹 Step 6: Create Test Web Page
echo "Self Healing Cloud Infrastructure" | sudo tee /var/www/html/index.html
✔ Creates a simple webpage
________________________________________
🔹 Step 7: Test Website
Open browser:
http://<instance-private-ip>
 If using Load Balancer:
http://<load-balancer-dns>




Security Group Configuration (AWS EC2)
Step 1: Go to Security Groups
1.	Open AWS Console 
2.	Navigate to EC2 Dashboard 
3.	Click Security Groups (left sidebar) 
________________________________________
 Step 2: Create or Edit Security Group
•	Click Create Security Group
OR 
•	Select an existing security group → Click Edit inbound rules 
Step 3: Add Inbound Rules
Add the following rules:
Port	Protocol	Purpose	Source
22	TCP	SSH Access	My IP (Recommended)
80	TCP	HTTP Web Traffic	Anywhere (0.0.0.0/0)
443	TCP	HTTPS Traffic	Anywhere (0.0.0.0/0)
________________________________________
🔹 Rule Explanation
•	Port 22 (SSH) 
o	Used to connect to your EC2 instance 
o	Keep it secure → use My IP instead of Anywhere 
•	Port 80 (HTTP) 
o	Allows normal website traffic (http://) 
•	Port 443 (HTTPS) 
o	Allows secure website traffic (https://) 
o	 Step 4: Save Rules
•	Click Save Rules
Load Balancer Configuration (Application Load Balancer)
Step 1: Create Load Balancer
1.	Go to EC2 Dashboard → Load Balancers 
2.	Click Create Load Balancer 
3.	Choose Application Load Balancer (ALB) 
________________________________________
Step 2: Basic Configuration
•	Name: SelfHealing-ALB 
•	Scheme: Internet-facing 
•	IP Type: IPv4 
•	Listeners: 
o	HTTP → Port 80 
________________________________________
Step 3: Network Mapping
•	Select your VPC 
•	Choose Public Subnets (at least 2 for high availability) 
________________________________________
Step 4: Security Group
Allow:
•	Port 80 (HTTP) 
•	Port 443 (HTTPS) (optional but recommended) 
________________________________________
Step 5: Create Target Group
1.	Click Create Target Group 
2.	Choose: 
o	Target Type: Instances 
o	Protocol: HTTP 
o	Port: 80 
3.	Give a name like: Web-TG 
________________________________________
Step 6: Register Targets
•	Select your EC2 instances 
•	Click Add to registered 
•	Ensure instances are in running state 
________________________________________
Step 7: Configure Health Checks
Use this configuration:
•	Protocol: HTTP 
•	Path: /index.html 
•	Port: Traffic port 
Advanced settings (recommended):
•	Healthy threshold: 2 
•	Unhealthy threshold: 3 
•	Timeout: 5 seconds 
•	Interval: 30 seconds 
________________________________________
Step 8: Create Load Balancer
•	Review all settings 
•	Click Create Load Balancer 
________________________________________
 After Setup
•	Copy the DNS name of the Load Balancer 
•	Paste it in your browser 
•	You should see your webpage
Launch Template Configuration (Auto Scaling Setup)
Step 1: Create Launch Template
1.	Go to EC2 Dashboard → Launch Templates 
2.	Click Create Launch Template 
________________________________________
Step 2: Configure Template Details
Fill in the following:
•	Template Name: AutoScaling-Template 
•	AMI (Amazon Machine Image): Amazon Linux 2 
•	Instance Type: t2.micro (Free tier eligible) 
•	Key Pair: Select your existing key pair 
•	Network Settings: 
o	Choose your Security Group 
o	Allow ports: 
	22 → SSH 
	80 → HTTP 
	443 → HTTPS 
________________________________________
Step 3: Add User Data Script
This script automatically installs and starts a web server when instances launch.
#!/bin/bash
yum update -y
yum install httpd -y
systemctl start httpd
systemctl enable httpd
echo "Auto Scaling Instance Running" > /var/www/html/index.html
________________________________________
Step 4: Review & Create
•	Click Create Launch Template 
________________________________________ What This Does
•	Automatically installs Apache Web Server 
•	Starts the service on boot 
•	Displays a simple webpage:
👉 "Auto Scaling Instance Running" 
You can customize the page with:
echo "<h1>Welcome to Auto Scaling</h1>" > /var/www/html/index.html
•	For better monitoring, combine this with: 
o	Auto Scaling Group 
o	Application Load Balancer 
o	CloudWatch
Auto Scaling Group Setup (AWS)
Step 1: Navigate
•	Go to EC2 Dashboard 
•	Click on Auto Scaling Groups 
•	Click Create Auto Scaling Group 
________________________________________
Step 2: Basic Configuration
•	Name: (e.g., Web-ASG) 
•	Launch Template: Select the template you created earlier 
________________________________________
Step 3: Network Settings
•	Choose your VPC 
•	Select Private Subnets (recommended for security) 
________________________________________
Step 4: Attach Load Balancer
•	Choose Attach to an existing load balancer 
•	Select your Application Load Balancer 
•	Select the Target Group you created 
________________________________________
Step 5: Configure Group Size
Set the instance limits:
Parameter	Value
Minimum	2
Desired	2
Maximum	5
 This means:
•	Always keep at least 2 instances running 
•	Scale up to 5 instances when needed 
________________________________________
Step 6: Configure Scaling Policy
Choose scaling type:
•	Target Tracking Policy (Recommended) 
o	Example: 
	Metric: Average CPU Utilization 
	Target: 50% 
 This automatically adds/removes instances based on load.
________________________________________
Step 7: Health Checks
•	Enable: 
o	EC2 Health Check 
o	ELB Health Check 
•	Set grace period (e.g., 300 seconds) 
________________________________________
Step 8: Review & Create
•	Review all settings 
•	Click Create Auto Scaling Group 
________________________________________
Result
•	Your application becomes self-healing 
•	Instances automatically: 
o	Launch when traffic increases 
o	Terminate when traffic decreases 
•	Load balancer distributes traffic evenly


CloudWatch Monitoring Configuration (Auto Scaling)
1. Open CloudWatch
•	Go to Amazon CloudWatch 
•	Click on Alarms → Create Alarm 
2. Select Metric
•	Choose: 
o	EC2 
o	Per-Instance Metrics 
o	Select CPU Utilization 
________________________________________
3. Configure Alarm Conditions
Set thresholds based on your scaling needs:
Action	Condition	Threshold
Scale Out ⬆️	CPU Utilization	> 70%
Scale In ⬇️	CPU Utilization	< 30%
•	Evaluation Period: 5 minutes 
•	Example: 
o	If CPU > 70% for 5 minutes → Add instances 
o	If CPU < 30% for 5 minutes → Remove instances 
________________________________________
4. Configure Actions
•	Link the alarm to: 
o	Auto Scaling Policies 
•	Actions: 
o	Trigger Scale Out Policy 
o	Trigger Scale In Policy 
________________________________________
5. Name and Create Alarm
•	Give a name like: 
o	High-CPU-ScaleOut 
o	Low-CPU-ScaleIn 
•	Click Create Alarm 
________________________________________
 How It Works
•	High CPU (>70%) → Traffic is high → Auto Scaling adds EC2 instances 
•	Low CPU (<30%) → Traffic is low → Auto Scaling removes extra instances 
•	Ensures: 
o	High availability 
o	Cost optimization 
Self-Healing Testing in AWS
1. Test Failure Recovery (Auto Healing)
o	Steps:
o	Go to AWS Console → EC2 → Instances 
o	Manually stop or terminate one EC2 instance 
o	The Auto Scaling Group (ASG) will: 
o	Detect the instance as unhealthy 
o	Automatically launch a new EC2 instance 
o	Expected Result:
o	The number of instances returns to the desired capacity 
o	The new instance is automatically registered with the Load Balancer 
 2. Test Load-Based Scaling
o	Generate Traffic Using Apache Benchmark:
o	ab -n 1000 -c 100 http://<LoadBalancer-DNS>
o	Parameters Explanation:
o	-n 1000 → Total number of requests 
o	-c 100 → Concurrent users 
o	Steps:
o	Run the above command from your terminal 
o	Go to AWS Console: 
o	EC2 → Auto Scaling Groups → Activity 
o	CloudWatch → Metrics 
o	Expected Result:
o	CPU utilization increases 
o	CloudWatch alarm triggers 
o	Auto Scaling launches new EC2 instances










