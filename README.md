# Jack_AWS_Loadbalancer
STEP 1: CREATE AN EC2 SERVER IN AWS
1.	Go to AWS Console
2.	Open EC2
3.	Click Launch Instance
Configure:
•	Name: Server-1
•	AMI: Ubuntu 22.04
•	Instance type: t2.micro (Free tier)
•	Key pair: Select existing
•	Network: Default VPC
•	Security Group:
o	Allow SSH (22)
o	Allow HTTP (80)
Launch instance.
Now create another instance:
•	Name: Server-2
•	Same configuration



STEP 2: Install Apache in Both Servers
ssh -i key.pem ubuntu@<public-ip>
sudo apt update -y
sudo apt install apache2 -y
echo "This is Server 1" | sudo tee /var/www/html/index.html
sudo systemctl start apache2
Do same for Server-2:
echo "This is Server 2" | sudo tee /var/www/html/index.html


STEP3:Explanation for the command [echo "This is Server 1" | sudo tee /var/www/html/index.html]
(Apache shows files from this folder: /var/www/html/ index.html),
(echo "This is Server 1"             - echo means: print something),
(| (Pipe symbol)                     - Take output from left side and send it to right side),
                 echo → send output → tee command
(sudo                                – Permission giving),
(What is tee                         - is used to write text into a file),
(FULL MEANING                        - Print "This is Server 1" and save it inside /var/www/html/index.html using admin permission).


STEP4: Create Target Group - (Load Balancer does NOT directly send traffic to EC2.It sends traffic to a Target Group.Then Target Group sends traffic to EC2 instances.)
Go to EC2
(Left side → Target Groups)
(Click Create Target Group)

Settings:
(Target type: Instances)
(Protocol: HTTP)
(Port: 80)
(VPC: Default)
(Click Next)

(Select:
Server-1
Server-2
Click Create)


STEP 5: Create Application Load Balancer
(Go to EC2)
(Click Load Balancers)
(Click Create Load Balancer)
Choose:Configure:

(Name: My-ALB)
(Scheme: Internet-facing)
(IP type: IPv4)
(VPC: Default)
(Availability Zones: Select 2 AZs)
Security Group:
(Allow HTTP (80))
Listener:
(HTTP : 80)
(Forward to → Select Target Group)
(Click Create)

Wait 2–3 minutes.


STEP 6: Test Load Balancer

Go to:
EC2 → Load Balancers → Copy DNS Name

Example:
http://my-alb-123456.ap-south-1.elb.amazonaws.com


EC2 SERVERS:
<img width="1917" height="640" alt="load2" src="https://github.com/user-attachments/assets/482b3b69-d278-4a2e-806c-88ed7ec01ad0" />

TARGET GROUPS:
<img width="1867" height="837" alt="loads1" src="https://github.com/user-attachments/assets/d4af7d4b-db8c-431d-9817-1a6548e38b06" />

LOAD BALANCERS:
<img width="1882" height="740" alt="loasd1" src="https://github.com/user-attachments/assets/60ad4914-51a3-4167-8e18-e3e3b7c3f82c" />

FINAL OUTPUT:
<img width="1742" height="808" alt="load 2" src="https://github.com/user-attachments/assets/ccec1983-4a59-4eeb-9950-239699239608" />



