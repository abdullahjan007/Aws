# Aws (Amazon Web Service)
# DAY 01<br></br>
# What is cloud?<br></br>
Before 20 years, what happened? Organizations buy servers to deploy their applications on the servers. Similarly, like you buy a laptop, install a software in your laptop and then use it. 
So, companies go to ibm, hp or other cloud provider and purchase some 15-20 servers from them and create the datacenter (Datacenter is a place where servers are present with proper configuration, network, temperature etc) and at that time there isn’t any concept of virtualization so what happened? One application is deployed on one server which leads to a resources wastage because server consist of 100GB and 100CPUs but application is of 1GB only and the next time when another application is developed it is deployed on the next server. So, a concept of virtualization comes in and one server is divided into multiple virtual servers and applications are deployed on the virtual server with a single base server. 
Now with the concept of virtualization we can create virtual machines at any part of the world and share their IPs with the other people so they can use it. So, that’s why this concept is called a cloud means they are interconnected I am using the servers without knowing where they are. And who is managing this entire thing? Ans is system administrator. When we do this thing entirely in our organization that’s why we call it private cloud because we use it entirely in our organization. No one from external organization come and use our instance/virtual server. (On-prem data centers)
Amazon and Microsoft saw this as an opportuninty because for a startup, even for a mid-level organization it is difficult to manage servers, their temperature, configurations and other things so aws, Microsoft ask them no problem we can do this for you you just have to purchase/rentout the instances from us. So, this type of cloud is a public cloud where anyone from the world can use the instances. We can also create Virtual Private Cloud in a Public Cloud we will see it later.
<br></br>
# Q: Why Public Cloud is so Popular?<br></br>
A: As we said, it saves the cost and maintenance overhead.
Companies don’t want to dedicate a team for server mainetenance and aws, Microsoft is a pay to go services. 
Initially aws have only ec2 instances/servers, then they provide databases services as well. 
Ab jaisey hi koi cheez popular market may ati ha aws us ki services provide kr deta ha. Let say, it is difficult to setup a kubernetes cluster so what you do? You simply go to aws and ask him give me the kubernetes cluster with 4 nodes.
<br></br>
# Q: Why aws is better than other?<br></br>
A: aws is the cloud pioneer and it takes the early advantage. People uses it at very start and now a days it takes the maximum market share.
<br></br>
# Q: Are people moving away from cloud?<br></br>
A: Moving from private cloud to public cloud is called cloud repatriation. Initially people move from private cloud to public cloud and then some people again moving back from public cloud to private cloud (but these percentages are very small).

# DAY 2 IAM(Identity and Access Management) User:<br></br>

Let suppose, a bank have employee desk, help desk, security desk, lockers area etc. So, when someone enter in a bank there must be authentication and authorization mechanism. Like at the gate he first must be authenticated (like either a person has an account in a bank or he is the employer in the bank or he has some work in the bank jaisey guard gate pay hum say pochta ha kay kia kaam kia ha aur hum btatey hain kay bill jama karwana ha phir wo humey ander janey deta ha) after authentication we enter in the bank and then authorized to the associated department like if we are employer we authorized to the employee dept, locker area and so on… Now imagine if there isn’t any authorization and authentication mechanism, then anyone can enter into the bank and rob the bank. Same is the concept of IAM user. 
Let suppose you are working in an organization and as a devops engineer your responsibility is to create<br></br>
aws account. You create a root user account with some services like EC2, database, S3 and so on. After some time a new employee came and ask me to give him access to the companies aws account and when I give him the root access then there might be a chance kay wo database intentionally or unintentionally delete kr de so what I can do..i ask him kay tumhey kon kon si services ki zaroorat ha and let suppose he say I want to read datatbase and ec2 so I go and create an iam user in which I set the policy to give him database read access and ec2 access after that I share those iam creadentials with him. So in this way he is first authenticated when he adds the credentials to login and then authorized to use the only services that I mentioned in the policy.<br></br>
# IAM have 4 things<br></br>
User, Policies, Groups and Roles..i will explain each of this in following:<br></br>
First disucuss user.. At first when some employee said give me the access to company aws so you first create its’s iam user and for every user you must have to set policies. If policies are not set then iam user is not authenticated or authorized because he don’t know what to do next or which service to use so you must need to set policy for the user. Now discuss groups. See, in a company multiple people are leaving and multiple new people are coming so it is very time taking kay every time you have to create user and attach policies for the multiple new comings or leavings. So, what you can do you create a groups. Let suppose in your company you have 1 group of developers, 1 group of testers, 1 group of Designers etc. When a new people is hired you just ask him kay which group you belong he said I am from developer team so you create its iam user in developer group where policies are set or you just add him in developer group. (Users give authentication and policies gives authorization) (Must use a IAM account instead of root user account. Even if you are DevOps engineer then still use the IAM account with most of the access) <br></br>
# Now discuss about Roles:<br></br>
Role is a temporary set of permissions that AWS services or users can “assume” to do a job securely without passwords. 🔐<br></br>
Roles are mostly related to user but not similar to user. Roles have temporary username and password unlike user which have permanent username and password. Roles are usually used for the external communication like it is used for the services running outside aws (as per my understanding I am not sure about it). If there are two aws accounts and we want to talk between these 2 aws accounts then we use Roles. Let’s take a scenario:<br></br>
Let suppose developer create an application but he don’t use the on prem database instead he use the database services on cloud and his application is present on private cloud (same scenario jo Ibrahim nay kia tha medical cloud waley project may…jb us nay qdrant db use ki thi). Now when a customer wants to use the application.. application takes data from the aws database and give it to the user and this data fetching work is done through roles.

# CHATGPT OVERVIEW:<br></br>
An IAM Role is like a temporary permission badge in AWS.<br></br>
👉 No username<br></br>
👉 No password<br></br>
👉 Used temporarily<br></br>
________________________________________<br></br>
# Easy definition 🌱<br></br>
IAM Role = Permissions without a permanent user<br></br>
Instead of who you are, a role defines what you are allowed to do for a short time.<br></br>
________________________________________<br></br>
# Real-life example 🎟️<br></br>
Example: Hotel Key Card<br></br>
•	Hotel = AWS<br></br>
•	Rooms = AWS services<br></br>
•	Key card = IAM Role<br></br>
When you check in:<br></br>
•	You get a temporary key card<br></br>
•	It works only during your stay<br></br>
•	It expires automatically<br></br>
You don’t create a new employee just to stay one night — same idea with roles.<br></br>
________________________________________<br></br>


# Why IAM Roles are needed ✅<br></br>
Using passwords or access keys:<br></br>
•	Can be leaked<br></br>
•	Are hard to rotate<br></br>
IAM Roles:<br></br>
✅ No stored keys<br></br>
✅ Temporary access<br></br>
✅ More secure<br></br>
________________________________________<br></br>
# Common Simple Scenarios 🧠<br></br>
1️⃣ EC2 instance needs S3 access<br></br>
Instead of:<br></br>
•	Creating IAM user<br></br>
•	Storing keys on server ❌<br></br>
Do this:<br></br>
•	Create IAM Role with S3 permission ✅<br></br>
•	Attach role to EC2<br></br>
👉 EC2 automatically gets temporary access<br></br>
________________________________________<br></br>
2️⃣ Employee temporarily needs admin access<br></br>
•	Normal access: Developer<br></br>
•	For 1 hour: Admin<br></br>
Give:<br></br>
•	Role with admin permissions<br></br>
•	Role expires after session<br></br>
✅ No password sharing<br></br>
________________________________________<br></br>
3️⃣ One AWS account accessing another<br></br>
•	Account A needs access to Account B<br></br>
•	Use role assumption<br></br>
Think of it as borrowing keys, not owning them.<br></br>
________________________________________<br></br>
# Simple technical example 🔧<br></br>
IAM Role Policy (what it can do)<br></br>
{<br></br>
  "Effect": "Allow",<br></br>
  "Action": "s3:GetObject",<br></br>
  "Resource": "*"<br></br>
}<br></br>
✅ Allows reading files from S3<br></br>
❌ Cannot delete or create files<br></br>
________________________________________<br></br>
Trust Policy (who can use the role)<br></br>
{<br></br>
  "Effect": "Allow",<br></br>
  "Principal": {<br></br>
    "Service": "ec2.amazonaws.com"<br></br>
  },<br></br>
  "Action": "sts:AssumeRole"<br></br>
}<br></br>
🧠 Meaning:<br></br>
•	EC2 is trusted<br></br>
•	EC2 can use this role<br></br>
•	Nobody else can<br></br>

# DAY 3 EC2(Elastic Cloud Compute):<br></br>

# Q: What is an EC2 instance?<br></br>
EC2 (Elastic Cloud Compute) as name suggest that we are requesting aws to give us a compute which is a combination of CPU, RAM and disk inshort we request aws to give us a virtual server. <br></br>
Let suppose I am using a laptop and now I want kay my laptop is used by 2-3 more people so what I can do..i simply install hypervisor on my laptop and create a 2-3 virtual server/env now my laptop is used by 2-3 people other than me..Laptop is very small thing, servers are very expensive. So, usually people buy one server and multiple virtual servers are created on top of it and people use it with the help of hypervisor. Same goes for aws. Aws has a large datacenter across the world. When we ask aws to give me a ec2 means virtual server at specific region then what happened? My request is go to aws hypervisor and then aws assigned us an instance of ec2. (Not cnfrm)<br></br>
We noticed that some of the aws services have a prefix Elastic. What this prefix mean? The services that can be scaled up or scaled down based on usage are usually named with a prefix Elastic i.e EKS, EBS, EC2.<br></br>

# Q: Why we should use an EC2 instance?<br></br>
To reduce the maintenance overhead. Let suppose as a devops engineer my task is to create a virtual machines for 100 developers so what I can do? First purchase a server then do the configuration and assigns VM to a developers but after this a dedicated team is needed for maintenance but with the help of Public Cloud. This type of things are done by cloud provider itself. AWS EC2 is a pay to go service means I can only for those time when I use the server. If at night I usually don’t use the server then there isn’t any need to pay.. simply close the EC2 instance and done. Also due to Elastic feature we can easily scaled up or scaled down the instance according to our need.<br></br>

# Types of EC2 instances:<br></br>
General Purpose EC2<br></br>
Memory Optimized EC2<br></br>
Storage Optimized EC2<br></br>
Compute Optimized EC2<br></br>
Accelerated EC2<br></br>

Let suppose when you go to IBM and ask them to give you a server. They ask you what type of servers you want? Then based on your usage/your application you answer them..Like if you want big data analytics then go for memory optimized server or if you want fast computations for bitcoin etc then go for a  memory optimized EC2.<br></br>

In interview usually interviewer asked kay what type of EC2 instances you prefer or you use? The answer is: based on my application complexity or usage it varies.<br></br>

In the same way we ask aws to give us a general purpose ec2 instance for this demo. Steps to create all types of ec2 instances are exactly same only price varies. <br></br>


# Availablility Zones and Regions:<br></br>
Aws have services across the world so it is divided into multiple regions like Asia, Eurpoe, USA and in each region it have multiple Availablity zones. Incase of any issue at one availability zone the other availabilityzone is responsible to provide the services efficiently. And the selection of regions depends on multiple reasons like if you are in Europe and want less latency then you would select the region of your instance in Europe instead of Asia etc.<br></br>
Let suppose you are working for a bank in Europe and the rule is to not put data outside of Europe for security purposes so in this case you should use the region in Europe not in Asia or any other.<br></br>

# Inbound and Outbound Traffic Request:<br></br>
Inbound traffic is the request that is coming inside aws to your EC2 instance and outbound is the request that goes outside. <br></br>

# DAY 4 VPC (Virtual Private Cloud):<br></br>
Let’s understand this concept with a very easy example.<br></br>
Let suppose there’s a village and some lazy persons are present in this village. These persons are so much lazy enough kay they are unable to make their houses because house making process takes time, effort etc. There is also one wise person living in this village. The wise person takes their laziness as an advantage. The wise person purchased a big land in the village and asked the lazy person that you are lazy enough to build the houses but you want the house to live so no problem just tell me your house requirement I will build the house for you in my purchased area according to your requirement and you have to pay me for this. The lazy people agreed on the deal and they paid the wise man and in return they got their houses. But another group of people living in the village noticed one thing they said there’s a privacy breach. In order to save the money, what wise man did? He make the houses very close to each other and any person can easily be accessible by any house and if privacy of one house breach then privacy of other houses may ultimately breach which raised the security concerns. We don’t want this type of houses. Infact we want the houses that are more secure. After this what wise man did? In order to save his business.. He proposed another plan. He said ok, If you people come in a group then, I create a secure property in my purchased area and I create houses in that secured area. Now only authorized persons (like you, your relatives and the persons you know) be only able to come to your house. For this purpose, I create a main gate at the front of the secure property so anyone who want to come to secure property he first authorized to the main gate. After entering through the main gate there are houses of multiple people and visitor wants to go to a Mr. A home then what happened inside the secure property there’s a guider that guide the visitor to Mr. A home. After reaching the Mr. A home the visitor is again checked for authorization. If visitor is authorized then he is able to enter in Mr. A home. <br></br>
This approach is liked by everyone and other people in the village is fascinated by this plan and they ask the wise man to make a security group for their tribe as well. In this way wise man create a multiple secure property in his purchased area.(For more clarity see picture which is present in document)<br></br>
 
# Now in Terms of DevOps Perspective:<br></br>
Like the same way wise man purchased a big land in the same way AWS have a big region across the world like in Ohio or in Mumbai. <br></br>
Let suppose there are 3 companies named company1, company2, company3 and one startup named startup1. These companies are fed up with managing their datacenters and startup don’t have enough money to build its own datacenter so what happened AWS said to these companies and startup kay no need to worry you can host your application in my data centers. I have datacenters across the world just say in which region you want to host your application and I host your application in that region or request the EC2 instances/VMs. I will give you as many VMs as you want. How AWS host? We assume company1 wants 2 VM, company 2 wants 3 VM, company 3 wants 1 VM and startup wants 1 VM. What aws do? AWS host all these VMs on one single server. As startup have less money so they don’t spend much on security. So, what happened? After some time a hacker be able to hack the startup VM and now he is able to hack VMs of other companies as well because they are also present in the same server. So, inshort by hacking one VM hacker is able to hack the entire server. This is a big issue. So after 2014, a concept of Virtual Private Cloud comes in where companies or group of companies can create their own VPC and this VPC is configured by devops engineer by reading the aws provided documentation and according to company need.<br></br>
Now let’s take an example for only one organization let say TCS and there’s one project under DevOps in this organization. Now we ask aws to create a VPC for this organization. Aws ask for size of the VPC? In previous scenario we set the size of land in terms of hecter and acre but in aws VPC we set the size by setting the IP address range. Let suppose I say IP address range for my VPC is 172.20.0.0/16 it means 255*255=65025 ip address are assigned for the instances in this VPC. TCS is one project there are many small/sub projects in it as well(like one project related to payment, other related to transaction etc) (In the same way Bahria is one housing society and there are multiple blocks in this society) so in VPC for internal projects devops engineer will split the ip among those internal projects like 172.20.10.0/16 (means 255 ip addresses) given to payment related project, 172.20.11.0/16 (means 255 ip addresses) given to transaction related project and these are called subnet mask (private subnets bcz they don’t have access to internet). Now after this we want to make our app accessible to the customer and as we said earlier we setup a main entry gate through which only authorize one can go this entry gate. This gate way is actually a pass to entry in the VPC. This gateway is called internet gateway. After this entrance, we are present on Public Subnet and loadbalancer is associated with this publicsubnet. Loadbalancer don’t know where to go. Loadbalancer knows the target group but don’t know the route (usey pta hota ha kay usney kidhr jana ha but rasta nhi pta hota usey).So, route table can help to reach the destination but at destination let suppose there is a security guard here which we can say is security group that ask ok on which port do you want to access me or from which IP address you are coming from? What is your ip address then security group said ok only if your are coming from particular ip address through the internet then I will allow you the access and that way you will finally reach to your application.<br></br>
In simple terms jb ap bahria jatey ho main gate pay gurad hota ha ap us say clearance karwatey ho kay meray relaitives ka ghr ha idher phir ap apna id card submit karwatey ho aur ander jatey ho..phir enter honey kay baad ap roads, fountains, statues dekhtey ho ye public subnet ha aur logo kay ghr private subnet hain jo abhi nazer nhi a rhy ander thora sa jao ga street may tb nazer ayein gay..ab mainey let suppose Mr.Ali kay ghr jana ha..mujhe ye tou pta ha kay jana ha but rasta nhi pta ma aik loadbalancer hu… tou ma signs board ko dekh kay jao ga aur signboards ko hum routetable boltey hain. Phir ma Mr. Ali kay ghr chala gya ab us kay ghr kay bahir bhi aik guard khara ha (NAT) ab ye guard meray say pochey ga kay btao kidher say ao ho> kis say milna ha? Ma phir is guard ko saari detail du ga us kay baad hi ma Mr.Ali kay ghr may enter ho saku ga. (For more clarity see picture which is present in document)<br></br>
 
# NACL:<br></br>
Let suppose I want to attach the same security group (guards infront of houses) to multiple EC2 instances within a same subnet or want to repeat the security group configuration so instead of doing this all the time instead we use NACL they are basically automation for the security groups. Instead of defining each and every method again and again we can define as part of NACL.<br></br>

# NAT Gateways:<br></br>
Let suppose your EC2 inside VPC wants to download something from internet but due to security reasons you don’t want to expose the VPC EC2 IP to outside world but downloading is necessary so what we can do? We use the NAT gateway… NAT adds a mask to the IP (or we can say it changes the IP) and access the thing outside the VPC. NAT will try to mask the IP address It will change the IP address with the public IP address either of the load balance or either of the router. If it is using loadbalancer we say SNAT and if it is using route table we say it NAT gateway. <br></br>
For private subnet we use NAT for internet access of our app/instance<br></br>


# GPT PERSPECTIVE:<br></br>
# What is a VPC?<br></br>
A VPC is like your own private neighborhood in the cloud.<br></br>
•	Just like a real neighborhood, you can control who can enter, where the roads go, and how the houses (servers) are built.<br></br>
•	In AWS, a VPC is your isolated network where you can launch AWS resources like EC2 servers, databases, and load balancers safely.<br></br>
________________________________________<br></br>
# Key Components of a VPC with Real-Life Examples<br></br>
1.	Subnets – like blocks in your neighborhood<br></br>
o	You can divide your VPC into smaller sections called subnets.<br></br>
o	Example:<br></br>
	A public subnet = the houses facing the main road (accessible to everyone).<br></br>
	A private subnet = the houses inside, away from the main road (only you and your guests can access).<br></br>
2.	Internet Gateway (IGW) – like the main gate of the neighborhood<br></br>
o	If you want your neighborhood to connect to the city (internet), you install a main gate.<br></br>
o	Example: EC2 servers in public subnets can use this gate to access the internet.<br></br>
3.	NAT Gateway – like a private driveway with security<br></br>
o	Your inner houses (private subnets) can’t go directly to the city (internet) but can go through a secure driveway (NAT).<br></br>
o	Example: Your private database server downloads updates via NAT but isn’t directly exposed to the internet.<br></br>
4.	Route Tables – like street signs in your neighborhood<br></br>
o	They decide where traffic goes inside your VPC and to the outside world.<br></br>
o	Example: A street sign tells public subnet traffic to go to the Internet Gateway, while private subnet traffic goes to the NAT Gateway.<br></br>
5.	Security Groups & Network ACLs – like fences and security guards<br></br>
o	They control who can enter or leave each house.<br></br>
o	Example: Only your office computers can access your database server, like a locked gate.<br></br>
________________________________________<br></br>
# Real-Life Analogy: Building Your Cloud Office<br></br>
Imagine you’re building an office campus:<br></br>
•	VPC = the whole campus<br></br>
•	Subnets = different areas (office buildings, storage, parking)<br></br>
•	Internet Gateway = main entrance for visitors<br></br>
•	NAT Gateway = service entrance for deliveries<br></br>
•	Route Tables = signs showing directions<br></br>
•	Security Groups = office locks, keycards for employees<br></br>
With all this, you control who can go where, which buildings connect to the outside world, and how traffic flows safely.<br></br>

# EXTRA THINGS:

# SSH
SSH stands for Secure Shell.<br></br>
It’s a secure way to connect to another computer over a network, usually to control a server remotely.<br></br>
In simple terms<br></br>
SSH lets you:<br></br>
•	Log in to another computer from far away<br></br>
•	Run commands as if you were sitting in front of it<br></br>
•	Do all of this safely (encrypted)<br></br>
Why SSH is important<br></br>
•	🔐 Encrypted: Passwords and data can’t be easily stolen<br></br>
•	🌍 Remote access: Manage servers from anywhere<br></br>
•	⚙️ Admin tasks: Install software, edit files, restart services<br></br>
# Common uses<br></br>
•	Connecting to a Linux server<br></br>
•	Managing cloud servers (AWS, Azure, etc.)<br></br>
•	Secure file transfer (using scp or sftp)<br></br>
•	Git connections (e.g., GitHub via SSH keys)<br></br>

# Basic example<br></br>
ssh username@server_ip<br></br>
# Example:<br></br>
ssh alice@192.168.1.10<br></br>
SSH keys (very common)<br></br>
Instead of passwords, SSH often uses key pairs:<br></br>
•	🔑 Private key → stays on your computer<br></br>
•	🔓 Public key → stored on the server<br></br>
This is more secure than passwords.<br></br>

# SUBNET AND SUBNET MASK: (More understanding needed on this topic, watch video from youtube)<br></br>

# 🌐 First: What is an IP address? (VERY important)<br></br>
Every device on a network has an IP address.<br></br>
Think of it like a home address.<br></br>
Example IP:<br></br>
192.168.1.10<br></br>
This number tells:<br></br>
•	Which network the device is in<br></br>
•	Which device it is inside that network<br></br>
________________________________________<br></br>
# 🏘️ What is a Network?<br></br>
A network is a group of devices that can talk to each other.<br></br>
Example:<br></br>
•	All devices connected to your Wi-Fi router<br></br>
•	All computers inside an office<br></br>
________________________________________<br></br>
# 🧩 Now… What is a Subnet?<br></br>
Simple definition:<br></br>
A subnet is a smaller network inside a bigger network.<br></br>
________________________________________<br></br>
# 🏙️ Real-life example (BEST way to understand)<br></br>
Imagine:<br></br>
•	A city = Big network<br></br>
•	Areas / blocks inside the city = Subnets<br></br>
•	Houses = Devices<br></br>
Instead of one giant messy city, we divide it into organized areas.<br></br>
________________________________________<br></br>
# Why do we create subnets?<br></br>
1.	🚀 Faster communication<br></br>
2.	🔐 Better security<br></br>
3.	🧠 Easier management<br></br>
4.	📉 Less network traffic<br></br>
So:<br></br>
Subnet = splitting one big network into smaller parts<br></br>
________________________________________<br></br>
# 🎭 What is a Subnet Mask?<br></br>
Now comes the key part.<br></br>
Simple definition:<br></br>
A subnet mask tells:<br></br>
“Which part of the IP address is the network, and which part is the device”<br></br>
________________________________________<br></br>
# 📦 IP Address has TWO parts<br></br>
Example:<br></br>
192.168.1.10<br></br>
•	192.168.1 → Network part<br></br>
•	10 → Device (host) part<br></br>
But how does the computer know this?<br></br>
👉 Using the subnet mask<br></br>
________________________________________<br></br>
# 🎭 Subnet Mask Example<br></br>
Common subnet mask:<br></br>
255.255.255.0<br></br>
Put them together:<br></br>
IP Address	192.168.1.10<br></br>
Subnet Mask	255.255.255.0<br></br>
This mask says:<br></br>
•	First 3 numbers = network<br></br>
•	Last number = device<br></br>
________________________________________<br></br>
# 🧠 Easy trick to remember<br></br>
•	255 = network part<br></br>
•	0 = device part<br></br>
So:<br></br>
255.255.255.0<br></br>
means:<br></br>
Network.Network.Network.Device<br></br>
________________________________________<br></br>
# 🏠 What devices belong to the same subnet?<br></br>
With:<br></br>
Network: 192.168.1.0<br></br>
Mask:    255.255.255.0<br></br>
Devices in SAME subnet:<br></br>
•	192.168.1.1<br></br>
•	192.168.1.5<br></br>
•	192.168.1.200<br></br>
Devices in DIFFERENT subnet:<br></br>
•	192.168.2.10 ❌<br></br>
•	10.0.0.5 ❌<br></br>
________________________________________<br></br>
#🚦 Why subnet mask is CRUCIAL<br></br>
Before sending data, your computer asks:<br></br>
“Is this device in my subnet?”<br></br>
•	✅ YES → send directly<br></br>
•	❌ NO → send to router<br></br>
Subnet mask helps answer this question.<br></br>
________________________________________<br></br>
# 🧮 CIDR notation (small but important)<br></br>
Sometimes you’ll see:<br></br>
192.168.1.0/24<br></br>
This means:<br></br>
•	/24 → first 24 bits are network<br></br>
•	Same as:<br></br>
255.255.255.0<br></br>
Common ones:<br></br>
CIDR	Subnet Mask<br></br>
/8	255.0.0.0<br></br>
/16	255.255.0.0<br></br>
/24	255.255.255.0<br></br>
________________________________________<br></br>
# 🔪 Subnetting (splitting networks)<br></br>
Example:<br></br>
•	One network: 192.168.1.0/24<br></br>
•	254 devices possible<br></br>
Split into 2 subnets:<br></br>
•	192.168.1.0/25<br></br>
•	192.168.1.128/25<br></br>
Each subnet:<br></br>
•	126 devices<br></br>
This is subnetting.<br></br>
________________________________________<br></br>
# 🛑 Special addresses in a subnet<br></br>
For 192.168.1.0/24:<br></br>
Address	Meaning<br></br>
192.168.1.0	Network address<br></br>
192.168.1.1	First device<br></br>
192.168.1.254	Last device<br></br>
192.168.1.255	Broadcast<br></br>
You cannot assign:<br></br>
•	Network address<br></br>
•	Broadcast address<br></br>
________________________________________<br></br>
# 🧠 One-line summary<br></br>
•	Subnet = small network inside a big one<br></br>
•	Subnet mask = tells which part is network & which part is device<br></br>
•	Purpose = speed, security, organization<br></br>
________________________________________<br></br>
# 🔚 Final analogy (easy to remember)<br></br>
📍 IP address → House number<br></br>
🏘️ Subnet → Area / block<br></br>
🎭 Subnet mask → Map showing area boundaries<br></br>
🚦 Router → Post office between areas<br></br>
# DAY 5 (Security Groups and NACL):
# Something about loadbalancer (Side Topic/Side Thing): <br></br>
Loadbalancer is usually placed by devops engineers in public subnet. It can be directly access to the outside world and this load balancer can also forwards the request to the private subnet or it can have access to the private subnet.<br></br>
<br></br>
VPC introduces the concept of Virtual Private Cloud in the world of Public Cloud. After the VPC mechanism like internet gateway (Main checkpost before entering in RWP) say pass hogya loadbalancer nay request agey forward kr di phir let suppose E block may gya aur udher E block may aik aur guard ha (society main gate guard) jis say pass kr kay logo kay ghr may jye ga (guard outside home). Once the load balancer forwards the request to the private subnet If we add more security at a subnet level. What we will do? We will start using NACLs (main building gate guard) and even if we bypass this we can add security at EC2 level (the location where our application is actually deployed) so at the EC2 level if we add more security we call it security group.<br></br>
In aws, there are multiple layers where we add security because security is a very important component. Any organization that moves to public cloud it first see’s the security of that public cloud regardless of cost and anything else because all important info of the organization is present on the public cloud.<br></br>

AWS said security is a shared responsibility. What this mean? AWS said, we can add as much security as possible from our side like NACL, SG etc but as it is a shared responsibility so we did our part and we need devops Engineers or network admin or AWS admin to do their part of security as well. <br></br>
SG and NACL is the last part of security in AWS and it is very critical because if we left this last part of security unattended there might be a chance kay our application got hacked.<br></br>

# Security Groups:<br></br>
Now discuss about Security Groups. Security Groups are at instance level. When we create an AWS account, aws gives us a bydefault VPC. AWS don’t do anything or any work without VPC so that’s why it create bydefault VPC but we can create our custom VPC as well. In Day 3, we create an EC2 instance and deployed the Jenkins on it but we are unable to access the Jenkins app because something is blocking it so what we can do we configure the security groups at instance level. We allowed the port 8080 and also allowed all the traffic after this we are able to access the Jenkins app. As, we dicussed earlier, AWS said security is a shared responsibility. So aws done its part by not allowing the traffic and now as a devops engineer its’s your responsibility to configure the security according to your need. Like in this case we configure the security by allowing all traffic and port 8080 but keep in mind don’t allow multiple ports randomly because it cause unnecessary traffic to reach your application or EC2 instance and also let suppose you open the port 9000 and that port is not in use and some hacker might try to access this port which cause your app to be hacked as well.  <br></br>

Now there are two things in Security groups. One is inbound traffic and other is the outbound traffic. Inbound means anything coming to your application that is present in EC2 instance and outbound traffic means anytraffic that is going out of your application. Letsuppose you are using amazon.com so a user request something to amazon that is inbound traffic and based on your request lets assume amazon.com sends the request to google pay that’s the outbound traffic. Bydefault aws set security on both inbound and outbound. For outbound aws allows all the traffic except for port 25 but for inbound aws blocks the traffic. You have to set the inbound rules by going into Securty groups.<br></br>
AWS bedefault block the outbound traffic on port 25. The reason is port 25 is mailing service and aws don’t want any type of spamming activity and don’t want to locate or record the IP address of your application that is present in the EC2 instance.
If security groups are doing all the things then why there’s a need of NACL?<br></br>

# NACL(Network Access Control List):<br></br>
Public subnet ko hum kisi society kay blocks bhi samjh saktey hain..like block A of bahria, block B of bharia etc..<br></br>

NACL does NOT override Security Groups.<br></br>
Traffic must be allowed by BOTH.<br></br>
If NACL blocks, traffic is blocked even if SG allows.<br></br>

NACL is at subnet level. DevOps Engineers plays an important role at NACL level as well. Now take an example: Let suppose 1 EC2 instance is given to 1 development team and this development team deploys a Jenkins app or any other application on that instance and development teams know that they should not allow all the traffic on the instance they only allow certain traffic on certain ports like in case of Jenkins app only allow the traffic on 8080 port but to make the process easy and faster what the development team did? They simply allow all the traffic on their EC2 instance they ignore the aws security they don’t bother to set the inbound and outbound rules but as a devops engineer, network administrator, or administrator what you did? You set a rule or security at subnet level.. Let suppose you set a security at subnet level kay only traffic from Pakistan is allowed to reach the app that is deployed on the instance at port 8080 in a private subnet. So, what happened although at instance level (where we specify security group) you set the rule of allow all the traffic on all ports but at subnet level (where we specify the NACL) devops engineer also define some security rules… and client who wants to reach your app that is present in EC2 instance is first checked at NACL level if NACL security is passed then it is allowed to checked by security groups at instance level and if it is passed at security group as well then your client reach the application at EC2 instance level but in case your client fails to pass the security at NACL level then no matter it passed the security at seccurity group or not.. NACL just don't allow the client to enter and reach the app. (not cnfrm)<br></br>
# Confirm thing is as follow, in easy wording:<br></br>
NACL does NOT override Security Groups.<br></br>
Traffic must be allowed by BOTH.<br></br>
If NACL blocks, traffic is blocked even if SG allows. Means ager society ka guard hi ander nhi aney de rha tou E block tk ponch hi nhi sako gay<br></br>

In NACL you can set both inbound and outbound rules but in SG you allow only inbound rules, outbound rules are automatically allowed. <br></br>
NACL is also used for automation like if I set NACL for some private subnet (E block in a society tou ab E block may jitney bhi ghr ho gay saab pay ye rule apply ho ga) and in that subnet let suppose there are 1000 instances so same rule is applied to all 1000 instances you only have to set at NACL level.Scene aisa ha kay let suppose ap nay 1000 instances ya app pay koi rule define karna ha so instead of set all this on 1000 apps/instances bari bari what you can do you? put them in a private subnet and set a rule at NACL level is say hoga ye kay aik dafa rule set karney say all 1000 instances/apps pay same rule apply ho jye ga (not cnfrm) <br></br>
If we want to deny or block the traffic like what type of traffic we want to allow or what type of traffic we want to deny in that scenario we set the rule at NACL level.<br></br>
But Security group is only used for allowing traffic. Security group doesnot deny any trafiic<br></br>


# GPT Overview:<br></br>
# Big Picture (1-line summary)<br></br>
Security Groups = bodyguards at your house door<br></br>
NACLs = security gates at the society entrance<br></br>
Both control traffic, but at different levels.<br></br>
________________________________________<br></br>
# 1️⃣ Security Groups (SG)<br></br>
# 🏠 Real-life example<br></br>
Imagine your house:<br></br>
•	You have a door<br></br>
•	You decide who can enter<br></br>
•	If someone is allowed in, they can also leave freely<br></br>
➡️ That door is a Security Group<br></br>
________________________________________<br></br>
# 🧠 Easy definition<br></br>
A Security Group is a virtual firewall attached to a server (EC2 instance) that controls:<br></br>
•	Who can come in (inbound rules)<br></br>
•	Who can go out (outbound rules)<br></br>
________________________________________<br></br>
# 🔑 Key characteristics (easy words)<br></br>
Feature	Meaning<br></br>
Instance-level	Works on EC2 directly<br></br>
Stateful	If traffic is allowed in, response is automatically allowed out<br></br>
Allow rules only	❌ No “deny” rules<br></br>
Default deny	Everything blocked unless you allow it<br></br>
________________________________________<br></br>
# 🧑💻 Technical example<br></br>
You have a web server (EC2):<br></br>
Inbound rules:<br></br>
•	Allow HTTP (80) from 0.0.0.0/0<br></br>
•	Allow SSH (22) only from your IP<br></br>
Outbound rules:<br></br>
•	Allow all traffic<br></br>
# 👉 Result:<br></br>
•	Users can open the website<br></br>
•	Only you can SSH<br></br>
•	Server responses are automatically allowed<br></br>
________________________________________<br></br>
# 📌 When to use Security Groups?<br></br>
•	Protect individual EC2 instances<br></br>
•	Control application-level access<br></br>
•	Fine-grained security<br></br>
________________________________________<br></br>
# 2️⃣ NACL (Network Access Control List)<br></br>
# 🏢 Real-life example<br></br>
Imagine a gated society:<br></br>
•	Security guard checks everyone entering<br></br>
•	Security guard also checks everyone leaving<br></br>
•	Some people are explicitly blocked<br></br>
➡️ That gate is a NACL<br></br>
________________________________________<br></br>
# 🧠 Easy definition<br></br>
A NACL is a firewall that works at the network (subnet) level and controls:<br></br>
•	Inbound traffic<br></br>
•	Outbound traffic<br></br>
________________________________________<br></br>
# 🔑 Key characteristics (easy words)<br></br>
Feature	Meaning<br></br>
Subnet-level	Applies to all servers in subnet<br></br>
Stateless	Inbound & outbound must be allowed separately<br></br>
Allow & Deny rules	✅ Can explicitly block traffic<br></br>
Rule order matters	Lowest number wins<br></br>
________________________________________<br></br>
# 🧑💻 Technical example<br></br>
Subnet NACL rules:<br></br>
Inbound:<br></br>
•	Allow HTTP (80) from 0.0.0.0/0<br></br>
•	Deny SSH (22) from all<br></br>
Outbound:<br></br>
•	Allow HTTP responses (1024–65535)<br></br>
# 👉 Result:<br></br>
•	Website works<br></br>
•	SSH is blocked even if SG allows it<br></br>
________________________________________<br></br>
# 📌 When to use NACL?<br></br>
•	Extra layer of security<br></br>
•	Block specific IP ranges<br></br>
•	Control whole subnet traffic<br></br>
________________________________________<br></br>
#🔥 Security Group vs NACL (Simple Comparison)<br></br>
Feature	Security Group	NACL<br></br>
Level	EC2 instance	Subnet<br></br>
Stateful	✅ Yes	❌ No<br></br>
Allow/Deny	Allow only	Allow & Deny<br></br>
Rule order	Not important	Important<br></br>
Default	Deny all inbound	Allow all<br></br>
________________________________________<br></br>
# 🧠 Best Way to Remember<br></br>
•	Security Group = Who can knock on your door<br></br>
•	NACL = Who can enter your neighborhood<br></br>
# 💡 AWS best practice:<br></br>
Use both together → NACL for coarse control, SG for fine control<br></br>
How NACL and Security groups relate to each other?<br></br>

# Big Picture Relationship (1 line)<br></br>
Traffic must pass NACL first, then Security Group<br></br>
If either one blocks, traffic is blocked<br></br>
________________________________________<br></br>
# Step-by-step relationship (Real-life analogy)<br></br>
# 🏘️ Real life<br></br>
You visit a friend who lives in a society:<br></br>
1.	Society gate security checks you → NACL<br></br>
2.	Friend’s house door checks you → Security Group<br></br>
✔️ You enter only if both allow you<br></br>
________________________________________<br></br>
# Technical traffic flow (AWS)<br></br>
Incoming traffic path:<br></br>
Internet<br></br>
   ↓<br></br>
NACL (Subnet level)<br></br>
   ↓<br></br>
Security Group (EC2 level)<br></br>
   ↓<br></br>
EC2 Instance<br></br>
Outgoing traffic path:<br></br>
EC2 Instance<br></br>
   ↓<br></br>
Security Group<br></br>
   ↓<br></br>
NACL<br></br>
   ↓<br></br>
Internet<br></br>
________________________________________<br></br>
# How they depend on each other<br></br>
🔹 Rule #1: Both must allow traffic<br></br>
•	If NACL allows but SG blocks → ❌ Blocked<br></br>
•	If SG allows but NACL blocks → ❌ Blocked<br></br>
•	If both allow → ✅ Allowed<br></br>
________________________________________<br></br>
🔹 Rule #2: Stateful vs Stateless matters<br></br>
Scenario	What happens<br></br>
SG allows inbound	Response is automatically allowed<br></br>
NACL allows inbound	❗ Outbound must also be allowed<br></br>
👉 This is why NACL needs more rules<br></br>
________________________________________<br></br>
# Example (Very common exam & real case)<br></br>
Case: Web server (Port 80)<br></br>
NACL<br></br>
•	Inbound: Allow 80<br></br>
•	Outbound: Allow 1024–65535<br></br>
Security Group<br></br>
•	Inbound: Allow 80<br></br>
•	Outbound: Allow all<br></br>
✔️ Website works<br></br>
________________________________________<br></br>
# ❌ What if outbound NACL rule is missing?<br></br>
•	Request reaches server<br></br>
•	Response is blocked at NACL outbound<br></br>
•	Website does NOT load<br></br>
________________________________________<br></br>
# Who does what? (Clear responsibility split)<br></br>
# NACL	Security Group<br></br>
Broad network rules	Fine-grained instance rules<br></br>
IP blocking	Application access<br></br>
Subnet protection	Server protection<br></br>
First line of defense	Second line of defense<br></br>
________________________________________<br></br>
# Best Practice (Important)<br></br>
NACL = simple, strict, minimal rules<br></br>
Security Groups = detailed, application-specific rules<br></br>
Example:<br></br>
•	NACL: Allow HTTP, HTTPS, SSH only<br></br>
•	SG: Allow HTTP from all, SSH only from admin IP<br></br>
________________________________________<br></br>
# Interview one-liner (very useful)<br></br>
NACL acts as a subnet firewall and Security Group acts as an instance firewall; traffic must be allowed by both to reach the instance.<br></br>
I learned at one point kay something blocked at NACL level but allowed at SG level then the configuration that is done at NACL level is followed instead of SG level.. Let suppose if some developer by mistake allow all the traffic on all ports at SG level but i as a devops engineer set the rule at NACL level that only traffic with specific IP can reach at port 8080 so in that scenario NACL level policy is used...What are your thoughts on this?<br></br>
Short, correct statement (fixing the wording)<br></br>
NACL does NOT override Security Groups.<br></br>
Traffic must be allowed by BOTH.<br></br>
If NACL blocks, traffic is blocked even if SG allows.<br></br>
So in practice, NACL becomes the effective gate when it is more restrictive.<br></br>
________________________________________<br></br>
# Apply this to your scenario (step-by-step)<br></br>
Your setup (restated clearly)<br></br>
Security Group (mistake by developer):<br></br>
•	Inbound: Allow ALL traffic, ALL ports, ALL IPs<br></br>
NACL (your DevOps control):<br></br>
•	Inbound:<br></br>
o	Allow port 8080 from specific IP<br></br>
o	Deny everything else (explicit or implicit)<br></br>
________________________________________<br></br>
# What actually happens in AWS<br></br>
Incoming traffic flow:<br></br>
Client → NACL → Security Group → EC2<br></br>
Case 1:<br></br>
📌 Client from allowed IP, port 8080<br></br>
•	NACL: ✅ Allowed<br></br>
•	SG: ✅ Allowed (everything open)<br></br>
✔️ Traffic reaches EC2<br></br>
________________________________________<br></br>
Case 2:<br></br>
📌 Client from any other IP or any other port<br></br>
•	NACL: ❌ Blocked<br></br>
•	SG: ❓ Doesn’t matter (never reached)<br></br>
❌ Traffic is dropped at NACL<br></br>
________________________________________<br></br>
# Conclusion for your scenario<br></br>
✅ Your NACL rules are effectively enforced<br></br>
✅ You successfully protected the system<br></br>
❌ SG misconfiguration still exists but is neutralized<br></br>
So yes:<br></br>
Even if SG is wide open, NACL can stop traffic earlier<br></br>
________________________________________<br></br>
# Why this is NOT called “override”<br></br>
This is the subtle but important point 👇<br></br>
•	SG does not even get evaluated if NACL blocks<br></br>
•	SG and NACL are AND conditions, not priority-based<br></br>
Logical view:<br></br>
Traffic Allowed = NACL_ALLOW AND SG_ALLOW<br></br>
________________________________________<br></br>
# Why AWS designed it this way (security layering)<br></br>
This is called Defense in Depth:<br></br>
Layer	Purpose<br></br>
NACL	Coarse, admin-controlled guardrail<br></br>
SG	App-level, developer-controlled<br></br>
This is exactly why DevOps/SRE teams lock down NACLs:<br></br>
•	To protect against human mistakes<br></br>
•	To enforce organization-level boundaries<br></br>
________________________________________<br></br>
# Important caution (real production warning ⚠️)<br></br>
Using NACLs as primary security can cause issues:<br></br>
•	Stateless → easy to break apps<br></br>
•	More rules to maintain<br></br>
•	Harder to debug than SGs<br></br>
Best practice used by senior DevOps teams:<br></br>
•	NACL: minimal, restrictive, stable<br></br> wohi scene ha jb concert pay kisi uni ja rhy ho guard bs student card dekh kay allow kr de ga simple and stable (NACL bhi isi tarha ha stable and simple) but jb ap enter ho jye gay aur concert ground may enter honey say pehle ap ki detail checking hogi (Security group bhi isi tarha ha detailed and app-specific) 
•	SG: detailed, flexible, app-specific<br></br>
________________________________________<br></br>
# Interview-grade explanation (very strong answer)<br></br>
“NACLs don’t override Security Groups, but because traffic must pass both, a restrictive NACL effectively enforces security even if a Security Group is misconfigured. This allows DevOps teams to use NACLs as guardrails while Security Groups handle application-level access.”<br></br>
________________________________________<br></br>
# Final verdict on your thought process<br></br>
✅ Your intuition is right<br></br>
✅ Your example is valid<br></br>
🔧 Just replace the word “override” with “first line of enforcement”<br></br>

# DAY 6 (Route 53): (Aws uses port 53 for DNS that’s why its called route 53)
Route 53 in aws provides DNS as a service. Like the same way in EC2 aws provides compute as a service and in EKS aws provides kubernetes as a service. In the same way route 53 provides DNS as a service. DNS stands for Domain Name System. We are using DNS in our day to day daily life without knowing it. When we search for amazon.com or flipkart.com we actually use DNS.<br></br>
When we create a public and private subnet in a VPC , in private subnet we have our app and In public subnet we have load balancers. Our load balancer is getting the request and that request is then sends to our app in private subnet if load balancer is not present then request is directly send to the app.<br></br>
Whether it is application whether it is load balancer when we create these things on aws or on prem these things gets assigned with an ip address. But in real-life we don’t use the IP addresses we never access flipkart or amazon.com with server’s ip. So amazon.com and flipkart.com is actually the domain name on that server ip. Some one is responsible to convert the server ip into domain name and who did this? Answer is domain name service(DNS). So, inshort DNS service is the one that maps domain name with ip address. In real life scenario DNS resolves domain name to the load balancer IP address only. So, when you are accessing flipkart.com etc you are actually trying to resolve the load balancer IP address using the domain name.<br></br>
In VPC we have public and private subnet, in public subnet we have load balancers and in private subnet we have our app. First request goes to load balancer and then to our app that is present in private subnet. In real life scenario we usually use load balancer ip address but in real-life we don’t use ip address we actually use domain names due to 2 reasons: it is very difficult to remember the ip addresses like 10.20.25.1 for flipcart, 10.21.45.67 for amazon.com so we use the domain names like flipkart and amazon which is easy to remember and the second thing is kay ip address may be static or dynamic let suppose your ip address gets changes with the change of network so it is very difficult to remember the ip addresses that gets changed so every company uses domain name. 
DNS basically keeps a lot of records <br></br>
e.g: 10.20.22.1(serverip) aiabdullahproject.com(domain)<br></br>
Now what aws does? Aws provides DNS as a service. Now I might be thinking kay why I am doing that? I can setup my own dns but there are multiple things involved in this process like I make an application and I want my application to be accessible by the external world so what I can do? first I go to the godaddy and buy the domain abd.com if its not available then I search for another domain name like abd.org.com blaa blaa etc when I got the domain I need some hostimg solution like hostinger and then I have to maintained the dns all the time but in case of aws, aws said no problem don’t bother about all these things if you want to host your application on aws, on vpc  or somewhere else we will provide you with something called Route53<br></br>
Previously architecture aisa hota tha user amazon.com access karna chahta tha wo internet gateway kay through us ki req vpc may enter hoti ha aur agey loadbalancer us ko private subnet pay le kay jata ha but route53 kay aney say architecture thora sa change hua ha..ab scene ye ha kay internet gateway kay baad route53 ha aur phir loadbalancer ha ab hota aisa ha kay amazon.com ki request internet gateway say ho kay route53 pay jati ha.. route53 apney records may us ki dns dekhta ha aur then tries to resolve the DNS to the IP address of the load balancer and after this process is same as previously discussed.<br></br>
To configure Route53 we need to configure a lot of things.<br></br>
In aws there are few critical things for route53 that we need to configure first one is basically domain registration itself and the second is hosted zones.<br></br>
As a devops engineer you configure all the things and now you are about to live your application but the first thing that you need to do is buy a domain. AWS said no problem you can purchase/buy/register a domain from me as well but if you already purchased a domain from godaddy or from any other platforms then its still not a problem I can integrate this domain as well and for this you have to create a hosted zone and basically in this hosted zone all the DNS record of your app is present.<br></br>
So request goes to route53 after internet gateway and route53 check for DNS records in hosted zone if he found then he resolve the ip and forwards the request to the loadbalancer and so on.<br></br>
Route53 also supports healthcheck. Letsuppose there are 2 servers in same or different availability zones..Health check can check the health of webservers after ever 5-10 mins(the interval set by us) and if one webserver out of many is unhealthy then route53 don’t send the request to that webserver but if all are healthy then it sends the request to loadbalancer.<br></br>


# DAY 7 (Project):
We will create a project.. In this project we have a VPC and in that VPC we have a public subnet and private subnet.. in public subnet we have a nat gateway and loadbalancer and in private subnet we have a server..We use the two availability zones because if one availability zone gets destroy we still have our app running on second avalibility zone..The reason for using the NAT gateway is kay if our app wants to access some api from internet we mask the ip of server with the public ip of NAT because if some hacker might to hack the app he only gets the public ip of nat not the ip of app/server in private subnet. We use loadbalancer because request that is coming from internet is first going to loadbalancer and then loadbalancer further sends it to the app/server. The purpose of loadbalancer is kay if 100 requests are incoming then load balancer managing the load by sending 50 request to one server and other 50 requests to the other server or send the 80 requests to healthy server and 20 requests to unhealthy server. We also use autoscaling like in our case we use 2 availability zone so instead of creating 2 ec2 instances we use 2 replicas and if more and more requests are incoming then instances are increasing or decreasing automatically.(not cnfrm)<br></br>
# Bastion Host and Jump Server:
Our server/ec2 is in a private subnet so they don’t have a public IP and we cannot ssh into these instances directly and can’t create public ip address for it so what we can do?.. we can create a bastion host or jump host in public subnet and through that we can connect to our ec2 instance in private subnet. Flow is -> we first connect to bastion host and then from bastion host we connect to our ec2. With bastion we have a proper logging mechanism etc. <br></br>

# Q: What is Elastic IP address? <br></br>
Elastic ip address in aws is nothing but an ip address that will remain the same even if instance is deleted or terminated (not cnfrm), we can also say it as a static ip address. Let’s take an example, if we assign an elastic ip to an ec2 instance then if the ec2 instance goes down and come back the ip still remains the same. <br></br>
# 🌐 Public IP<br></br>
A public IP is an address given to a server so it can be reached from the internet.<br></br>
It is automatically assigned when you start a cloud server (like an EC2 instance).<br></br>
Problem:<br></br>
If you stop or restart the server, this IP can change.<br></br>
Think of it like a temporary phone number 📱.<br></br>
# 🔒 Elastic IP (EIP)<br></br>
An Elastic IP is a fixed (static) public IP provided by cloud services like AWS.<br></br>
It does not change, even if you stop or restart the server.<br></br>
You can move it from one server to another if something fails.<br></br>
Think of it like a permanent phone number ☎️.<br></br>

# AutoScaling Group:<br></br>
Autoscaling group in aws can’t be created directly we can use the launch template. So why you need the launch template? Because we can use this launch template across multiple autoscaling groups or this template acts as a reference like tomorrow if I want to understand kay how my autoscaling group behaving.. is my autoscaling group scaling one instance, 10 instance, 100 instance so we can use this launch template as a reference.easy wording may samjho like mainey 3 templates bna liye aur template1 10 instances launch/scale karta ha, isi tarha template2 100 instances so on so forth tou ab ager mujhe 100 instance scaling chahiye tou ma us kay sath template2 link kr du ga (not cnfrm) <br></br>

# IMP:
ab humney apney local pc say bastion host ko connect karna ha aur phir humney bastian say private subnet ko connect karna ha..<br></br>
local say bastian tk connect karney kay liye key-value pair jo laptop download kia ha use kr lein ge with the help of this command ssh -i login_aws.pem ubuntu@<bastianhost-serverip> aur hum bastian host may chaley gye but bastian say private subnet ko connect karney kay liye bhi tou humey key-value pair chahiye na wo key value pair hum bastian host pay kaisey le kr jyein gay? Us kay liye hum scp (Secure copy command use karein ge us say hoga ye kay local pay jo key-value pair download the wo bastian host pay bhi copy ho jye ga)<br></br>
Command: scp -I User/Downloads/Abdullah login-aws.pem User/Downloads/Abdullah login-aws.pem ubunutu@<bastian-Server-pi>:home/ubuntu<br></br>
is command say hoga ye kay hum bastian host pay connect kr kay jb ls karein gay tou udher bhi ye pari hogi.<br></br>
# Some imp thing about loadbalancer:<br></br>
Jb bhi load balancer use karein ge tou hum apni app ko load balabncer kay ip kay through access karein ge..ab load balancer traffic multiple instances/container pay bhej rha hoga aur haar instance ya container aik alaag port pay run hoga. let suppose is project may meray 2 instances hain aur load balancer nay traffic dono instances pay bhejni hai..tou instance 1 let suppose port 8001 pay run hoga aur instance 2 let suppose port 8002 pay run hoga..<br></br>

# THE FOLLOWING LINE I COPIED FROM SOMEONE'S COMMENT ON DAY-07 VIDEO OF PLAYLIST AWS ZERO TO HERO <br></br>
We can login to private hosts from bastion host with out copying pem file to bastion host. If you copy pem file to bastion host it is security breach as if attacker  can access to bastion host since it has public ip and with pem file in bastion he can access to private hosts as well<br></br>

# DAY 8 (Interview Questions): <br></br>
# Q1: You have been assigned to design a VPC architecture of a 2-tier application. The application needs to be highy available and scalable. How would you design the VPC architecture? <br></br>

# My answer: <br></br>
For high scalibilty I use Auto Scaling group because  it automatically scales up and down the instances according to the need, and for high availability I use multi region availability zones because if my app goes down in one zone its still accessible from other zone. I also use load balancer so that it sends requests to multiple instances not only on one instance for durability.<br></br>
#  Abhishek Answer: <br></br>
In this scenario, I would design a VPC architecture in the following way.<br></br>
I would create 2 subnets; public and private. The public subnet would contain the load balancers and be accessible from the internet. The private subnet would hold the application servers.<br></br>
I would distribute the subnets across multiple AZ for high availability. Additionally, I would configure autoscaling group for the application servers.<br></br>
# Q2: Your organization has a VPC with multiple subnets. You want to restrict outbound internet access for resource in on subnet, but allow outbound internet access for resource in another subnet. How would you achieve this?<br></br>
# My answer:<br></br>
Let's assume in VPC i have 1 AZ and in that AZ i have two subnets and in each subnet there are instances and for each subnet i have separate SG and NACL and in SG we don't have to set the outbound traffic (because SG’s are stateful) rule bydefault but in NACL we are supposed to set the outbound traffic rule (because NACL are stateless). So i allow the all traffic rule in a subnet that need the allow outbound internet access and deny the traffice for the subnet that don't allow outbound internet access.<br></br>

# Abishek answer:
There are multiple approaches like we can set rule at SG or at NACL level but most accurate approach is: To restrict outbound internet access for resources in one subnet, we can modify the route table associated with that subnet. In the route table, we can remove the default route (0.0.0.0/0) that points to an internet gateway. This would prevent resources in that subnet from accessing the internet. For the subnet where outbound internet access is required, we can keep the default route pointing to the internet gateway.<br></br>


# GPT perspective on my answer:
Short answer: your answer is partially correct, but it is not sufficient or recommended by itself.<br></br>
Why your NACL-based answer is not fully correct<br></br>
You suggested:<br></br>
•	Using separate subnets<br></br>
•	Allowing outbound traffic in NACL for one subnet<br></br>
•	Denying outbound traffic in NACL for the other subnet<br></br>
✅ What you got right<br></br>
•	NACLs are subnet-level → correct<br></br>
•	NACLs can allow/deny outbound traffic → correct<br></br>
•	Denying outbound rules will block traffic → correct<br></br>
So technically:<br></br>
Yes, denying outbound traffic in a NACL will stop internet access.<br></br>
________________________________________<br></br>
❌ Why this is not the correct architectural answer<br></br>
1️⃣ Internet access is determined by routing, not just firewalls<br></br>
For a resource to reach the internet, it needs:<br></br>
1.	A route to the internet (IGW or NAT)<br></br>
2.	Firewall rules that allow the traffic<br></br>
If a subnet has no route to the internet, traffic cannot leave, even if:<br></br>
•	Security Groups allow it<br></br>
•	NACLs allow it<br></br>
➡️ Route tables are the primary control mechanism<br></br>
________________________________________<br></br>
2️⃣ NACLs are stateless and coarse-grained<br></br>
Problems with using NACLs for this purpose:<br></br>
•	Stateless → return traffic must be explicitly allowed<br></br>
•	Hard to manage at scale<br></br>
•	Not designed to control connectivity architecture<br></br>
•	One mistake can break internal traffic as well<br></br>
AWS best practice:<br></br>
Use route tables to control reachability<br></br>
Use NACLs for additional security boundaries<br></br>
________________________________________<br></br>
3️⃣ Exam / interview expectation<br></br>
If this is:<br></br>
•	AWS exam<br></br>
•	Interview question<br></br>
•	Architecture design<br></br>
Then the expected answer is:<br></br>
Use separate route tables per subnet to control outbound internet access.<br></br>
Using only NACLs would be considered:<br></br>
•	❌ Incomplete<br></br>
•	❌ Not best practice<br></br>
•	❌ Not how AWS expects you to design VPC networking<br></br>

# 1️⃣ Stateful<br></br>
# Definition:<br></br>
A firewall or rule is stateful if it remembers the state of a connection.<br></br>
•	This means if an incoming request is allowed, the return traffic is automatically allowed — no need for explicit rules.<br></br>
# 🔹 AWS Example: Security Groups<br></br>
•	Security Groups are stateful.<br></br>
•	If you allow outbound traffic to the internet:<br></br>
o	The return inbound traffic is automatically allowed.<br></br>
•	If you allow inbound traffic from a subnet:<br></br>
o	The reply outbound traffic is automatically allowed.<br></br>
# Example:<br></br>
•	You allow outbound TCP port 80 (HTTP) from your instance to 0.0.0.0/0.<br></br>
•	When the web server responds back, you don’t need an inbound rule — the Security Group automatically allows the return traffic.<br></br>
✅ Key point: Stateful “remembers” the session.<br></br>
________________________________________<br></br>
# 2️⃣ Stateless<br></br>
# Definition:<br></br>
A firewall or rule is stateless if it does NOT remember the connection.<br></br>
•	You must explicitly allow both inbound and outbound traffic.<br></br>
🔹 AWS Example: Network ACLs<br></br>
•	Network ACLs are stateless.<br></br>
•	If you allow outbound traffic on port 80:<br></br>
o	You must also allow inbound return traffic (typically ephemeral ports 1024-65535) explicitly.<br></br>
•	Each packet is evaluated independently — no memory of previous packets.<br></br>
# Example:<br></br>
•	Outbound HTTP traffic allowed to 0.0.0.0/0 (port 80).<br></br>
•	Return traffic from the web server will be blocked unless there is an inbound rule allowing it.<br></br>
❌ Key point: Stateless “forgets” everything — you have to define rules both ways.<br></br>

# Q3: You have a VPC with a public subnet and a private subnet. Instances in the private subnet need to access the internet for software updates. How would you allow internet access for instances in the private subnet?

# Abhishek answer:
My answer is exactly same as abhishek answer. To allow internet access for instances in the private subnet, we can use a NAT Gateway or a NAT instance. <br></br>
We would place the NAT Gateway/instance in the public subnet and configure the private subnet route table to send outbound traffic to the NAT Gateway/instance. This way, instances in the private subnet can access the internet through the NAT Gateway/instance.<br></br>

# Q4: You have launched EC2 instances in your VPC, and you want them to communicate with each other using private IP addresses. What steps would you take to enable this communication?<br></br>
# Abhishek answer:<br></br>
 By default, instances within the same VPC can communicate with each other using private IP addresses. <br></br>
To ensure this communication, we need to make sure that the instances are launched in the same VPC and are placed in the same subnet or subnets that are connected through a peering connection or a VPC peering link. Additionally, we should check the security groups associated with the instances to ensure that the necessary inbound and outbound rules are configured to allow communication between them.<br></br>
# Same thing in my wording: <br></br>
If two instances are in same VPC and in same subnet that means they have same cidr block and have same subnet ip address range and if they have same subnet ip address range, they can easily communicate with each other but if they are in different subnet then we use VPC peering (In VPC peering one VPC can talk to another VPC with a link) basically we go to the route table and attach the endpoint of other vpc and similarly we will do the same in other vpc. just the route tables is update so one vpc can communicate with other vpc.<br></br>

# Q5: You want to implement strict network access control for your VPC resources. How would you achieve this?<br></br>

# Abhishek answer:<br></br>
My answer is exactly same as abhishek answer. To implement granular network access control for VPC resources, we can use Network Access Control Lists (ACLs). <br></br>
NACLs are stateless and operate at the subnet level. We can define inbound and outbound rules in the NACLs to allow or deny traffic based on source and destination IP addresses, ports, and protocols. By carefully configuring NACL rules, we can enforce fine-grained access control for traffic entering and leaving the subnets.<br></br>

# Q6: Your organization requires an isolated environment within the VPC for running sensitive workloads. How would you set up this isolated environment?

# Abhishek answer:<br></br>
To set up an isolated environment within the VPC, we can create a subnet with no internet gateway attached. <br></br>
This subnet, known as an "isolated subnet," will not have direct internet connectivity. We can place the sensitive workloads in this subnet, ensuring that they are protected from inbound and outbound internet traffic. <br></br>
However, if these workloads require outbound internet access, we can set up a NAT Gateway or NAT instance in a different subnet and configure the isolated subnet's route table to send outbound traffic through the NAT Gateway/instance.<br></br>

# Q7: Your application needs to access AWS services, such as S3 securely within your VPC. How would you achieve this?<br></br>

# Abhishek answer:<br></br>
To securely access AWS services within the VPC, we can use VPC endpoints. VPC endpoints allow instances in the VPC to communicate with AWS services privately, without requiring internet gateways or NAT gateways. <br></br>
We can create VPC endpoints for specific AWS services, such as S3 and DynamoDB, and associate them with the VPC. <br></br>
This enables secure and efficient communication between the instances in the VPC and the AWS services.<br></br>

# Q8: What is the difference between NACL and Security groups ? Explain with a use case ?<br></br>

# Abhishek answer:<br></br>
For example, I want to design a security architecture, I would use a combination of NACLs and security groups. At the subnet level, I would configure NACLs to enforce inbound and outbound traffic restrictions based on source and destination IP addresses, ports, and protocols. NACLs are stateless and can provide an additional layer of defense by filtering traffic at the subnet boundary.<br></br>
At the instance level, I would leverage security groups to control inbound and outbound traffic. Security groups are stateful and operate at the instance level. By carefully defining security group rules, I can allow or deny specific traffic to and from the instances based on the application's security requirements.<br></br>
By combining NACLs and security groups, I can achieve granular security controls at both the network and instance level, providing defense-in-depth for the sensitive application.<br></br>

# Q9: What is the difference between IAM users, groups, roles and policies ?<br></br>

# Abhishek answer:<br></br>
IAM User: An IAM user is an identity within AWS that represents an individual or application needing access to AWS resources. IAM users have permanent long-term credentials, such as a username and password, or access keys (Access Key ID and Secret Access Key). IAM users can be assigned directly to IAM policies or added to IAM groups for easier management of permissions.<br></br>
IAM Role: An IAM role is similar to an IAM user but is not associated with a specific individual. Instead, it is assumed by entities such as IAM users, applications, or services to obtain temporary security credentials. IAM roles are useful when you want to grant permissions to entities that are external to your AWS account or when you want to delegate access to AWS resources across accounts. IAM roles have policies attached to them that define the permissions granted when the role is assumed.<br></br>
IAM Group: An IAM group is a collection of IAM users. By organizing IAM users into groups, you can manage permissions collectively. IAM groups make it easier to assign permissions to multiple users simultaneously. Users within an IAM group inherit the permissions assigned to that group. For example, you can create a "Developers" group and assign appropriate policies to grant permissions required for developers across your organization.<br></br>
IAM Policy: An IAM policy is a document that defines permissions and access controls in AWS. IAM policies can be attached to IAM users, IAM roles, and IAM groups to define what actions can be performed on which AWS resources. IAM policies use JSON (JavaScript Object Notation) syntax to specify the permissions and can be created and managed independently of the users, roles, or groups. IAM policies consist of statements that include the actions allowed or denied, the resources on which the actions can be performed, and any additional conditions.<br></br>

#  Q10: You have a private subnet in your VPC that contains a number of instances that should not have direct internet access. However, you still need to be able to securely access these instances for administrative purposes. How would you set up a bastion host to facilitate this access?<br></br>

# Abhishek answer:<br></br>
To securely access the instances in the private subnet, you can set up a bastion host (also known as a jump host or jump box). The bastion host acts as a secure entry point to your private subnet. Here's how you can set up a bastion host:<br></br>
Create a new EC2 instance in a public subnet, which will serve as the bastion host. Ensure that this instance has a public IP address or is associated with an Elastic IP address for persistent access.<br></br>
Configure the security group for the bastion host to allow inbound SSH (or RDP for Windows) traffic from your IP address or a restricted range of trusted IP addresses. This limits access to the bastion host to authorized administrators only.<br></br>
Place the instances in the private subnet and configure their security groups to allow inbound SSH (or RDP) traffic from the bastion host security group.<br></br>
SSH (or RDP) into the bastion host using your private key or password. From the bastion host, you can then SSH (or RDP) into the instances in the private subnet using their private IP addresses.<br></br>

# DAY 9 S3 (Simple Storage Service):<br></br>
It is the very easy and simple service to learn in aws. It solves the very basic problem of storage that everyone co-relates. Let suppose we are using a phone or laptop and we ran out of storage then what we can do? We buy a harddisk pendrive of some 500GB or 1TB etc but organizations have a very large data, databases, data dumps, application logs, excel files, csv file and many other which can’t be store in some TB harddisk etc so they need some storage solution and as we discussed previously organizations are moving towards public cloud and how aws solved this issue.. Answer is aws s3 service.<br></br>
The major success behind this like why s3 become so popular lie’s in the single number (11 9’s) 99.99999999999<br></br>

Q: What is S3 and what are its characteristics?<br></br>
A: S3 is a simple storage service which has the following characteristics:<br></br>
Highly available, scalable, cost effective, secure and performance.<br></br>
It is a cloud storage service provided by aws.<br></br>
S3 allows you to store and retrieve any amount of data anywhere from the web.<br></br>

What you can store in these s3? Like You may say kay my laptop storage is full because i download many movies in it and my phone storage is full because I saved a lot of photos in it but what kind of files, data an organization have? And what kind of things are store in s3?<br></br>

In general, s3 doesn’t have any restriction you can store videos, photos, files, reports, excel sheets etc but as devops engineer you sometimes need to store application logs for some 30 days or sometimes organization needs to store some huge databases. Let’s take an example of flipkart.com. Fipkart have a huge database that contains user information like the information of users who uses flipkart for last 30 days and organization do backup of these databases/information as well...even if we took on single dump of this information or even do a backup of this information/databases it took almost 6-7TB. So it’s a big problem then amazon comes into a picture and said no problem as you move to a public cloud then this problem is solved by myself (my service of s3 is able to do so). S3 is the second service that aws introduced which clearly shows how much important this storage issue was at that time.<br></br>

Anything that you upload on S3 you can basically access that object using HTTP protocol. So let’s say you created a bucket and name of the bucket is demo-aj-january08 then we can access the content inside the bucket using the HTTP protocol and also add the api of the bucket before the bucket name. S3 is a globally accessible service means you can put your logs files and databases anywhere in the world and you can access it from anywhere in the world. Let say if you put a movie in s3 bucket and share its url then anyone in the world can access it.<br></br>

Anything that you upload on S3 you can basically access that object using HTTP protocol. So let’s say you created a bucket and name of the bucket is demo-aj-january08 then we can access the content inside the bucket using the HTTP protocol and also add the api of the bucket before the bucket name. S3 is a globally accessible service means you can put your logs files and databases anywhere in the world and you can access it from anywhere in the world. Let say if you put a movie in s3 bucket and share its url then anyone in the world can access it.<br></br>

Bucket in aws is very simple concept. We understand this with the following easy example;<br></br>
When we create ec2 in aws we basically get the virtual machine or compute instance. Similarly, if we go to the s3 service what we get from the s3 service? We get the s3 bucket and inside that bucket we can store the information that’s why we call it bucket and this bucket don’t have any restrictions like how much data you can store? What kind of data you can store? Technically you can store Tbs of data like 100 tBs with very less cost.<br></br>

As s3 bucket is globally accessible so you have to make a bucket with a unique name. The name not be unique wrt to your aws account. it should be unique wrt to all aws accounts across the world because s3 is a globally accessible service.. so the nomenclature that abhisek said to follow is: appname-featurename-environment-company domain (e.g; website-payments-prod-example.com)..<br></br>
Ab jo dropdown menu hota ha right top corner pay jidher say hum region select kartey hain like Stockholm, N.Virginia.. S3 kay case may udher global likha a rha ha aur create bucket waley interface may bucket name kay baad AWS region ka block ha us may humney region select karna ha ye kia scene ha? is concept ko samjho.. S3 buckets are scoped in a region like we create ec2 instance only where we put it in a region but only difference is contents in s3 is globally accessible..means s3 bucket ko ma kisi aik specific region may bnao ga but s3 bucket ka content globally accessible ha is liye hum isey globally accessible boltey hain..(not cnfrm)<br></br>

# Q: We said s3 is a a globally accessible service but we select a region while creating s3 bucket.. Whats the reason of this? explain in easy wording?<br></br>
Short answer<br></br>

S3 is a global service, but your data must live in one specific region.<br></br>

Easy explanation with an example 🌍<br></br>

Think of Amazon S3 like a global bank:<br></br>

The bank (S3 service) is available worldwide<br></br>

But when you open a locker (S3 bucket), you must choose one branch (region)<br></br>

Even though you can access your locker from anywhere, the locker physically exists in one branch only.<br></br>

Why AWS asks you to choose a region when creating a bucket?<br></br>

Because:<br></br>

1️⃣ Data has to be stored somewhere physically<br></br>

AWS has data centers in different regions (Mumbai, Virginia, London, etc.).<br></br>

When you select a region:<br></br>

Your bucket’s data is stored in that region’s data centers<br></br>

2️⃣ Performance (faster access)<br></br>

If your users or applications are in India:<br></br>

Choosing ap-south-1 (Mumbai) gives faster access<br></br>

Less distance = less delay (latency)<br></br>

3️⃣ Cost control 💰<br></br>

Data transfer within the same region is cheaper<br></br>

Cross-region data transfer can cost more<br></br>

4️⃣ Legal & compliance reasons 📜<br></br>

Some companies must keep data:<br></br>

In a specific country or region<br></br>

AWS enforces this by region-based buckets<br></br>

Why do we still call S3 a global service?<br></br>

Because:<br></br>

You don’t create S3 separately in each region<br></br>

The S3 service is managed globally by AWS<br></br>

You can access your bucket from anywhere in the world, even though it lives in one region<br></br>

One-line exam/interview answer 🧠<br></br>

Amazon S3 is a global service because it can be accessed from anywhere, but each bucket is created in a specific region to store data physically, improve performance, reduce cost, and meet compliance requirements.<br></br>

Let suppose you add some data in s3 bucket. Now if that data gets deleted from your local system like laptop or pc then still you have it in your s3. Everything in s3 is called as an object. Its either videos, photos, movies, db etc they all called as an object.
Now take a scenario kay let suppose your availability zone gets down in which you have your s3 and we already said that s3 is highly available and we have store data dumps and confidential data in it so what happens if s3 gets down. It’s a concerning issue if organization confidential data gets down. The answer lies in the number 99.99999999999. AWS claims that if you add 1 billion objects in s3 over a period of 100 years then there’s a chance kay only 1 object gets deleted this is how much s3 service is reliable. The reason behind this relability is kay in one region there are multiple availability zones and in each availability zones there are multiple data centers so aws replicates this bucket kay if one az gets down, its still available from other az as well.  <br></br>
# Advantages of s3:<br></br>
The following is the advantages of s3:<br></br>
Scalability and Durability<br></br>
Availability<br></br>
Security<br></br>
Cost Effective <br></br>
Performance<br></br> 
# Performance: <br></br> 
If you create s3 in a region nearby you then you can quickly access the content, download it and use it and quickly upload it and one more thing regarding performance is kay if you want to upload some file and that file is around 400TB or while upload you face some power cut issue or internet issue and upload takes some days  then what happens? AWS comes with a concept called multi-part upload  in this you divide the file to upload in chunks like you divide into multiple 100MB chunks.<br></br> 
Even in multi-part upload if there’s some mishap in uploading aws will retry that process and it will continue your upload thing.<br></br> 
# Durability:<br></br> 
(S3 is 99.99999999999) percent reliable and durable<br></br> 
# Scalability:<br></br> 
You can store alomost unlimited data in a single bucket. However, one object should not be more than 5Tb which is a very huge amount. If you want to upload file more than 5tb then you have to break your file.<br></br> 
# Tip:<br></br> 
Choose multi-part upload to upload an object if the size of an object is huge.<br></br> 
# Security:<br></br> 
Organizations can store their application logs and data dumps in s3 so they must ask you for the security. AWS focuses much more on security. Aws provide organization with a lot of security option like you can upload your data in s3 bucket with encrtypion there are two things encryption at rest and encryption at transit. Aws supports both. AWS also has ACLs(Access control lists, bucket policies like you can restrict who can access the objects, we can also lock the objects in buckets). We can also enable access logging to capture detailed records of requests made to your s3 bucket.<br></br> 
# Cost Effective<br></br> 
S3 bucket is very cheap but it also depends on the storage class that you are using. Read more about s3 storage classes from abgishek document of day 9 and from aws documentation.<br></br> 
very cheap s3 service is S3 Glacier Deep Archive.<br></br> 

# Abhishek concept of s3 versioning:<br></br> 
We can use multiple things in s3 buckets..Let suppose we add application log files on day1, next day I added the log file of same application and on the third day i added the logs of same application…Take an example of git for better understanding let suppose we have a code file, next day the code file got updated and third day the developer said the file..that was updated on yesterday was wrong I want my code of first day…so you simple revert and make that version available same things goes with  s3 bucket it also works on versioning but if versioning is disabled then it completely replaces or overrides the previous file and won’t keep track of any record or history but If versioning is enabled in s3 bucket then multiple versions of same thing is created. Learn gpt perspective for better underst<br></br> 

# Q: What is s3 bucket versioning concept? Explain this concept in easy wording with real-life examples.<br></br> 
Amazon S3 bucket versioning is a feature that keeps multiple versions of the same file in an S3 bucket instead of replacing or permanently deleting it.<br></br> 
Think of it as automatic “Save History” for files 📂<br></br> 
________________________________________<br></br> 
Simple definition<br></br> 
S3 Versioning = S3 remembers every change made to an object (file).<br></br> 
Whenever you:<br></br> 
•	Upload a new file with the same name<br></br> 
•	Modify a file<br></br> 
•	Delete a file<br></br> 
👉 S3 keeps the old version instead of losing it<br></br> 
________________________________________<br></br> 
Real-life example (very easy)<br></br> 
📝 Example 1: Google Docs / MS Word history<br></br> 
You write a document:<br></br> 
•	Version 1: Draft<br></br> 
•	Version 2: Added introduction<br></br> 
•	Version 3: Final copy<br></br> 
Even if you make a mistake, you can go back to any previous version.<br></br> 
➡️ S3 versioning works the same way<br></br> 
________________________________________<br></br> 
How it works in S3 (simple flow)<br></br> 
Case 1: Upload same file again<br></br> 
You upload:<br></br> 
resume.pdf<br></br> 
Then you upload another resume.pdf (updated one).<br></br> 
With versioning ON:<br></br> 
•	S3 stores both files<br></br> 
•	Each gets a unique version ID<br></br> 
resume.pdf (version 1)<br></br> 
resume.pdf (version 2)<br></br> 
Nothing is overwritten ❌<br></br> 
________________________________________<br></br> 
Case 2: Delete a file<br></br> 
You delete resume.pdf.<br></br> 
With versioning ON:<br></br> 
•	File is not actually deleted<br></br> 
•	S3 adds a delete marker<br></br> 
You can still restore the file later ✔️<br></br> 
________________________________________<br></br> 
Case 3: Accidentally changed data<br></br> 
You updated a file with wrong data.<br></br> 
With versioning:<br></br> 
•	Just rollback to the previous version<br></br> 
•	No data loss 👍<br></br> 
________________________________________<br></br> 
Real-life analogy: School notebook 📘<br></br> 
Imagine:<br></br> 
•	You write with pencil<br></br> 
•	Teacher asks you to erase something<br></br> 
•	You regret it later<br></br> 
❌ Without versioning → Content is gone<br></br> 
✔️ With versioning → You have photocopies of every page change<br></br> 
________________________________________<br></br> 
Why versioning is useful (important benefits)<br></br> 
✔️ Protects from accidental deletion<br></br> 
✔️ Protects from overwriting files<br></br> 
✔️ Helps in data recovery<br></br> 
✔️ Required for backup & compliance<br></br> 
✔️ Works with S3 replication & backups<br></br> 
________________________________________<br></br> 
Important points to remember<br></br> 
•	Versioning is set at bucket level<br></br> 
•	Once enabled, it cannot be disabled, only suspended<br></br> 
•	Each version costs storage money<br></br> 
•	Old versions stay until you delete them manually or via lifecycle rules<br></br> 
________________________________________<br></br> 
One-line summary<br></br> 
S3 bucket versioning keeps a history of all file changes so you can recover deleted or overwritten data anytime.<br></br> 

# Q: If versioning is disabled then what happened if i upload the same file? or same file with a little bit changes in it?
When S3 Versioning is DISABLED<br></br> 
Rule (very important):<br></br> 
S3 keeps only ONE copy of a file. No history.<br></br> 
________________________________________<br></br> 
Case 1: Upload the same file again (same name)<br></br> 
Example:<br></br> 
You upload:<br></br> 
report.pdf<br></br> 
Later, you upload another report.pdf (same file or updated one).<br></br> 
What happens?<br></br> 
•	The new file replaces the old file<br></br> 
•	The old file is permanently lost<br></br> 
•	❌ No backup<br></br> 
•	❌ No rollback<br></br> 
📌 S3 doesn’t care whether the content changed or not — filename is what matters<br></br> 
________________________________________<br></br> 
Case 2: Upload same file with small changes<br></br> 
Example:<br></br> 
•	Old file: salary.xlsx (January data)<br></br> 
•	New file: salary.xlsx (February data)<br></br> 
What happens?<br></br> 
•	S3 overwrites the old file<br></br> 
•	Only the latest version exists<br></br> 
•	You cannot recover January data<br></br> 
________________________________________<br></br> 
Case 3: Delete a file<br></br> 
Example:<br></br> 
You delete image.jpg.<br></br> 
What happens?<br></br> 
•	File is permanently deleted<br></br> 
•	❌ No delete marker<br></br> 
•	❌ No restore option<br></br> 
________________________________________<br></br> 
Simple comparison table<br></br> 
Action	Versioning OFF	Versioning ON<br></br> 
Upload same filename	Old file overwritten	New version created<br></br> 
Upload changed file	Old data lost	Old version preserved<br></br> 
Delete file	Permanently deleted	Delete marker added<br></br> 
Recover old data	❌ Impossible	✔️ Possible<br></br> 
________________________________________<br></br> 
Real-life example 🧠<br></br> 
Without versioning = Writing on a whiteboard<br></br> 
•	You erase old content<br></br> 
•	It’s gone forever<br></br> 
With versioning = Writing in a notebook<br></br> 
•	Old pages stay<br></br> 
•	You can go back anytime<br></br> 
________________________________________<br></br> 
One-line summary<br></br> 
When versioning is disabled, uploading a file with the same name simply replaces the old file — no history, no recovery.<br></br> 
# Tags in s3 buckets:<br></br> 
It is basically used for identifying. We have multiple s3 buckets across multiple accounts so we used tags if someone asks kay I want all the buckets that store the file for transaction project so at that point tags become useful.<br></br> 
# Object Locking:<br></br> 
Once we upload the object in bucket we lock it so no one can access it. Its for security reasons. We can also use the bucket locking concept if someone wants to override the bucket/object and we want to restrict it then we use bucket locking. Object locking doesn't applicable on the pre-existing objects..like mainey aik bucket may aik object rakha hua ha aur may us kay kuch time baad object locking wala feature enable karta hu tou hoga ye kay ab ma jb koi new bucket aur new object bnao ga us pay object locking apply ho gi..already existing object pay object locking work nhi karey ga<br></br> 
# Default Encryption:<br></br> 
S3 recently added the default encryption means now objects are bydefault encrypted.<br></br> 
# Access Logging:<br></br> 
Bydefault it is disabled, It is used so we can check who can access our bucket, what kind of actions they are performing and also we can restrict them as well.<br></br> 
# S3 Bucket Demo1 on Permission:<br></br> 
Let suppose you are working in an organization as a devops engineer and in that organization you create IAM users in which you set a policy kay all people in organization have full access to s3.. Now everyone in an organization have full access to s3 but there's a one bucket which contains very sensitive data and you want to restrict other people to access that bucket although you give all access in IAM policy but being a bucket owner you can restrict the access for that specific bucket by setting the permissions (in permissions you add some json which means you restrict all user except you to access the bucket). So, if you misconfigured the policy at IAM time you can still restrict the access by setting the bucket permissions. This is just one usecase you can work on multiple usecases like this. Try with object locking policy etc. DO this on weekend<br></br>
In order to host static website we need to do 3 things, first enable static website hosting option, then disable block all public access, add then bucket policy by allowing s3:GetObject and<br></br>
S3 is very cheap to host a static website as compared to other hosting platforms. <br></br>
If we use rich JavaScript like the javascript code in which apis are used then we use something called CORS which will be discussed in detail when we do Cloudfront or CDN <br></br>

# Object Lock in S3 bucket<br></br>
# 🧠 Simple definition (one line)<br></br>

S3 Object Lock prevents files from being deleted or changed for a fixed time — even by admins.<br></br>

# 🧩 Real-life example (best way to understand)<br></br>
🗄️ Bank locker example<br></br>

Imagine a bank locker:<br></br>

You put important documents inside<br></br>

You tell the bank:<br></br>

“Do NOT allow anyone to remove or change these documents for 5 years”<br></br>

Even:<br></br>

bank employees ❌<br></br>

branch manager ❌<br></br>

you ❌<br></br>

No one can touch it until 5 years pass<br></br>

➡️ That’s Object Lock.<br></br>

# 🧾 Another real example: Exam papers<br></br>

A university stores exam papers:<br></br>

Once uploaded, they must:<br></br>

not be changed<br></br>

not be deleted<br></br>

For 10 years (legal requirement)<br></br>

Object Lock ensures:<br></br>

no cheating<br></br>

no accidental deletion<br></br>

full compliance<br></br>

# 🧩 How Object Lock works in S3 (simple words)<br></br>

When Object Lock is ON:<br></br>

Files become write-once<br></br>

You cannot delete<br></br>

You cannot overwrite<br></br>

Only after time expires → file is normal again<br></br>

# 🔒 Two Object Lock modes (very important)<br></br>
# 1️⃣ Governance Mode (soft lock)<br></br>

👨‍💼 Example:<br></br>

Company rule: “Keep logs for 1 year”<br></br>

Admins can override with special permission<br></br>

✔ Protects from mistakes<br></br>
❌ Can be overridden by high-level admin<br></br>

# 2️⃣ Compliance Mode (hard lock 🔥)<br></br>

🏛️ Example:<br></br>

Legal / government records<br></br>

Even root user CANNOT delete<br></br>

✔ Strongest protection<br></br>
✔ Meets legal compliance<br></br>
❌ Cannot be bypassed<br></br>

⏱️ Retention period<br></br>

You must set:<br></br>

1 day<br></br>

1 year<br></br>

10 years<br></br>

or a specific date<br></br>

Example:<br></br>

“Lock this file until 1 Jan 2030”<br></br>

# 2️⃣ Important Point Regarding Object Lock<br></br>
Object Lock can ONLY be enabled when creating a new bucket<br></br>

You cannot enable it on an existing bucket<br></br>

Versioning is required (AWS enables it automatically)<br></br>
Once Amazon S3 Object Lock is enabled, you can't disable Object Lock or suspend Versioning for the bucket.<br></br>

# DAY 10 AWS CLI<br></br>
Till now from Day 0 to Day 9 we used AWS UI. What this mean? means when we want to create VPC or EC2 instance or anything else we simply go to aws console and login to our account and create the desired things but let suppose one day when i enter in my office and logged in to my system i saw that my jira is filled with multiple tickets like create 10 EC2 instances for team1, 15 VPCs with desired configuration for team 2 and 500 s3 buckets with desired configuration for team 3. So when i maunally create all these things with UI it takes a lot of time..my day end but work doesn't complete so inshort AWS UI is not automation friendly..Being a devops engineer our primary responsibiltity is infrastructure management/automation but when we do with UI it takes a lot of time which means its not a automation friendly so what's the solution for this problem? Solution for this problem is AWS API (Application Programming Interface). AWS API is automation friendly and with this we can programmatically create delete and manage our aws resources. Let suppose we are assigned with a task to create 50 EC2 instances so instead of doing it manually via a UI we simply write a shellscript or any script and invoke that api in the script through which we can create, manage and delete the resources programmatically in a quick fashion. We also add the necessary credentials for login in our script as well (not cnfrm).<br></br> 
In order to use aws api, there are bunch of tools in market but most common tools are aws cli, cloudformation, terrafoam, aws cdk (cloud/code development kit)...terrafoam, cdk and cloudformation are also called as Iac. We use these tools for infrastructure automation on aws. <br></br>
In this section we discuss about awscli. AWS CLI is a python-based utility or simply we can say it is a python program designed by aws engineers itself and aws itself supports it. In order to manage resources on aws we use aws cli and add some parameter and variables to it like initially we add some credentials(username & password) to authenticate to aws and then we add sone parameter like bucket versionion or other to create s3 bucket on aws or anyother resource as well.<br></br>
There are two ways to access any application like one with UI and other with API. Here we take an example of aws. We can access aws through UI or through API. If aws expose its api then we can manage or create resources like this way we just add the following line in our script/code along with necessary parameters.<br></br>
POST api.aws.com/s3/create <br></br>
If we are python or anyother developer we use this api in our code using request model or any other model and also add some parameters in code like bucket versioning or bucket name then our resource is created on aws<br></br>
Inshort, scene ye hota ha kay jb apney api kay through resource creation, deletion, ya management karwani hoti ha tou jo app owner hota ha wo kehta ha ye meri api ha is ko jo bhi HTTP request ha POST ya GET ki us kay sath use kro aur jo bhi parameters wagera denay hain sath wo apney program may add kr do aur phir tumhara resource create ho jye ga..(not cnfrm)
Now you might think kay manage resources via api is complex you first understand how to use api in code and then understand how to use HTTP method and many other things but you are wrong... manage resources via api or prgrammatically is not difficult because AWSCLI, Terrafoam and CFT(Cloud Formation Template) provides an abstraction over this. What this mean? It means AWScli, terrafoam and CFT said, ohh devops engineer no need to worry.. you don't have to do any programming we can do all this stuff for you just have to use it and then devops engineer said how i can use this? then they said lets assume aws cli said i creation a python application or python program for you..you just need to install that program and run it using the following way [./aws <rersources-that-you-want-to-create> <parameter for that resource>] e.g: you want to create s3 bucket with name mys3 so what you can do? you simple do [./aws s3 mys3] now this command convert your request into an api call and that api call is send to an aws and in result you will get the s3 bucket with name mys3. All you need to install program/application and read/understand the awscli docs to get a better understanding kay how you create different resources and how you can pass the parameters <br></br>  
inshort, AWS CLI acts as a layer between User and API. User<->CLI<->API <br></br>
As we said AWSCLI, Terrafoam and CFT are providing the same purpose like infra management via api (not cnfrm). If aws cli provides the same purpose then why there's a need for the terafoam and cft? AWS cli is good for the quick usecase like your manager comes and said Abdullah tell me the total number of s3 buckets that we created..so i quickly go to the terminal and write this command [./aws s3 ls] and all my s3 buckets are listed (The same thing if i do with ui takes a time like first i go to the console, enter my credentials and go to s3..but with api i quickly see it with just one command) but for the large infrastructure where we have to manage many aws resources or where multiple stacks are stack over each other then we have to use terrafoam, and cft like if the same manager come and said abdullah make a vpc and 2 ec2 instances then its very difficult and time taking to make make it with cli so that's why cli is only good for quick usecases...<br></br>
Terrafoam and cft provide api as a code as well for code review.. this thing is out of context for today's lecture we will discuss it later. <br></br>
Inshort aws cli is good for quick usecase but for large infrastructure management/creation we have to use terrafoam and cft etc <br></br>
Inorder to install aws cli, you must need to install python before installation of aws cli bcz it is a python utility (not cnfrm)<br></br>
Now i setup/install aws cli on my system but ab aws cli ko kaisey pta chaley ga kay us nay kis aws account say connect hona ha. For this we wrire a command [aws configure] and then we are asking for few things like aws access key, aws secret key, default region, and output format...you may consider aws access key and security key as a username and password...why we need access key? in order to use/access APIs we need either API tokens or access keys so that's why here we use access keys and it is not recommended to use aws cli or use api as a root user..always login from iam user to use aws cli or manage resources via api...<br></br>
From whhere we get access keys, security keys? click on account id then go to security section and then create access keys and security keys <br></br>

# DAY 11 Iac With CFT (Must refer AWS official documentation on CFT...in documentation give more focus on template reference part)<br></br>
Cloud Formation Templates are templates used for cloud formation for aws i.e managing, creating, deleting resources on aws. There are multiple tools that does the same thing as well..as we discussed before aws cli.. then what's the difference between aws cli and cft? answer is cft follows the principle of iac but aws cli doesnot follow the principle of iac.. Iac stands for (Infrastructure as code) like you do coding to make and mange the infrastructe on cloud..Aws cli is also good for quick usecases and we also write commands in aws cli to make and manage infra but aws cli does not follow the principles of iac that makes cft a powerful tool to manage infra on cloud.<br></br>
# Principles of Iac <br></br>
Let suppose you create some Iac tool. The principle said that tool act as a middleman between one or multiple cloud providers. Like if we use cft then it only supports aws and act as middleman between user and only one cloudprovider(aws) in the same way azure resource manager also act as a middleman between user and single cloudprovider but in case of terrafoam which is also an iac tool. It acts as a middle man between user and multiple cloud providers.. so it all depends on the implementation of the tool. user <-> iac tool <-> cloudprovider. <br></br>
Q: How all this process works?<br></br>
User submits a template which is a json or yaml file with some decelration and version and the iac tool then convert this yaml and json file into the language that is understand by cloud providers and cloud providers usually understand API call because cloud providers are also an application(aws/azure).. so, iac tool converts yaml and json file into api call.<br></br>
Now we discuss other principles of iac.. other principles are versioning and decleration.. Versioning is just like git like you store your template somewhere at git repo or any s3 bucket and you can easily go to previous 10 days version... Now we discuss about declerative..we use one line for declarative "What you see is what you have" means whatever your write in template is available on aws..by just looking at the tempalte you came to know that what resources are present on aws (not cnfrm)<br></br>
Q: if interviewer asked kay when to use aws cli and when to use cft ? Ans is when we need short or quick actions like list of s3 buckets then we use aws cli and if we want to create and manage resources then we go for aws cft..<br></br>
# Format of CFT <br></br>
CFT supports both yaml and json format but if you ask abhishek kay which format to use he said yaml if you are new to cft because we can add comments in yaml but we don't add comments in json..also yaml works on proper indention and easy to understand but json works on bracket and difficult to understand <br></br>
# Features of CFT <br></br>
The main feature of CFT is infrastructure creation but it have other features as well like Drift Defection.. What is drift detection? Let suppose you create EC2 and s3 using cft but next day your teammate visits aws ui console and he unintentionally change some settings like he disable the bucket versioining but previously when we create s3 with cft at that time bucket versioning is enable. so, now you are unable to keep different versions and when you see this issue and visit cft then there's an option called drift detection when you click on this it backtrace and let you know who changes the setting..so, you can easily identify and adjust the permissions of that person accordingly..<br></br>
Now we understand that kay we have to write yaml files which is our cloud formation template but we write this on our local system then how we can move these templates to cloud? When we go to cft service on aws then there's an option called stacks..when we go to stacks and click an option named "create stack" then we actually move these yaml templates from our local system to aws <br></br> 
The mandatory thing in cft yaml file is resources section...Without resources section we are unable to make cft.. rest of the other things are optional..<br></br> 
In yaml file following things are present..version,description,metadata,parameters,rules,mapping,conditions,resources(mandotry thing),output <br></br>
AWS offical documentation on Cloud Formation Template is recommended <br></br>

# What is AWS CloudFormation (CFT)?<br></br>

AWS CloudFormation is a service that helps you create AWS resources automatically using a template file.<br></br>

👉 Instead of clicking in the AWS console again and again,<br></br>
👉 you write everything once in a template,<br></br>
👉 AWS reads it and creates resources for you.<br></br>

Think of it as:<br></br>

“Infrastructure as Code”<br></br>

That means:<br></br>

Your servers<br></br>

Databases<br></br>

Networks<br></br>
are written as code (YAML or JSON)<br></br>

# What is a CloudFormation Template?<br></br>

A CloudFormation Template is a text file written in:<br></br>

YAML (recommended & easy)<br></br>

or JSON<br></br>

This file tells AWS:<br></br>

What resources to create<br></br>

How they should be connected<br></br>

What values to use<br></br>

# Basic Structure of a CloudFormation Template<br></br>

A CloudFormation template has sections.<br></br>

Not all sections are mandatory, but these are the most common:<br></br>

AWSTemplateFormatVersion<br></br>
Description<br></br>
Parameters<br></br>
Mappings<br></br>
Conditions<br></br>
Resources<br></br>
Outputs<br></br>

We will explain each one clearly 👇<br></br>

#  1️⃣ AWSTemplateFormatVersion<br></br>
What it is:<br></br>

Tells AWS which version of CloudFormation template you are using<br></br>

Is it mandatory?<br></br>

❌ No, but recommended<br></br>

# Example:<br></br>
AWSTemplateFormatVersion: '2010-09-09'<br></br>


👉 AWS currently uses this date format.<br></br>

# 2️⃣ Description<br></br>
What it is:<br></br>

A simple text explanation of what your template does<br></br>

# Rules:<br></br>

Must be one line<br></br>

Cannot use line breaks<br></br>

# Example:<br></br>
Description: This template creates an EC2 instance with a security group<br></br>

# 3️⃣ Parameters<br></br>
What are Parameters?<br></br>

Parameters let you ask the user for input.<br></br>

Instead of hardcoding values, you can ask:<br></br>

Instance type?<br></br>

Key pair name?<br></br>

Environment (dev/prod)?<br></br>

Why use Parameters?<br></br>

✔ Reusable templates<br></br>
✔ Flexible<br></br>
✔ Easy to change values<br></br>

# Example Parameter:<br></br>
Parameters:<br></br>
  InstanceType:<br></br>
    Type: String<br></br>
    Default: t2.micro<br></br>
    Description: EC2 instance type<br></br>

# Explanation:<br></br>

InstanceType → parameter name<br></br>

Type: String → value must be text<br></br>

Default → value used if user doesn’t give one<br></br>

Description → help text<br></br>

# Common Parameter Types:<br></br>
Type	Meaning<br></br>
String	Text value<br></br>
Number	Numeric value<br></br>
AWS::EC2::KeyPair::KeyName	EC2 key pair<br></br>
AWS::EC2::VPC::Id	VPC ID<br></br>
CommaDelimitedList	List of values<br></br>
# 4️⃣ Mappings<br></br>
What are Mappings?<br></br>

Mappings are fixed values based on conditions like region.<br></br>

# Example:<br></br>

AMI ID for us-east-1<br></br>

Different AMI for ap-south-1<br></br>

User cannot change mapping values.<br></br>
Example:<br></br>
Mappings:<br></br>
  RegionMap:<br></br>
    us-east-1:<br></br>
      AMI: ami-0abcdef123<br></br>
    ap-south-1:<br></br>
      AMI: ami-0123456789<br></br>

How to use it:<br></br>
ImageId: !FindInMap [RegionMap, !Ref AWS::Region, AMI]<br></br>


👉 AWS finds the correct AMI based on region.<br></br>

# 5️⃣ Conditions<br></br>
What are Conditions?<br></br>

Conditions let you create resources only if a condition is true.<br></br>

# Example:<br></br>

Create resource only in prod<br></br>

Enable backup only if user says “yes”<br></br>

# Example:<br></br>
Parameters:<br></br>
  Environment:<br></br>
    Type: String<br></br>
    Default: dev<br></br>

# Conditions:<br></br>
  IsProd: !Equals [!Ref Environment, prod]<br></br>

Use Condition in a resource:<br></br>
Condition: IsProd<br></br>

# 6️⃣ Resources (MOST IMPORTANT)<br></br>
What is Resources?<br></br>

This section is where you actually create AWS resources.<br></br>

👉 Without this section, nothing is created.<br></br>

# General Format:<br></br>
Resources:<br></br>
  LogicalName:<br></br>
    Type: AWS::Service::Resource<br></br>
    Properties:<br></br>
      PropertyName: value<br></br>

# Example: Create EC2 Instance<br></br>
Resources:<br></br>
  MyEC2Instance: //This is just a logical name you can write anything here<br></br>
    Type: AWS::EC2::Instance<br></br>
    Properties:<br></br>
      InstanceType: !Ref InstanceType<br></br>
      ImageId: ami-0abcdef123<br></br>
      KeyName: my-key<br></br>

# Explanation:<br></br>

MyEC2Instance → logical name (used inside template)<br></br>

Type → resource type from AWS<br></br>

Properties → settings of the resource<br></br>

# Common Resource Types:<br></br>
Resource	Type<br></br>
EC2	AWS::EC2::Instance<br></br>
S3	AWS::S3::Bucket<br></br>
IAM Role	AWS::IAM::Role<br></br>
Security Group	AWS::EC2::SecurityGroup<br></br>
RDS	AWS::RDS::DBInstance<br></br>
# 7️⃣ Outputs<br></br>
What are Outputs?<br></br>

Outputs show useful values after stack creation.<br></br>

# Example:<br></br>

EC2 Public IP<br></br>

Load Balancer DNS name<br></br>

S3 bucket name<br></br>

# Example:<br></br>
Outputs:<br></br>
  InstanceId:<br></br>
    Description: EC2 Instance ID<br></br>
    Value: !Ref MyEC2Instance<br></br>

# Important CloudFormation Functions (Easy)<br></br>
# 🔹 !Ref<br></br>

Gets value of:<br></br>

Parameter<br></br>

Resource ID<br></br>

InstanceType: !Ref InstanceType<br></br>

# 🔹 !GetAtt<br></br>

Gets attribute of a resource<br></br>

!GetAtt MyEC2Instance.PublicIp<br></br>

# 🔹 !Sub<br></br>

Used for string substitution<br></br>

!Sub "My instance is in ${AWS::Region}"<br></br>

# Full Simple CloudFormation Template Example<br></br>
AWSTemplateFormatVersion: '2010-09-09'<br></br>
Description: Simple EC2 creation using CloudFormation<br></br>

Parameters:<br></br>
  InstanceType:<br></br>
    Type: String<br></br>
    Default: t2.micro<br></br>

Resources:<br></br>
  MyEC2:<br></br>
    Type: AWS::EC2::Instance<br></br>
    Properties:<br></br>
      InstanceType: !Ref InstanceType<br></br>
      ImageId: ami-0abcdef123<br></br>

Outputs:<br></br>
  EC2Id:<br></br>
    Value: !Ref MyEC2<br></br>

# How CloudFormation Works (Flow)<br></br>

1️⃣ Write template (YAML/JSON)<br></br>
2️⃣ Upload to CloudFormation<br></br>
3️⃣ Create Stack<br></br>
4️⃣ AWS creates resources<br></br>
5️⃣ Stack manages everything<br></br>

# Benefits of CloudFormation (From AWS Docs)<br></br>

✔ Infrastructure as Code<br></br>
✔ Version control<br></br>
✔ Easy rollback<br></br>
✔ Automation<br></br>
✔ Repeatable & safe deployments<br></br>

# Official AWS Documentation Reference (Recommended)<br></br>

You can search these in AWS Docs:<br></br>

CloudFormation Template Anatomy<br></br>

AWS Resource and Property Types Reference<br></br>

Intrinsic Functions<br></br>

(These are exact AWS documentation topics)<br></br>

I have some confusions but they all are clear now after reading the following context:<br></br>

# First: What does ! mean again?<br></br>

👉 ! means “call a CloudFormation function”<br></br>
It does NOT mean NOT / opposite.<br></br>

So:<br></br>

!Ref → call Ref function<br></br>

!GetAtt → call GetAtt function<br></br>

!Sub → call Sub function<br></br>

# 1️⃣ !Ref — “Give me the value”<br></br>
# Real-life example 🧠<br></br>

You ask your friend:<br></br>

“What is your name?”<br></br>

Friend replies:<br></br>

“Rahul”<br></br>

You refer to your friend → you get his value (name).<br></br>

That’s exactly what !Ref does.<br></br>

# In simple words<br></br>

!Ref means: “Give me the value of this thing”<br></br>

That “thing” can be:<br></br>

a Parameter<br></br>

a Resource<br></br>

# Example 1: !Ref with Parameter<br></br>
Parameters:<br></br>
  InstanceType:<br></br>
    Type: String<br></br>
    Default: t2.micro<br></br>


Now use it:<br></br>

InstanceType: !Ref InstanceType<br></br>

# Meaning in English:<br></br>

“Use the value that the user gave for InstanceType”<br></br>

If user selected:<br></br>

t2.small → EC2 becomes t2.small<br></br>

# Example 2: !Ref with Resource<br></br>
Resources:<br></br>
  MyBucket:<br></br>
    Type: AWS::S3::Bucket<br></br>

Value: !Ref MyBucket<br></br>

# Meaning:<br></br>

“Give me the bucket name”<br></br>

# Memory trick 🧠<br></br>

🟢 !Ref = What is its value?<br></br>

# 2️⃣ !GetAtt — “Give me a specific detail”<br></br>
# Real-life example 🧠<br></br>

You ask your friend:<br></br>

“What is your phone number?”<br></br>

You already know the person,<br></br>
but now you want one specific detail.<br></br>

# In simple words<br></br>

!GetAtt means: “Get a specific attribute of a resource”<br></br>

# Example: EC2 public IP<br></br>
Resources:<br></br>
  MyEC2:<br></br>
    Type: AWS::EC2::Instance<br></br>

Value: !GetAtt MyEC2.PublicIp<br></br>

# Meaning in English:<br></br>

“Give me the public IP address of MyEC2”<br></br>

# Why not !Ref here?<br></br>

Because:<br></br>

!Ref gives main ID<br></br>

!GetAtt gives extra details<br></br>

# Common attributes:<br></br>
Resource	Attribute<br></br>
EC2	PublicIp, PrivateIp<br></br>
ALB	DNSName<br></br>
IAM Role	Arn<br></br>
S3	Arn<br></br>
# Memory trick 🧠<br></br>

🔵 !GetAtt = Tell me one property<br></br>

# 3️⃣ !Sub — “Replace values inside text”<br></br>
# Real-life example 🧠<br></br>

You write a message:<br></br>

“Hello NAME, welcome to CITY”<br></br>

Later you replace:<br></br>

NAME → Rahul<br></br>

CITY → Delhi<br></br>

# Final message:<br></br>

“Hello Rahul, welcome to Delhi”<br></br>

That is exactly !Sub.<br></br>

# In simple words<br></br>

!Sub means: Replace variables inside a string<br></br>

# Example:<br></br>
!Sub "My instance is running in ${AWS::Region}"<br></br>

# Meaning:<br></br>

Replace ${AWS::Region} with actual region name<br></br>

# Output:<br></br>

My instance is running in us-east-1<br></br>

# Using !Sub with your own resources<br></br>
!Sub "EC2 public IP is ${MyEC2.PublicIp}"<br></br>


AWS understands:<br></br>

MyEC2.PublicIp → GetAtt automatically<br></br>

# Why !Sub is useful?<br></br>

Without !Sub, text would be static<br></br>
With !Sub, text becomes dynamic<br></br>

# Memory trick 🧠<br></br>

🟣 !Sub = Fill the blanks<br></br>

# 🔥 All three together (Very common)<br></br>
Outputs:<br></br>
  Message:<br></br>
    Value: !Sub "Instance ${MyEC2} is of type ${InstanceType}"<br></br>

# What happens:<br></br>

${MyEC2} → Ref<br></br>

${InstanceType} → Ref<br></br>

Everything replaced automatically<br></br>

# 🧾 Comparison table (SUPER IMPORTANT)<br></br>
Function	Meaning	Think like<br></br>
!Ref	Get value	“What is it?”<br></br>
!GetAtt	Get detail	“Tell me more”<br></br>
!Sub	Replace text	“Fill blanks”<br></br>
# One-line interview answers 🎯<br></br>

!Ref: Returns the value of a parameter or resource<br></br>

!GetAtt: Returns a specific attribute of a resource<br></br>

!Sub: Substitutes variables in a string<br></br>

# Final easy memory sentence 🧠<br></br>

Ref asks WHAT, GetAtt asks WHICH DETAIL, Sub fills TEXT<br></br>

# 1️⃣ MAPPINGS (Think of it like a DICTIONARY / LOOKUP TABLE)<br></br>
# Real-life example first 🧠<br></br>

Imagine this school uniform rule:<br></br>

City	Uniform Color<br></br>
Delhi	Blue<br></br>
Mumbai	White<br></br>
Chennai	Yellow<br></br>

👉 If a student is in Delhi, uniform = Blue<br></br>
👉 If in Mumbai, uniform = White<br></br>

❗ Student cannot choose the color<br></br>
❗ It is fixed by school rules<br></br>

This table is exactly what Mappings are.<br></br>

# Now in CloudFormation terms ☁️<br></br>
What is a Mapping?<br></br>

A Mapping is a fixed table of values<br></br>
CloudFormation looks up a value based on something else (like region).<br></br>

You define values once, and AWS picks the right one automatically.<br></br>

# Why do we need Mappings?<br></br>

Because some things change by region, for example:<br></br>

AMI ID (Amazon Machine Image)<br></br>

Availability Zone names<br></br>

Region-specific settings<br></br>

But your template should remain same.<br></br>

# Simple AWS Example (AMI per region)<br></br>
Real problem:<br></br>

AMI in us-east-1 is different<br></br>

AMI in ap-south-1 is different<br></br>

You don’t want separate templates for each region.<br></br>

# Mapping Example (Very Simple)<br></br>
Mappings:<br></br>
  RegionMap:<br></br>
    us-east-1:<br></br>
      AMI: ami-11111111<br></br>
    ap-south-1:<br></br>
      AMI: ami-22222222<br></br>

# How to read this in plain English:<br></br>

“If region is us-east-1 → use ami-11111111<br></br>
If region is ap-south-1 → use ami-22222222”<br></br>

# How AWS uses the Mapping<br></br>
ImageId: !FindInMap [RegionMap, !Ref AWS::Region, AMI]<br></br>

# Meaning (human language):<br></br>

Check current AWS region<br></br>

Go to RegionMap<br></br>

Find that region<br></br>

Pick the AMI value<br></br>

# Mapping = FIXED RULES 📌<br></br>
Feature	Mapping<br></br>
User input?	❌ No<br></br>
Change at runtime?	❌ No<br></br>
Best for	Region-based values<br></br>
Like	Dictionary / Table<br></br>

# 2️⃣ CONDITIONS (Think of YES / NO decisions)<br></br>
# Real-life example first 🧠<br></br>

Imagine this rule:<br></br>

“If it is raining, take an umbrella.”<br></br>

Raining? → ✅ Umbrella<br></br>

Not raining? → ❌ No umbrella<br></br>

This is Condition logic.<br></br>

# Another real-life example (Even clearer)<br></br>
Office rule:<br></br>

“If employee is Manager, give Company Car”<br></br>

Role	Company Car<br></br>
Manager	Yes<br></br>
Employee	No<br></br>

👉 Decision is based on a condition<br></br>

# Now in CloudFormation ☁️<br></br>
What is a Condition?<br></br>

A Condition decides whether:<br></br>

A resource is created<br></br>

A property is applied<br></br>

It always results in:<br></br>
✔ TRUE<br></br>
❌ FALSE<br></br>

# Simple AWS Example (Environment based)<br></br>
User chooses environment:<br></br>

dev<br></br>

prod<br></br>

# Step 1: Parameter<br></br>
Parameters:<br></br>
  Environment:<br></br>
    Type: String<br></br>
    Default: dev<br></br>


User chooses dev or prod<br></br>

# Step 2: Condition<br></br>
Conditions:<br></br>
  IsProd: !Equals [!Ref Environment, prod]<br></br>

# Meaning in English:<br></br>

“If Environment equals prod, then IsProd = TRUE<br></br>
Otherwise IsProd = FALSE”<br></br>

# Step 3: Use condition in resource<br></br>
Resources:<br></br>
  BackupBucket:<br></br>
    Type: AWS::S3::Bucket<br></br>
    Condition: IsProd<br></br>


# More about CFT:
Let suppose we create s3 bucket with cft.. AWS creates a bydefault bucket itself where it stores all the templates for us that we write.. <br></br>
I create an s3 bucket via cft and then i go to ui and delete the entire bucket when i go to drift detection i saw a status drifted but i am unable to see any details because i deleted the entire bucket..but when i make a bucket with cft and enabled versioning and then i go to ui and disable the versioning and after this when i saw the status.. it showed me drifted and when i saw the details.. it give me the detail like what changings happened..<br></br>

# Q: What are stacks in CFT?<br></br>
🔹 What does a stack contain?<br></br>
A stack can include resources like:<br></br>
EC2 instances<br></br>
S3 buckets<br></br>
IAM roles<br></br>
VPCs, subnets<br></br>
Load balancers<br></br>
RDS databases<br></br>
All of these are defined in a CloudFormation template (YAML or JSON), and when you deploy it, AWS creates a stack.<br></br>
# Example <br></br>
If your template defines:<br></br>
1 VPC<br></br>
2 EC2 instances<br></br>
1 Load Balancer<br></br>
When you deploy it:<br></br>
AWS creates one stack<br></br>
That stack contains all 4 resources<br></br>
You manage them as one unit<br></br>

# Additional Things regarding CFT:
Till now we write yaml file for cft using documentation and template desginer in aws ui. Let suppose my manager gives me a very lengthy task then its very time taking kay first i go to ui then go to temnplate designer and create a template.. So, in order to save time and do work efficiently we use two plugins which make our life easy..First one is YAML by Redhat and second one is AWS toolkit.. AWS toolkit is very helpful not only in writing CloudFormation Template but in other things as well. We will discuss its detail later in this documentation<br></br> 

# CFT to create an EC2 Instance<br></br> 
AWSTemplateFormatVersion: "2010-09-09"<br></br> 
Description: "My First EC2 Instance"<br></br> 
Parameters:<br></br> 
  InstanceType:<br></br> 
    Description: "EC2 Instance Type"<br></br> 
    Type: String  <br></br> 
    Default: t2.micro<br></br> 
    AllowedValues: <br></br> 
      - t2.micro<br></br> 
      - t2.small<br></br> 
      - t2.medium<br></br> 
    ConstraintDescription: "must be a valid EC2 instance type."<br></br> 
  KeyName:<br></br> 
    Description: "Name of an existing EC2 KeyPair to enable SSH access to the instance"<br></br> 
    Type: AWS::EC2::KeyPair::KeyName<br></br> 
Resources:<br></br> 
  MyEC2Instance:<br></br> 
    Type: AWS::EC2::Instance<br></br> 
    Properties:<br></br> 
      ImageId: ami-0b6c6ebed2801a5cb<br></br> 
      InstanceType: !Ref InstanceType<br></br> 
      KeyName: !Ref KeyName<br></br> 
      SecurityGroupIds:<br></br> 
        - !Ref InstanceSecurityGroup<br></br> 
  InstanceSecurityGroup:<br></br> 
    Type: AWS::EC2::SecurityGroup<br></br> 
    Properties:<br></br> 
      GroupDescription: "Enable SSH access via port 22"<br></br> 
      SecurityGroupIngress:<br></br> 
        - IpProtocol: tcp<br></br> 
          FromPort: 22<br></br> 
          ToPort: 22<br></br> 
          CidrIp: 0.0.0.0/0<br></br> 
Outputs:<br></br> 
  InstanceId:<br></br> 
    Description: "The Instance ID of the newly created EC2 instance"<br></br> 
    Value: !Ref MyEC2Instance<br></br> 
  InstanceType:<br></br> 
    Description: "The EC2 instance type"<br></br> 
    Value: !Ref InstanceType<br></br> 
  
The above yaml code is fine for default vpc but if we want to use a custom vpc we have to give vpc id and subnet id as well otherwise it gives an error.. The reason for this error is if we use custom vpc and use the vpc id in security group but not set subnet then our instance is created in a default vpc it gives a network mismatch error that why we have to set subnet id as well.. The code for creating ec2 instance with default vpc is as follow:<br></br>
AWSTemplateFormatVersion: "2010-09-09"<br></br>

Description: "My First EC2 Instance"<br></br>

Parameters:<br></br>
  InstanceType:<br></br>
    Description: "EC2 Instance Type"<br></br>
    Type: String<br></br>
    Default: t2.micro<br></br>
    AllowedValues:<br></br>
      - t2.micro<br></br>
      - t2.small<br></br>
      - t2.medium<br></br>
    ConstraintDescription: "must be a valid EC2 instance type."<br></br>

  KeyName:<br></br>
    Description: "Name of an existing EC2 KeyPair to enable SSH access to the instance"<br></br>
    Type: AWS::EC2::KeyPair::KeyName<br></br>
  VPCId:<br></br>
    Description: "ValueId for the EC2 instance"<br></br>
    Type: AWS::EC2::VPC::Id<br></br>
  SubnetId:<br></br>
    Description: "Subnet ID for the EC2 instance"<br></br>
    Type: AWS::EC2::Subnet::Id<br></br>
Resources:<br></br>
  InstanceSecurityGroup:<br></br>
    Type: AWS::EC2::SecurityGroup<br></br>
    Properties:<br></br>
      GroupDescription: "Enable SSH access via port 22"<br></br>
      VpcId: !Ref VPCId<br></br>
      SecurityGroupIngress:<br></br>
        - IpProtocol: tcp<br></br>
          FromPort: 22<br></br>
          ToPort: 22<br></br>
          CidrIp: 0.0.0.0/0<br></br>

  MyEC2Instance:<br></br>
    Type: AWS::EC2::Instance<br></br>
    Properties:<br></br>
      ImageId: ami-0b6c6ebed2801a5cb<br></br>
      InstanceType: !Ref InstanceType<br></br>
      KeyName: !Ref KeyName<br></br>
      VpcId: !Ref VPCId<br></br>
      SubnetId: !Ref SubnetId<br></br>
      SecurityGroupIds:<br></br>
        - !Ref InstanceSecurityGroup<br></br>

Outputs:<br></br>
  InstanceId:<br></br>
    Description: "The Instance ID of the newly created EC2 instance"<br></br>
    Value: !Ref MyEC2Instance<br></br>

  InstanceType:<br></br>
    Description: "The EC2 instance type"<br></br>
    Value: !Ref InstanceType<br></br>

  VPCId:<br></br>
    Description: "The VPC ID of the EC2 instance"<br></br>
    Value: !Ref VPCId<br></br>

    Keep in mind for creating ec2 instrance with cft we need the following things:
    ImageID, Keyname(Keypair), instancetype, securitygroup, vpc and subnet <br></br>


# DAY 12 AWS Code Commit
Usually we follow four steps in deployment.. <br></br>
We first need some location where we want to host our code like github this is step 1.. <br></br>
In step 2, when someone commits a code on a github it triggers the webhooks which further triggers the jenkins pipeline..<br></br>
In step 3, we build the code, do the unit integration and code quality check all this <br></br>
In step 4, The build product like dockerimage is deployed on ec2 or some server <br></br>

AWS provides four different services for the above mentioned 4 steps.. <br></br>
For Step1, aws service is AWS code commit, For Step 2, aws service is AWS codepipeline, For Step 3, aws service is AWS codebuild, For Step 4, aws service is aws deploy <br></br>

Question is if there's many opensource tools like github, gitlab, github actions, jenkins, argocd, then why there's a need of aws services.. Answer is you use github and gitlab free for your personal projects but companies used their enterprise version...and some companies also used managed git like they download and install gitlab on their servers like the way we use jira here in our organization (jira.*****.com) and when you have 1000 repositories then you have to scale up your server on which git or gitlab is installed or configured... So, that's why people used aws services... When aws provide solution of something it also provide service managed solution of that thing as well (like if aws provide a service of compute, it also provides a service to manage it as well like ec2 not cnfrm)... I am not saying companies don't use github, gitlab and jenkins.. Companies use github , jenkins etc but some companies also use aws services of ci/cd.....<br></br>
There are some advantages and disadvantages of using the aws ci/cd services..<br></br>
Advantages: Managed git (Managed by aws itself like if number of repos increases it automatically scaled up), scalability, reliability<br></br>
Disadvantage: Very less feature as compare to github, gitlab etc, only restricted to AWS, can't have integrations with third parties or service outside aws like vs code, co-pilot <br></br>
We use AWS code commit via UI but it is preferable to use AWS code commit via terminal.. The reason is with UI we can only upload, change and update one single file at a time but with terminal we can push, edit, updated multiple files all at once.. When we use Ui then root account is ok but it is preferable to use the IAM user when working with terminal because repo cloning can't work with root user.. We can not ssh during repo cloning via root user.. It sometimes work with HTTPS request using root user but can't work with ssh repo cloning using root user.. This type of warning we got from aws (You are signed in using a root account. You cannot configure SSH connections for a root account, and HTTPS connections for a root account are not recommended. Consider signing in as an IAM user and then setting up your connection.)<br><br>
Set up the AWS CLI Credential Helper: Set up your connection to AWS CodeCommit repositories using the credential helper included in the AWS CLI. This is the only connection method for AWS CodeCommit repositories that does not require an IAM user, so it is the only method that supports root access, federated access, and temporary credentials. <br></br>
Abhi ma repo clone kr rha tha but ho nhi rhi thi error a rha tha..ma username aur password bhi sahi add kr rha tha... phir issue samjh aya kay ma root user kay sath clone kr rha tha.. jb mainey iam user kay sath clone kr kay username aur password add kia tha tou repo clone ho gyi..(repo clone nhi hui boht issues aye hain.. un issues ko ma step by step explain karta hu ) <br></br>
# Day 13 AWS CodePipeline
In usual scenario, Someone do a commit on github which triggers jenkins via github webhook..Jenkins further implement the continuous integration (which invloves checkout, code quality check, image build, image push ) and Jenkins not implement the contimuous delivery it actually invoke the continuous delivery via argocd. ansible or gitops actions...<br></br>
Now take this scenario in case AWS CI/CD... In aws someone commit a code on AWS codecommit which triggers the AWS pipeline and AWS pipeline invokes the continuous integration(AWS codebuild) and continous delivery(AWS codedeploy)[We can also write the scipts by ourself aswell if we don't want to use the AWS code build and AWS codedeploy..but usually most of the time people use AWS code build and deploy instead of writing the scripts)....Again i said invoke not implement <br></br>
See the advantages and disadvantages of both jenkins and AWS code pipeline from gpt.. but most of the time jenkins is preferred..if we use AWS codepipeline it is only restricted to AWS and in future if our organization wants to move towards azure then Aws codepipeline won't help us...but jenkins help us not cnfrm<br></br>
# Day 14 AWS CodeBuild
While using system manager -> parameter store use the following template /myapp/docker-credentials/username because when you are working in an organization you have multiple projects and you are using multiple apps like dockefr, github, and manyother so it is very difficult to remember which credentials are of which app and which site so what you can do? you write the credentials using the following template /myapp/<website-name like dockerhub, github-credentials>/<specify-either-it-is username or password> <br></br>
Jb hum codebuild ma configuration kr rhy hotey hain tou github webhook ka option a rha hota ha.. hum ager us ko enable kr dein tou code pipeline ki zaroorat nhi rehti.. as far as i know <br></br>
We create a IAM role for codebuild and in systems manager we go to paramter store and add the dockerhub login credentials and other credentials... As we don't give permission to IAM role to use/access the ssm manager(systems manager).. that's why in deployment we got a error.. so, then go to iam role and allow ssm full access permissions.. after this we got a successfull deployment <br></br>
# Day 15 AWS CodeDeploy
In order to use code deploy we first create an application.. Code deploy is actually a software that aws is providing us.. and in organization we have multiple applcations.. application in simple words is a microservice in case of code deloy.. Forexample in amazon payments module is a micro service...<br></br>
Every service in aws have a tag.. Tags are used for identification... Let say there are 5 different teams in an organization and they are multiple ec2 instances for their use.. so, with the help of tags one can easily identify like this ec2 is for this team and this ec2 is for this team.. Also another usecase is let say list all the resources used by the team under this tag..or we can use tags as a filter as well like from all the resources in this aws account..just give me the resources that are used by paymenyts team (in this case, payment is a tag<br></br>
in code deploy class, we create ec2 instance and add a tag to this ec2 instance. The reason for adding a tag is..this ec2 is used by code deploy service and now let say we have multiple ec2 instances in our account then codedeploy is unable to identify which ec2 instance to use.. that's why we use a tag.. code deploy can also deploy on single ec2 instance or on multiple ec2 instance.. So let suppose if code deploy needs to deploy on a 10 instances we make a 10 instance and assigned them the same tag.. so now all the ten instances have the same tag which code deploy service used for deployment<br></br>
We install agent on our ec2 instance and our ec2 instance is going to use the codedeploy service..in the same way codedeploy is going to use the ec2 service so we have to define a iam role for this.. We create a role of ec2 instance and set a permission of codedeploy access<br></br>
# keep this thing in mind <br></br>
When we grant permission to users..we create an IAM users like this user has an access of EC2 and S3 but when we grant permission to services, like EC2 service can access the CodeDeploy service then we use the IAM Roles and roles are for temporary time period 
In code deploy, must write appspec.yaml at root level <br></br>
# Steps for codeDeploy:<br></br>
1. create an application in aws code deploy<br></br>
2. create an ec2 instance because i want to deploy my app on ec2 and ec2 acts as a host/server<br></br>
3. Create a tag for ec2 because if there are multiple ec2 then it is difficult to identify which ec2 was created for code deploy that's why we use tag for identification<br></br>
4. Install or setup an agent on ec2 for deployment like the we configure on azure ai-68 [ (Agent setup on server saw this video from Abhsihsek tutorial) ] <br></br>
5. Our EC2 wants to communicate with code deploy so for that reason we create a IAM Role for either of ec2 or code deploy and set permissions for both ec2 and code deploy so that both ec2 and code deploy can communicate with each other.. in this case we create a role for code deploy.. after creating a role we attach this role with ec2 by clicking on the the Actions -> Security -> Modify IAM Role
6. After the above configuration, restart the agent. (The configuration with respect to EC2 instance is done till this point.. After this we will do the configuration at code deploy level)
7. Till now we create an application in code deploy but we don't know.. where our application is? What is its path? Where is its source code? What type of application it is? How can we execute this application? How can we deploy? is it a docker image, shell script or html file? So, inshort we just create an application folder with name and tell where to deploy like we deploy on ec2 but we don't know about all these details.. So, we provide all these details in deployment section but before moving to deployment section we first do a small thing which is deployment group/target group.. Inshort, in code deploy let's provide this ec2 instance that we have deployed as an agent..Till now we have created an ec2 instance buyt we don't setup any connection yet so this thing is done for connection..Listen.. in code deploy we create multiple applications and if there are 100 applications then applications don't know kay on which ec2 they go for deployment so that's why we create a target group/ deployment group.. in this deployment group we basically attached our created ec2 as an agent (not cnfrm) Side Info: For blue green deployment, we need a load balancer and two different site (not cnfrm)
# code Deploy wali video is course ko complete karney kay baad dobara dekhni ha.. concept clear nhi hua code deploy wala <br></br>

# Day 16 (AWS Cloud Watch) <br></br>
CloudWatch as its name suggests it watches the activities on cloud.. It monitors resources and applications.. its works like a watchman.. Like when we create an Ec2 or s3 all these services are logged with cloudwatch. We go to our aws account and said tell me what activities are happened on my aws account..With the cloud watch i watch all these things.. Fetures of cloud watch are as follow: Monitoring, Reporting, Alarms(on the basis of metrices we set alarms), logging(With the help of logging in cloud watch we see the details of services in it.. like who create an s3 at what time.. who use etc service at etc time), metrics, cost optimization (cloud watch don't do this directly but with the help of cloud watch we easily make a analysis of how to optimize the cost), Scalability(Again cloudwatch don't do this directly but let suppose with cloud watch we can easily saw the cpu utilization of ec2 and we can scale up or down the resources accordingly), metrices(like we see the cpu utilization in terms of numbers)  and custom metrrices(bydefualt we saw the cpu utilization of ec2 but don't saw the memory utilitization.. so we use the custom metrices for it)..<br></br>
cloud watch ka scene simple ha ye bs montioring karta ha let suppose mainey aik ec2 instace banaaya aur us pay cpu utilization ka code test kia.. ma us ec2 ki cpu utilization kay metrices dekh sakta hu aur us ki basis pay alarms/alerts generate karwa sakta hu... Do practical of this on weekends<br></br>

# Firestore is equivalent to Amazon DynamoDB, MongoDBAtlas, Firebase Realtime Database, Couchbase <br></br>
# BigQuery is equivalent to Amazon Redshift, Snowflake, Azure Synapse Analytics, Apache Hive <br></br>
# Firestore / DynamoDB / MongoDB Atlas → store app data (users, messages, etc.)
# BigQuery / Redshift / Snowflake → analyze large datasets (reports, analytics)

# Day 16 (AWS Lambda function) <br></br>
What comes in our mind when we first thought about lambda? Like in case of s3 first thing that comes in our mind is storage because s3 solves the problem of storage. In the same way when we thought of lambda first thing that comes in our mind is compute and serverless (yes, there are two main characteristics of lambda).. Lambda belongs to the family of compute. The same family that our ec2 belongs to...but lambda also have serverless characteristic what it means? like in case of ec2 we have to select the amazon machine image, cpu, memory each and everything but in case of lambda we simply say this is our python application and we want to run this on lambda compute then all the resources are manage itself we don't have to set the cpu, memory, ami and other things... One more thing, lambda function/compute can tear down automatically it self..like when job is done it tear down the resources but that is not the case in ec2 we have to manually delete the instance other wise it cost us some charges.. also lambda functions can scale up and scale down its resources automatically based on the usage but that is not the case in case of ec2.<br></br>
Let's take a simple example we have a food delivery app like foodpanda when i want to place an order i go to checkout and then proceed with payment.. so for this module we use the lambda functions like when user move towards checkout and payment lambda function trigger and payment done successfully after this lambda function is no longer in use so it automatically tears down so this is the advantage of a serverless architecture(once the requirement is there aws creates a server for you and when the requirement is done or no longer needed then aws tears down that server for you) ..but ec2 is a pay as you go service like you have to take care of cpus, scaling up, scaling down but that's not the case with lambda functions.<br></br>
# Comparison of server and serverless architecture<br></br>
When we create an ec2 we get the public ip address, private ip address, subnet range, cpu capacity each and every thing inshort we are the owner of the instance but incase of lambda we don't know about any ip address.. we don't even know kay this instance is hosted at which region or where..is this lambda instance is created with autoscalling group or not.. we don't know about this information..<br></br>
# When to use serverless and server architecture<br></br>
As a devops engineer we are not the one who decide when to use serverless and when to use server architecture.. it is basically the development team or archittecture team that tells kay their application is developed on this architecture so use server or serverless accordingly<br></br>
# Lambda Functions in Cost Optimization<br></br>
in cost optimization we usually prefer lambda functions instead of ec2.. why is it so? we can understand this using the following usecase:
Let suppose we want to run some script that checks all the resources on aws account and give us a report kay following resources are created like 30 days ago but no one is using it and it costs us around 5$.. we want to run this script everyday at sharp 10am.. so instead of making an ec2 instance at 10am on which that script is running and after getting the script report like after 10 mins we have to then manually delete the ec2 instance.. what we can do we simply conifigure a cronjob with cloudwatch llike at sharp 10am everyday trigger the lambda function that runs this scripts and after getting the report tear it down..its is a good practice and lambda functions are event-driven service..like when one thing happens then lambda functions trigger<br></br>
# Lambda function in compliance/Security<br></br>
Lambda functions also plays an important role in compliance/security.. Let suppose your company decides to use the GPU3 based EBS volumes because GPU2 based EBS volumes have some security vulnerabilities so as a devops engineer what i can do? i create a lambda function that runs on sharp 10am everyday and sends notification to company management if someone is using or unintentionally created a GPU2 based EBS volume..based on that notification company management takes the desired actions<br></br>
We can also used lambda functions on day to day daily tasks<br></br>
# Practical on AWS lambda function<br></br>
When we create an aws lambda function there's an option called Enable function URL when we enable this it gives us a public IP address or IP address through which we can access our applicartion thhat we write in a lambda function. If we don't enable the public url then we are unable to access it from outside but still we can run the program inside aws environment <br></br>
We have two options in lambda function one is trigger and other is destination.. these two options are optional but trigger option is used most of the time because as we discussed earlier lambda functions are event driven like they trigger when some event happerns so it is good to add trigger otherwise if we trigger it manually then what's  the reason for serverless architecture? so better to use the trigger in lambda functions<br></br>

Name of the lambda function should be lambda_handler..(This is same as main function like in programming languages we have multiple functions but we have one main function that trigger first and through that main function rest of the functions executed.. in the same way lambda_handler is the main function.. it is the first function that should be trigger in serverless architecture).. we can change the name of function from lambda_handler to any other name but to do so we have to do changes in configuration..<br></br>
when we create a lambda function.. aws bydeafault creates a new role for us. there's also an option called use an existing role as well.<br></br>
When i click on the lambda function url i got the output in browser which we wrote in function like "hello from lambda function" but it is not a important usecase because most of the time lambda function is used by some internal service which don't need public url (not cnfrm) <br></br>
IMP: when you create a service in aws and that service needs another service then you have to create a IAM role<br></br>

# DAY 18 (COST OPTIMIZATION)
Cost optimization is a very important thing in aws.. It is very difficult for a medium or small scale organizations to do purachase and manage proper infra or on prem servers so people move towards cloud but cloud cost can only be reduced if you manage the resources properly and efficiently..As a devops engineer it is your responsibility to manage the resources effectively in order to reduce the cost. let's take a sample usecase let suppose there is a person in a company who creates and ec2 instance and attached some volume to it.. the data that he stores on that volume is very important so everyday he took 2-3 snapshots/backups of that data and one day he delete the instance because it is no longer needed but he forgot to delete the attached volume and snapshots so they are stale resourcces(The resources which you create but forgot to delete).. now these stale rwsources increases the cost.. in the same way if you craete an s3 bucket but forgot to delete.. there are multiple such usecaases present...so as a devops engineer if you found any stale resources it is your responsibility to delete that resources or send a notificato to the stake holders..<br></br>
# implement the cost optimization as a devops engineer using a delete option<br></br>
The architecture of this demo is as follow:<br></br>
We first create a lambda functions and inside a lambda function we write the python code because most devops engineers are familiar with it and we use the boto3 model in python code this boto3 model is used to communicate with aws apis.. we don't write one single lambda function for the complete aws services.. we have to write individual lambda function for each service in aws..as lambda functions are event trigger so we have to configure them with cloud watch as well..so cloud watch trigger our lambda function..in this practical we write a lambda function that communicate with EBS volume snapshot.. like first it fetches all the snapshots then filter out the stale one(the one which are not used by any volume) and then delete that snapshots.<br></br> 
# practical on cost optimization with lambda functions <br></br>
First we create an ec2 instance, while creating an ec2 instance volume is created automatically. then on the ec2 dashboard we have an option of snapshot.. when we click on create snapshot we simple select the volume and our snapshot is created(snapshot of volume is simply an image of the volume.. after 6 months or year if i want my volume again i simply spinup the snapshot and got/replicate my volume)..When i delete the instance my volume is deleted automatically but if i forgot to delete the snapshots then i need to use the lambda functions to delete the stale snapshots..Our lambda function doesn't delete the snapshots that are attached with any volume or any ec2 instance.. it only delete the snapshots that are stale<br></br>
when we first triggger the lambda function manually. We got an error due to the following reasons.. first bydefault execution time of lambda function is 3sec we go to configuration and update this time to 10s(try to keep the execution time as small as possible.. we just increse the time only for the sake of this project) second error that we got is permission issue.. our lambda function is unable to describe or saw the snapshots so we go to the permission section and click on the role and attach the snapshot policy to it but at first snapshot policy is not available so first we have to create the policy in which we give the decribe and delete snapshot access and after creating the policy we attached this created policy with our role.. third error that we got is unauthorized "describeinstance" so we have to attach this policy as well because the snapshot belongs to volumes and volumes are attached to ec2 instance.. so we need to describe instances and volumes as well in policy (not cnfrm)<br></br>
At first, ec2 instance is running and volume is attached to it so when we trigger the lambda function snapshot doesn't get deleted because that snapshot is attached to some volume and ec2 (this logic we implemented in our lambda function code).. when i manually delete the ec2.. volume automatically gets deleted because volume is attached with ec2.. after this when i trigger lambda function then my snapshot gets deleted<br></br>
we can play around with multiple scenarios.. like one scenario is: we wait for 30 days if snapshot is not used for past 30 days.. we simply send a notification and delete that snapshot.. second scenario is we don't create an ec2 instance.. we simply create a volume and attach a snapshot to it..and when i trigger the lambda function snapshot gets delete because the code that we use in lambda function contains a logic that delete the snapshot which are attached to any volume but that volume doesnot attached to any instance <br></br> 
# Lambda function Code Understanding<br></br>
go step by step:<br></br>
first we list all the snapshots, all the volumes and all the ec2 instances<br></br>
then we see which snapshot is attached to which volume and which volume is further attached to which ec2 instance<br></br>
we then get the ec2 instance id.. in the same way we get the id of volumes and snapshots<br></br>
then we check if snapshot isn't atatched to any volume then just delete it<br></br>
in the same way we check if snapshot is attached to volume but that volume isn't attached to any instance then we also delete it<br></br> 
We can also trigger this lambda function with cloudwatch.. in cloudwatch we go to event tabs..then set a rule like schedule everyday and that's it<br></br>
# findings/ trouble i faced while doing a practical <br></br>
i do all the things of creating an instance and then write a code in lambda function.. at first when i run the function it gives me the timeout error. this is error is due to because my time is set to 3s but complete run takes around 5 seconds.. so after 3 sec timeout occurs and i get an error so i quickly increase the time.. then i got the permission error my lambda is unable to access the snapshot, volume and an instance so what i can do.. i simply go to roles.. but this permission of accessing instances are not set bydefault..so i go to policies and create a new policy in which i add access of instances, volumes and snapshots...then i attach this created policy to my role and boom.. my function runs properly.... my maximum time is wasting on setting the permission/policies. if i simply give all access policies of ec2.. then i don't get much error... In simple words: mainey policy create ki jis ma mera function snappshot ko access karey ga.. but error a gya kay kay function volume ko access nhhi kr rha.. phir volume ko access karney ki policy add ki..phir error a gya kay instance ko access nhi kr rha.. phir instance ko access karney ki policy add ki.. wohi ager may policy create kartey waqt all ec2 attributes access ki policy set kr deta.. tou itna rola nhi hona tha simple.. but learning hui<br></br>

# Day 19 Cloud Front <br></br>
Cloud Front is a aws managed service for solution of CDN. CDN stand Content Delivery Network.. what is this thing? Let suppose one person lives in Australia uploads a reel on insta..insta stores this reel on its centarlized storage location which is present in US (although insta have multiple storage locations but for understanding sake..we assume insta have only one centralized storage in US) Now, a person in India wants to see this reel.. so, what happens? his request goes to multiple routes and hops to reachh insta server and then from again multiple routes and hops it reaches to centralized storage location.. after accessing the reel it again travels from multiple routes and hops to reach to the user.. but a person lives in US can access this more easily with less latency but a person in Indian gets more buffering and latency which is not a good thing for apps like insta.. so in order to resolve this latency issue.. we come with a solution called CDN.. CDN creates a local copies of the resources at the edges..We Map the domain to cdn instead of insta app. People who is trying to access image, instead of accessing insta server directly, you access CDN. 
CdN creates local copies of data/images. Stores data along with central location, also stores data copies in the edge location. now cdn have same reel in INdia region.. so user access that reel from india region instead of going to centralized location present in US.<br></br>
In short (CdN helps you cache the content in the nearest edge location . Cloud front will cache data in edge location and the upcoming user access the resource from that cached location/edge location)<br></br>
(not cnfrm) we can host the static website through s3 as well (this is one usecase). second use case is we host website related stuff (audios/videos) on s3 and we will use cloudfront and applicatiion is hosted on somewhere else like on ec2 or on kubernetes.. why we use cloudfront on s3 because access to the s3 bucket directly on which our website is hosted in not a recommended way because this is a security issue like anyone can access our s3 bucket also multiple people can access the s3 at same time it cause latency and multiple upload and downloads on s3 also creates a cost.. so that's why we use cloudfront for cdn.. with cdn user access the cached resource at edge it resolves the issue of latency, also resolves the issue of security because no one is using the s3 bucket directly and everyone is accessing the resources from edge location so no upload and downloads is happening on s3 so cost is optimized automatically (not cnfrm) <br></br>
# Practial implementation of Cloudfront <br></br>
first of all we create an s3 bucket (remeber name of bucket should be your domain name like www.piyush.com but for tutorial purpose if you don't have a custom domain then example.com or anyname could be fine) always disable the public access of your s3 bucket due to security, latecy and cost issue as discussed above so how can we access the bucket? ans is thorugh cloud front.. we then go to properties set the requirements.. upload the files.. under property section we get the url but we got a 403 forbidden error.. reason is because we disable the public access to our bucket<br></br> (extra thing: under property section when we enable the static website hosting option we got two option: host a website, redirect request for an object (this option send the request to another bucket or domain) <br></br>
We go to the cloudfront, create a distribution, at first we select the origin domain like where from data rendered, origin access should not be public due to security concerns it should be either origin access control settings(bucket can only restrict access to only cloudfront) or legacy access identites(use a cloudfront origin access identity(oai) to access the s3 bucket...In legacy access identites, we actually create a virtual identity who can access the bucket (not cnfrm).. after selecting the legacy access identites we should update the policy of s3 as well by clicking on the yes option (this updated policy is to allow access of s3 to newly create oai user) (not cnfrm)<br></br>
# IMP This is one of the most common mistakes.<br></br>

There are two different S3 endpoints.<br></br>
Wrong (Website Endpoint)<br></br>
abd-bucket.s3-website.ap-south-1.amazonaws.com<br></br>
Correct (REST Endpoint)<br></br>
abd-bucket.s3.ap-south-1.amazonaws.com<br></br>
When using a private bucket, CloudFront must use the REST endpoint, not the website endpoint.<br></br>
Since you browsed the bucket from the dropdown, AWS should automatically choose the REST endpoint.<br></br>

# Q: when i write index.html at Default root object i access my website tell me how this thing works? if i have multiple .html files in my bucket then how can i access.. is this approach is good? tell me overall how things works perfectly fine when i wrote index.html under Default root object:
````markdown
# Understanding CloudFront's Default Root Object

Excellent! This confirms that your CloudFront configuration was correct all along. The only missing piece was the **Default Root Object**.

Now let's understand **why** it works.

---

# Before Setting the Default Root Object

Suppose you visit:

```text
https://d16********49au.cloudfront.net/
```

Notice that after `.net` there is **nothing**.

The browser is actually requesting:

```http
GET /
```

CloudFront forwards that request to Amazon S3.

S3 receives:

```http
GET /
```

Now think about your bucket.

```
Bucket
│
├── index.html
├── about.html
├── contact.html
└── images/
```

There is **no object named** `/`.

There is only:

```
index.html
```

So S3 doesn't know what object to return.

With a private bucket, S3 responds with:

```
AccessDenied
```

CloudFront simply forwards that error to your browser.

---

# After Setting `Default Root Object = index.html`

Now CloudFront behaves differently.

When the browser requests:

```text
https://d16********49au.cloudfront.net/
```

CloudFront internally changes the request to:

```http
GET /index.html
```

before sending it to S3.

The request flow becomes:

```
Browser
    │
    ▼
GET /
    │
    ▼
CloudFront
    │
(Rewrites Request)
    │
GET /index.html
    │
    ▼
Private S3 Bucket
    │
Returns index.html
    │
    ▼
CloudFront
    │
    ▼
Browser
```

That is why your website now loads successfully.

---

# What If You Have Multiple HTML Files?

Suppose your bucket contains:

```
index.html
about.html
contact.html
pricing.html
```

Your **Default Root Object** remains:

```
index.html
```

Now CloudFront maps URLs like this:

| URL | Object Requested from S3 |
|------|--------------------------|
| `/` | `index.html` |
| `/about.html` | `about.html` |
| `/contact.html` | `contact.html` |
| `/pricing.html` | `pricing.html` |

Examples:

```
https://d16xxxx.cloudfront.net/
```

Loads:

```
index.html
```

Whereas:

```
https://d16xxxx.cloudfront.net/about.html
```

Loads:

```
about.html
```

> **Important:** CloudFront only substitutes the **Default Root Object** when the requested path is exactly `/`.

---

# What About Folders?

Suppose your bucket looks like this:

```
index.html

blog/
    ├── index.html
    └── post1.html

products/
    ├── index.html
    └── phone.html
```

Requests behave like this:

| URL | Object Returned |
|-----|-----------------|
| `/` | `index.html` |
| `/blog/post1.html` | `blog/post1.html` |
| `/products/phone.html` | `products/phone.html` |

### Important Note

The **Default Root Object** applies **only to the root (`/`)**.

It **does not automatically** make:

```
/blog/
```

serve:

```
blog/index.html
```

If you want folder URLs (like `/blog/`) to automatically load `blog/index.html`, you typically use:

- CloudFront Functions
- Lambda@Edge
- URL rewriting
- A different origin configuration

---

# Why Doesn't CloudFront Automatically Use `index.html`?

Because **CloudFront is a CDN, not a web server**.

A traditional web server like Apache or Nginx usually has a built-in rule:

```
If user requests /

Serve index.html
```

CloudFront does **not** assume that behavior.

It simply forwards requests unless you explicitly tell it otherwise.

The **Default Root Object** is the setting that tells CloudFront:

> "Whenever someone requests `/`, actually fetch `index.html`."

---

# Is This the Correct Approach?

✅ Yes.

For a **private S3 bucket behind CloudFront**, this is the **AWS-recommended architecture**.

```
                Browser
                    │
                    ▼
          CloudFront Distribution
                    │
        Default Root Object = index.html
                    │
                    ▼
      Private Amazon S3 Bucket
```

### Advantages

- ✅ S3 bucket remains private.
- ✅ Users cannot access S3 directly.
- ✅ CloudFront caches content globally.
- ✅ Faster website loading.
- ✅ Easy to enable HTTPS.
- ✅ Supports custom domains.
- ✅ Supports AWS WAF.
- ✅ Supports CloudFront Functions and Lambda@Edge.

---

# Complete Example

Suppose your bucket contains:

```
index.html
about.html
contact.html

css/
    └── style.css

js/
    └── app.js

images/
    └── logo.png
```

Users can access:

| URL | File Served |
|------|-------------|
| `/` | `index.html` |
| `/about.html` | `about.html` |
| `/contact.html` | `contact.html` |
| `/css/style.css` | `css/style.css` |
| `/js/app.js` | `js/app.js` |
| `/images/logo.png` | `images/logo.png` |

Examples:

```
https://d16xxxx.cloudfront.net/
```

➡️ Serves:

```
index.html
```

```
https://d16xxxx.cloudfront.net/about.html
```

➡️ Serves:

```
about.html
```

```
https://d16xxxx.cloudfront.net/css/style.css
```

➡️ Serves:

```
css/style.css
```

```
https://d16xxxx.cloudfront.net/images/logo.png
```

➡️ Serves:

```
images/logo.png
```

---

# Key Takeaways

- The **Default Root Object** is only used when the URL path is `/`.
- It tells CloudFront which file to serve for the root URL.
- Other files are accessed directly using their full path.
- Keeping your S3 bucket private while serving content through CloudFront is the recommended AWS architecture for static websites.

---

# Next Concepts to Learn

Now that your CloudFront distribution is working, the next important topics are:

1. **CloudFront Caching**
   - How CloudFront caches objects at edge locations.

2. **Cache Invalidation**
   - How to force CloudFront to fetch updated files from S3.

3. **TTL (Time To Live)**
   - How cache duration affects when CloudFront refreshes content from the origin.

These concepts are the natural next step after successfully configuring CloudFront with a private Amazon S3 bucket.
````
# Elastic Container Registery (ECR) ye wohi Dockerhub jaisa ha <br></br>
ecr ma hum docker images upload kartey hain.. ye aws ki service ha.. yehi kaam dockerhub bhi karta ha phir hum ecr kyu use kartey hain? ager tou hum aws use kr rhy hain tou ecr use karna sahi ha.. because koi extra networking layer nhi hoti is ma.. koi nat gateway wagera configure nhi karna parey ga.. aur image push kartey waqt koi extra login ya credentials wagera add nhi karney parein gay jaisey hum dockerhub kay time kartey hain...aws automatically aik temporary authentication token create kr de ga with the command aws get login is tarha ka kuch.......ye token 12 ghantey baad expire hota ha.. hum ecr ma Resource-level control bhi kr saktey hain like ECR mein repository policies se hum control kar sakte hain ke kaunsa specific AWS account ya kaunsi identity is repo ko access kar sakti hai — especially multi-account setups mein (Dev/Staging/Prod separate accounts) ye bohot common scenario hai...<br></br>
ab step by step seekhtey hain <br></br>
first of all code likh kay  docker image build kro.. phir docker image run kro.. phir us kay baad cli kay through ecr pa repo bnao jis ma image push karni ha.. command ye ha:<br></br>
aws ecr create-repository --repository-name <name> --region us-east-1  (is command say repo ban jye gi)<br></br>
phir apney local docker cli ko authenticate karwao kay us nay image ko push kidher karna ha ecr pa, dockerhub pa, azure registery pa ya kahein aur.. is ki command ye ha<br></br>
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com (is command kay through authenticate ho jaye ga kay image ko kis registery ma push karna ha.. is command ko thora detail ma samjhtey hain<br></br>
Part 1: aws ecr get-login-password --region us-east-1<br></br>

Ye AWS CLI command ECR se ek temporary authentication token generate karke maangti hai<br></br>
Ye token tumhari current IAM identity (jo aws configure mein set ki hui hai) ke permissions ke basis pe generate hota hai<br></br>
Token 12 hours ke liye valid hota hai, uske baad expire ho jata hai<br></br>
--region us-east-1 batata hai ke kis AWS region ke ECR se ye token chahiye (ECR region-specific service hai)<br></br>
Ye command sirf ek plain text password/token print karti hai terminal pe — kuch aur nahi karti<br></br>

Part 3: docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com<br></br>

docker login — Docker ko batata hai ke ek registry pe authenticate karna hai<br></br>
--username AWS — ECR ka username hamesha literally "AWS" hota hai (fixed, kabhi nahi badalta — chahe koi bhi account ho)<br></br>
--password-stdin — Docker ko batata hai ke password terminal se type nahi hoga, balke pipe se (stdin se) aa raha hai — yehi wo token hai jo Part 1 se aaya<br></br>
<account-id>.dkr.ecr.us-east-1.amazonaws.com — ye tumhari ECR registry ka URL hai (registry endpoint), jahan login ho raha hai<br></br>
<account-id> = tumhara 12-digit AWS account number<br></br>
dkr.ecr.us-east-1.amazonaws.com = ECR ka standard domain pattern for that region<br></br>

Poori command ka combined matlab:<br></br>

"AWS se mera authentication token nikalo, aur wahi token use karke Docker ko meri ECR registry mein login kar do — bina mujhe manually password type kiye."<br></br>

Q: is command ka maqsaad kia ha?<br></br>
Jab tum docker push karte ho, Docker CLI ko pata hona chahiye ke:<br></br>

Kis registry mein image bhejni hai (URL se pata chalta hai)<br></br>
Tumhare paas is registry mein push karne ki permission hai ya nahi (login se prove hota hai)<br></br>

Bina login kiye agar tum push karne ki koshish karo:<br></br>
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/my-app:v1<br></br>
Ye fail ho jayega — "no basic auth credentials" jaisa error dega — kyunke Docker ko pata nahi ke tumhare paas is specific ECR registry mein push karne ka access hai ya nahi.<br></br>

Toh docker login command ek session establish karti hai tumhare local Docker CLI aur us specific ECR registry ke beech — jo kuch der (jab tak token valid hai, 12 hours) tak yaad rehta hai, taake har docker push/docker pull pe dobara login na karna pare.<br></br>

phir is kay baad hum image ko tag kartey hain is command say:<br></br>
docker tag my-flask-app:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/my-flask-app:v1<br></br>
docker tag my-flask-app:latest (ye local image ha) is ko rename kia ha is name aur version say jo ecr pa push hoga <account-id>.dkr.ecr.us-east-1.amazonaws.com/my-flask-app:v1<br></br>

aur phir at the end image push kr detay hain<br></br>
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/my-flask-app:v1<br></br>

is command kay through verify bhi kr saktey hain kay image push ho gyi ya nhi?<br></br>
aws ecr describe-images --repository-name my-flask-app --region us-east-1 <br></br>

aik imp cheez image ko tag karna zaroori ha.. ager tag nhi karo gay tou  error aye.. tag lazmi karna ha..is point pa aur detail baad ma add kru ga<br></br>

aik imp cheez aur.. starting ma jb ma repo create kr rha tha via cli tou authentication failed a rha tha kyu kay mujhe permission nhi thi.. mainey sirf iam role pa ja kay AmazonEC2ContainerRegisteryFullAccess ki permission add kr di tou kaam chal para<br></br>

aik abhi ma practical kru ga delete untagged images with 3 days ka.. ager image tag kiye beghair hum ecr pa push nhi kr saktey tou untagged images tou honi hi nhi chahiye.. phir ye kyu hain? reason is jb same image ko dobara build kar kay push kartey hain with same tag like latest ya v1 tou tag purani image say remove ho kay latest pushed image pa a jata ha aur purani image ko untagged kr deta ha<br></br>
aur aik dafa repo create kr di aur aws ecr get-info-password | docker login --username "AWD" --password-stdin .............wala kaam kr diya tou ok ha baar baar nhi karna.. next time sirf image build karni ha.. tag karna ha us ko aur simply push karna ha<br></br>

<account-id>.dkr.ecr.us-east-1.amazonaws.com/my-flask-app:v1 (is may <account-id>.dkr.ecr.us-east-1.amazonaws.com basically ecr registery ka url hota ha..jb hum login kartey hain tou wo actually registery ko hi authenticate karta ha.. aur my-flask-app image repo ka naam hota ha) <br></br> 
Registry URL <br></br> 

123456789012.dkr.ecr.us-east-1.amazonaws.com <br></br>

AWS account ki ECR registry ka endpoint. <br></br>

Repository <br></br>

my-flask-app <br></br>

Is repository mein Flask application ki Docker images store hongi. <br></br>

Isliye: <br></br>
- docker login mein registry URL diya jata hai, kyunke hum registry ke saath authenticate kar rahe hote hain. <br></br>
- docker push mein registry URL ke saath repository name aur image tag bhi diya jata hai, kyunke hum ek specific repository mein image push karte hain <br></br>

# Interview Question Regarding ECR: <br></br>
Q1: Your CI/CD pipeline pushes to ECR successfully, but an ECS task in another environment fails to pull the image. Walk through your debugging steps.<br></br>

Check: IAM role attached to ECS task execution role → repository policy for cross-account access → VPC endpoint for ECR if task is in a private subnet with no NAT → token expiry if manually logging in → confirm image tag exists.<br></br>

Q2: How would you reduce ECR storage costs for a team that's pushed images for 2 years without cleanup?<br></br>

Apply lifecycle policies to auto-expire old/untagged images, keep only the last N tagged releases, move away from ambiguous latest-only tagging toward versioned tags with cleanup rules.<br></br>

Q3: Difference between an IAM policy and a repository policy in ECR — give a scenario needing both.<br></br>

IAM policy = identity-based ("what can this user/role do"). Repository policy = resource-based ("who external can access this specific repo"). Scenario: shared CI/CD account pushes image → separate Prod account needs pull access via repository policy, while the CI/CD role itself needs an IAM policy to push.<br></br>

Q4: Team wants vulnerability scanning to block deployment if critical CVEs are found. How to implement with ECR?<br></br>

Enable enhanced scanning (Inspector-based), use aws ecr describe-image-scan-findings as a pipeline gate step, fail the build if severity ≥ HIGH/CRITICAL.<br></br>

Q5: What happens to your ECR docker login session after 12 hours, and how is this handled in automated pipelines?<br></br>

Token expires, requiring re-authentication. In CI/CD, aws ecr get-login-password is run fresh at the start of every pipeline execution — so this is never a manual concern in automation.<br></br>

Q6: Why use ECR over DockerHub if you're already on AWS?<br></br>

No extra networking layer needed — private subnet workloads can pull via VPC endpoint, avoiding NAT Gateway costs. No separate credentials to manage — IAM roles handle push/pull auth. Every action is logged in CloudTrail for audit purposes.<br></br>

# ECS (Elastic Container Service)
# AWS ECS (Elastic Container Service) — Study Notes

> Personal DevOps interview prep notes. Part of a daily AWS/DevOps topic series. Continues from ECR notes.

---

## 1. What is ECS?

ECR is just **storage** for Docker images. ECS is the service that **actually runs** those images — deploying, managing, scaling, and auto-healing containers.

**Analogy:** ECR is a warehouse holding packaged products (images). ECS is the operations manager deciding when to put a product on the shelf (deploy), how many copies are needed (scaling), and replacing it immediately if something goes wrong (auto-healing) — without manual intervention.

> ECS itself is not a compute engine — it's an orchestration service. It manages container lifecycle, scheduling, and scaling, while the actual compute (EC2 or Fargate) provides the underlying infrastructure.

---

## 2. Core Building Blocks

| Concept | What it is | Analogy |
|---|---|---|
| **Task Definition** | Blueprint (JSON) defining image, CPU/memory, ports, env vars, IAM role, logging | A recipe card |
| **Task** | A running instance of a Task Definition | The dish made from the recipe |
| **Service** | Keeps a specified number of Tasks running; auto-replaces crashed tasks | Restaurant manager ensuring enough waiters are always on the floor |
| **Cluster** | Logical grouping/resource pool where Tasks/Services run | The restaurant building itself |

---

## 3. Fargate vs EC2 Launch Type

| Factor | Fargate | EC2 Launch Type |
|---|---|---|
| Server management | AWS manages everything — no EC2 instances to maintain | You manage EC2 instances (patching, scaling, capacity) |
| Pricing | Pay per task (CPU/memory actually used) | Pay for EC2 instance, running or not |
| Control | Less — AWS abstracts infrastructure | More — instance type, OS-level access, custom AMIs |
| Startup time | Slightly slower (provisioning per task) | Faster with warm/already-running capacity |
| Best for | Variable/unpredictable workloads, small teams, low ops overhead | Steady, predictable high-volume workloads; cost optimization via Reserved/Spot instances |
| GPU support | ❌ Not supported | ✅ Supported (GPU instance types like g4dn, g5) |

**Decision rule:**
- **Fargate** → "I don't want to manage infrastructure, just run my app."
- **EC2 launch type** → "I need full server control and want to optimize cost with Reserved/Spot instances, or I need GPU."

---

## 4. What is Fargate? (Plain Explanation)

Fargate is AWS's **serverless compute engine for containers** — you define the resources your container needs (CPU/memory), and AWS provisions and manages the underlying infrastructure automatically. No EC2 instance to see, patch, or manage.

**EC2 launch type flow:**
```
You launch EC2 instance → ECS Agent installed on it → Container runs inside that instance →
You manage OS, patching, capacity
```

**Fargate flow:**
```
You submit a Task Definition (CPU/memory specified) → AWS provisions infrastructure behind the scenes →
Container runs → You never see "which machine" it ran on
```

**Pricing difference:**
- EC2: pay for the instance regardless of utilization
- Fargate: pay only for actual task run time (CPU/memory × duration)

---

## 5. Lambda vs Fargate — Both "Serverless", Different Purpose

| Scenario | Lambda | Fargate |
|---|---|---|
| Image upload triggers thumbnail generation | ✅ | ❌ |
| Web app that must always be available for requests | ❌ | ✅ |
| Scheduled cleanup job (~5 min) | ✅ | ❌ |
| Video processing task running 30+ minutes | ❌ (15 min max) | ✅ |
| Microservice with persistent DB connection | ❌ | ✅ |
| Low-traffic API (few calls/day) | ✅ (cost-effective) | ❌ (pay for idle) |
| High, consistent traffic API | ❌ (cold starts) | ✅ (always warm) |

**Key distinction:**
- **Lambda** = short-lived, event-triggered functions. Starts, does one job, stops. Max 15-minute execution. Stateless.
- **Fargate** = long-running containerized applications that stay "always on" to handle continuous traffic — a full service, not a single function.

**Pricing model difference:**
- Lambda: per-invocation + execution time (millisecond precision)
- Fargate: per-second, for as long as the task is running (idle or active)

---

## 6. Real-World Scenario: Deploying a Real-Time Voice Agent (LiveKit + ElevenLabs)

Applies ECS decision-making to an actual project — a voice AI agent using LiveKit (WebRTC) and ElevenLabs (TTS).

### Key insight: this isn't one compute decision — it's two components with different needs

**Component 1 — Agent Worker** (the actual logic connecting to LiveKit, calling STT/LLM/ElevenLabs APIs)
- Behaves like a normal long-running process — outbound connections only, no special networking
- **→ Fargate is a clean fit**

**Component 2 — LiveKit Server (SFU)** — only relevant if self-hosting instead of using LiveKit Cloud
- Requires a **wide UDP port range** (e.g. 50000–60000) open for WebRTC media traffic
- Needs Redis (ElastiCache) for shared room state across replicas, and a TURN server for NAT traversal

### Why Fargate *can* work for self-hosted LiveKit

Fargate always uses `awsvpc` networking mode — **every task gets its own dedicated ENI and IP**. This means a wide UDP port range can be assigned per task without the port-conflict issues that come with EC2's shared-host bridge networking.

### But cost matters at scale

Beyond a high call volume (tens of thousands of calls/month), EC2 launch type becomes more cost-efficient per call than Fargate's pay-per-task-second billing — a common reason production teams migrate self-hosted media infrastructure from Fargate to EC2 as they scale.

### GPU consideration

If using external APIs (ElevenLabs, hosted LLMs) → no GPU needed, Fargate works fine.
If self-hosting AI models (e.g. local Whisper for STT) → **GPU required → Fargate does NOT support GPU → must use EC2 launch type**.

### Practical deployment architecture (self-hosted LiveKit on ECS)

```
Internet → NLB (UDP media, since ALB doesn't support UDP) → LiveKit Server Tasks (Fargate, 2+ replicas)
                                     ↕
                              Redis (ElastiCache — shared room state)
                                     ↕
                        Agent Worker Tasks (Fargate, auto-scaling)
                                     ↓
                    ElevenLabs API / LLM API (external calls)
```

**Components needed as separate ECS Services:**
1. LiveKit SFU Server — Fargate, wide UDP range open, behind NLB
2. Redis — managed via ElastiCache (not ECS)
3. TURN server — for NAT traversal
4. Agent Worker — Fargate, no public IP needed (outbound only), auto-scales

**Scaling consideration:** CPU-based auto-scaling alone isn't enough for voice agent workers — should also scale on memory and on a custom metric like "pending dispatch job count" from the LiveKit server, since that signal catches queue build-up before latency degrades.

**Practical takeaway:** Start with LiveKit Cloud (managed) + a simple Fargate-deployed agent worker. Move to self-hosted LiveKit on ECS only once scale/cost justifies the added complexity — this mirrors how real production teams evolve their architecture.

---

## Key Takeaways

- ECS ≠ compute engine — it's the orchestrator; Fargate/EC2 are the compute options underneath it
- Fargate = no server management, pay-per-task; EC2 launch type = full control, better cost at steady high scale
- Fargate has no GPU support — GPU workloads require EC2 launch type
- Lambda and Fargate are both "serverless" but solve different problems: short event-driven tasks vs long-running always-on services
- Real-time media (WebRTC/UDP) can run on Fargate thanks to `awsvpc` mode giving each task its own ENI — but EC2 often wins on cost at high scale

---

*Next: ECS hands-on practical — deploying `newflaskapp:v1` from ECR as a Fargate task*


I am having one confusion.. but after reading the below lines.. confusion gets clear:<br></br>
# Galat samajh (jo tumhare zehen mein abhi hai)<br></br>
ECS  +  Fargate  +  EC2  = teen alag cheezein jo aapas mein jodni hain (wrong concept)<br></br>
# Sahi samajh<br></br>

ECS ek akela service hai — "the brain/manager". Fargate aur EC2 launch type ECS ke andar ek choice hain — matlab jab tum ECS ko batate ho "task run karo", ECS tumse sirf ek sawal poochta hai:<br></br>

"Ye container kis type ki machine pe chalana hai — meri (AWS ki) managed machine pe, ya tumhari (apni) EC2 machine pe?"<br></br>

Yehi wo do options hain — Fargate aur EC2 launch type. Koi teesri alag service nahi hai jo tumhe khud se "attach" karni ho.<br></br>

# Analogy se samajho<br></br>

Socho ECS ek courier company hai jo tumhara parcel (container) deliver karti hai. Jab tum order place karte ho, courier company poochti hai:<br></br>

"Delivery kaise chahiye — company ki apni gaadi se (Fargate), ya tumhari khud ki gaadi use karke (EC2)?"<br></br>

Fargate: Courier company (AWS) ki apni gaadi — tumhe gaadi ka petrol, maintenance, driver kuch nahi dekhna, bas parcel do aur delivery ho jayegi<br></br>
EC2 launch type: Tumhari apni gaadi — tumne pehle se EC2 instance khareeda/rent kiya hua hai, courier company (ECS) usi gaadi mein tumhara parcel rakh ke chala degi<br></br>

Lekin dono cases mein courier company (ECS) hi hai jo route decide karti hai, delivery track karti hai, agar gaadi kharab ho jaye toh dobara bhejti hai. Fargate ya EC2, sirf "vehicle ka source" hai.<br></br>

# Technical level pe ye kaise implement hota hai<br></br>

Ye "choice" bas ek field/parameter hai jo tum apni command mein daalte ho — koi separate setup process nahi:<br></br>

Agar Fargate chahiye (jo humne abhi tak practical mein use kiya):<br></br>

aws ecs run-task \<br></br>
  --cluster my-first-cluster \<br></br>
  --task-definition newflaskapp-task \<br></br>
  --launch-type FARGATE \<br></br>
  ...<br></br>

Agar EC2 launch type chahiye (agar tumhare paas already EC2 instances hain jo ECS cluster mein register hain):<br></br>

aws ecs run-task \<br></br>
  --cluster my-first-cluster \<br></br>
  --task-definition newflaskapp-task \<br></br>
  --launch-type EC2 \<br></br>
  ...<br></br>

Bas itna hi farq hai command mein — --launch-type FARGATE vs --launch-type EC2. Baaki poora flow (Task Definition, Cluster, Service) same rehta hai.<br></br>

# ECR kahan fit hota hai is poori picture mein?<br></br>

ECR sirf image ka source hai — chahe tum Fargate use karo ya EC2 launch type, dono cases mein image ECR se hi aayegi. ECR ka Fargate/EC2 se koi direct "connection setup" nahi karna parta — bas Task Definition mein image URL likh dete ho, ECS (chahe Fargate ho ya EC2) wahi se image pull kar leta hai.<br></br>

Task Definition mein likha hota hai:<br></br>
"image": "376903139389.dkr.ecr.us-east-1.amazonaws.com/newflaskapp:v1"<br></br>

→ ECS ye image ECR se pull karega<br></br>
→ Phir decide karega kahan run karni hai: Fargate (AWS-managed) ya EC2 (tumhari machine)<br></br>
Poora flow ek nazar mein<br></br>
1. ECR         → Image kahan stored hai (warehouse)<br></br>
2. Task Definition → Kya run karna hai, kitna resource chahiye (recipe)<br></br>
3. Cluster     → Kahan run hoga (logical grouping)<br></br>
4. Launch Type → KAISE run hoga — Fargate (AWS machine) ya EC2 (tumhari machine)<br></br>
5. Service/Task → Actual running container<br></br>

Simple line yaad rakho: "ECS orchestrator hai jo decide karta hai kya aur kaise chalana hai. Fargate aur EC2 launch type sirf ye batate hain 'kis machine pe' — ye alag services nahi, ECS ke andar ek configuration choice hai."<br></br>

# permission boundary while creating a Role<br></br>
permission boundary aik concept ha like while creating a role or permissions ma permission add karta hu kay ec2fullaccess but is ma say koi aik 2 cheezein aisi hoti hain jis ki permission ma nhi dena chahta.. us ko phir ma permission boundary ma add kr deta hu (not cnfrm)<br></br>

# ECS IMPLEMENTATION STEPS:<br></br>
# 📋 Outline — Jo Steps Humne CLI Se Kiye (ECR → ECS Fargate Deploy)<br></br>
Docker image build karna local machine pe (docker build)<br></br>
ECR repository banana (aws ecr create-repository)<br></br>
Docker ko ECR se authenticate karna (aws ecr get-login-password | docker login)<br></br>
Image ko tag karna ECR URL ke sath (docker tag)<br></br>
Image push karna ECR pe (docker push)<br></br>
ECS Cluster banana (aws ecs create-cluster)<br></br>
CloudWatch Log Group banana (logs ke liye) (aws logs create-log-group)<br></br>
IAM Execution Role banana/verify karna (ecsTaskExecutionRole — ECR pull + logging permissions ke liye [UI say jb kro tou dropdown menu ata ha is option pay us ko jb create new role wala option select kr lo tou wo automatically roles create kr deta ha (not cnfrm)] )<br></br>
Task Definition likhna (JSON file — image URL, CPU/memory, ports, role ARN, log config)<br></br>
Task Definition register karna (aws ecs register-task-definition)<br></br>
Subnet aur Security Group IDs nikalna VPC se<br></br>
Security Group mein port allow karna (jis port pe app chal rahi hai)<br></br>
Task run karna Fargate launch type ke sath (aws ecs run-task)<br></br>
Task status check karna (PROVISIONING → PENDING → RUNNING)<br></br>
Network Interface se Public IP nikalna<br></br>
Browser mein test karna app ka URL<br></br>

# aik imp point ecs may container ko Task boltey hain aur Task definition ko docker run wali command for my understanding<br></br>

# ecs from abhishake video<br></br>
coe stands for container orchestration environments (ECS and EKS are coe)... ager docker tha phir ecs ya eks ki zaroorat kyu ayi.. main reason is auto healing and auto scaling..docker may ye kaam khud say nhi hota.. let suppose ma kehta hu kaay ma monitoring kr rha tha jaisey hi container crash hua mainey new container up kr diya manually down time is may aye ga kyu kay pehle container ka ip change tha aur ab change hogaya user ko accessable nhi hoga ye new container eks kay case may service is issue ko resolve kr deti ha<br></br>

ecs aur eks may difference ye ha kay ecs simple ha (fargate kay through aws saab kuch khud hi manage kr leta ha) but eks mushkil ha.. kaal ko ager infra shift karna ho kisi dusrey cloud pay tou hum nhi kr saktey kyu kay ecs sirf aws ki properiaty ha but eks kay case may hum kr saktey hain..eks ki boht strong community ha.. kubernetes may custom resource definition hoti ha (crd) jo kubernetes ki capabilities ko aur strong kr deti ha.. like istio, service mesh, argo cd, flux cd ye saab kuberenetes kay controllers hain aur ye saab ecs may nhi hotey <br></br>
# ***********************************************
# some imp points <br></br>
kuch bhi cli kay through karna ha aws pay tou saab say pehle aws cli configure karna parey ga.. ab dekhna ha ager kay aws cli configure ha ya nhi tou us kay liye ye command hoti ha [aws sts get-caller-identity] is command ko run karney kay baad ager json a gaya tou it means aws cli configure ha ager kuch bhi nhi ata tou phir configure karna parey ga using this command [aws configure] <br></br>

permissions deni hoti ha ager permissions na ho tou khud custom create kr kay attach karni hoti hain.. is kay liye root user ki zaroorat hoti ha.. ager tou ap root user ho tou ok ha but mostly cli pay root user nhi hota.. ap ko console pay hi ja kay root user kay through policies create kr kay attach karni parti hain... ab question is kay cli pay root user usually kyu nhi hota..?answer is <br></br>
AWS ki strong recommendation hai ke root credentials CLI mein kabhi use na karo — chalo samjhata hoon kyun, aur behtar tareeka batata hoon. <br></br>

Kyun Root CLI Mein Use Karna Risky Hai <br></br>

Root account ka matlab hai — unlimited, unrestricted access poore AWS account pe, koi permission boundary nahi. Agar root ki Access Key/Secret Key kahin leak ho jaye (accidentally GitHub pe push ho jaye, ya laptop compromise ho jaye), poora AWS account khatam ho sakta hai — sab resources delete, sab billing tumhare zimme, koi undo nahi. <br></br>

Isliye AWS best practice ye hai: Root account sirf Console mein, sirf kabhi kabhi (jaise billing changes, account-level settings) use karo — CLI mein kabhi root Access Keys generate/use mat karo. <br></br>

Ye interview mein bhi pucha jata hai: "Why is it a security risk to use root credentials for daily operations?" — tumhara answer yahi hoga jo maine upar bataya. <br></br>

Behtar Tareeka — Root Sirf Console Ke Liye Use Karo (One-Time Task) <br></br>

Tumhe root credentials CLI mein daalne ki zaroorat hi nahi — ye kaam sirf Console se ho sakta hai: <br></br>

Step-by-Step<br></br>
Root account se AWS Console mein login karo (browser mein — jaisa tum normally karte ho jab roles banate ho) <br></br>
IAM → Policies → Create policy <br></br>
JSON tab select karo, wahi policy JSON paste karo jo maine pehle diya tha <br></br>
Naam do: EksctlUserPolicy → Create policy <br></br>
IAM → Users → AbdJan → Add permissions → Attach policies directly <br></br>
EksctlUserPolicy search karke attach karo <br></br>

Bas itna hi — root sirf Console mein, ek baar, policy banane ke liye use hua. Iske baad CLI mein hamesha AbdJan (IAM user) ke credentials hi use honge — jo already configured hain tumhare aws configure mein. <br></br>

Simple Rule Yaad Rakho (Interview-Ready) <br></br>

"Root account should only be used for account-level tasks that absolutely require it (like closing the account or changing billing settings) — and always through the Console, never via CLI or programmatic access keys. Day-to-day operations should always go through an IAM user or role with least-privilege permissions." <br></br>

Toh: Console mein root se login karo, policy bana lo Console se hi, phir wahi policy apne AbdJan user ko attach kar do (bhi Console se, ek hi jagah pe ho jayega ye sab). CLI mein kuch change nahi karna — wahan AbdJan ka hi login rahega jo already set hai. <br></br>

ECS kay case may bhi role mainey UI say hi ja kay bnaya tha <br></br> 

# EKS <br></br>
EKS ko khud apna Cluster Role aur Node Role chahiye hota hai (kyu chahiye hota ha reason is auto scaling wagera.. ye saab kuch eks backend pay khud kr rha hota ha is liye (not cnfrm) is cheez ko gpt say aik dafa dobara poch lena kay usey ye saab kyu chahiye hota ha), jo eksctl automatically create karta hai tumhari taraf se — isliye tumhare User ko role-creation ki permission chahiye <br></br>
eksctl internally CloudFormation stacks use karta hai cluster infrastructure banane ke liye <br></br>
eksctl aik command line tool ha jaisey kubectl ha.. is liye eks karney say pehle ye 2 pre-reqs hain.. kubectl aur eksctl install hona zaroori ha<br></br>

# HOW to connect Youtube using Windows AMI: <br></br>
# Windows EC2 on AWS: Launch, Connect via RDP, and Fix "Can't Connect" (0x904) with Fleet Manager

A complete runbook, from launching a Windows Server EC2 instance to connecting to it. It documents the RDP problem I hit, how I diagnosed it, and the fix that worked (AWS Systems Manager Fleet Manager).

---

## Table of Contents

1. [Overview](#overview)
2. [Step 1: Launch the Windows EC2 Instance](#step-1-launch-the-windows-ec2-instance)
3. [Step 2: Security Group Rules (Inbound and Outbound)](#step-2-security-group-rules-inbound-and-outbound)
4. [Step 3: Network ACL (Check Only)](#step-3-network-acl-check-only)
5. [Step 4: Get the Windows Administrator Password](#step-4-get-the-windows-administrator-password)
6. [Step 5: Connect with Remote Desktop (RDP)](#step-5-connect-with-remote-desktop-rdp)
7. [The Problem I Faced](#the-problem-i-faced)
8. [How I Diagnosed It](#how-i-diagnosed-it)
9. [Root Cause](#root-cause)
10. [The Solution: Fleet Manager](#the-solution-fleet-manager)
11. [How Fleet Manager Works](#how-fleet-manager-works)
12. [Fleet Manager Setup, Step by Step](#fleet-manager-setup-step-by-step)
13. [Troubleshooting Cheat Sheet](#troubleshooting-cheat-sheet)
14. [Security Best Practices](#security-best-practices)
15. [Cleanup and Cost Control](#cleanup-and-cost-control)
16. [Key Takeaways](#key-takeaways)

---

## Overview

| Item | Value used |
|---|---|
| OS / AMI | Microsoft Windows Server 2025 |
| Instance type | `c7i-flex.large` |
| Storage | 30 GiB EBS (gp3) |
| Region | us-east-1 (N. Virginia) |
| VPC | Default VPC |
| Login method | RSA key pair (`.pem`) to decrypt the Administrator password |
| Client network | Office network (private range `19.x.x.x`) |

Linux vs Windows, the main difference:

| | Ubuntu / Linux | Windows |
|---|---|---|
| Remote access protocol | SSH | RDP |
| Port | **22** | **3389** |
| Login | `.pem` key directly | `.pem` key is used to **decrypt** the Administrator password |

---

## Step 1: Launch the Windows EC2 Instance

**EC2 → Instances → Launch instances**

| Setting | Value |
|---|---|
| **Name** | anything (e.g. `utube`) |
| **AMI** | *Microsoft Windows Server 2025 Base* (Quick Start, Windows tab) |
| **Instance type** | `c7i-flex.large` (or any 2 vCPU / 4 GB+ type; avoid `t2.micro`/`t3.micro` for Windows because it is very slow) |
| **Key pair** | Create new key pair → **Type: RSA**, **Format: `.pem`** → download and store it safely |
| **VPC / Subnet** | Default VPC, a **public** subnet |
| **Auto-assign public IP** | **Enable** |
| **Security group** | Create new (see Step 2) |
| **Storage** | 30 GiB gp3 (default) |

> **Key pair notes**
> - You **must** select a key pair. Without one, the Windows password cannot be decrypted.
> - Use **RSA**. Windows password decryption does not work with ED25519 keys.
> - AWS lets you download the `.pem` **only once**. Never commit it to Git (`*.pem` in `.gitignore`).

Click **Launch instance**, then wait until **Status checks show 2/2 passed**. Windows takes longer to boot than Linux (about 5 to 10 minutes).

---

## Step 2: Security Group Rules (Inbound and Outbound)

A security group is a **stateful** virtual firewall attached to the instance. If inbound traffic is allowed, the reply traffic is automatically allowed out.

### Inbound rules

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| **RDP** | TCP | **3389** | **My IP** (recommended) | Remote Desktop access |
| HTTP | TCP | 80 | `0.0.0.0/0` | *Only if hosting a website* |
| HTTPS | TCP | 443 | `0.0.0.0/0` | *Only if hosting a website* |

- **Required:** RDP TCP 3389.
- Choose **My IP** as the source, not `0.0.0.0/0`. Open-to-world RDP gets brute-forced quickly.
- If your public IP changes (mobile data, dynamic ISP, different network), update the rule.
- HTTP/HTTPS are not needed for RDP. Add them only for web hosting.
- For temporary testing only, `0.0.0.0/0` on 3389 is acceptable. Tighten it afterwards.

### Outbound rules

| Type | Protocol | Port | Destination |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

- This is the **default**. Leave it as is.
- It matters for Fleet Manager: the SSM Agent needs **outbound HTTPS (443)** to reach AWS. If you restrict outbound rules, keep 443 open.

---

## Step 3: Network ACL (Check Only)

The default VPC uses a default Network ACL that allows everything. NACLs are **stateless**, so both directions must be allowed. Normally you do not need to change anything.

| Direction | Rule | Type | Port | Source/Dest | Action |
|---|---|---|---|---|---|
| Inbound | 100 | All traffic | All | `0.0.0.0/0` | Allow |
| Outbound | 100 | All traffic | All | `0.0.0.0/0` | Allow |

If you ever use a custom NACL, make sure of:

- Inbound TCP 3389 is allowed.
- Outbound TCP **1024-65535** (ephemeral ports) is allowed for the return traffic.
- Rules are evaluated in number order (lowest first). A lower-numbered Allow wins over a later Deny.

Also confirm the subnet's **route table** has `0.0.0.0/0 → igw-xxxxxxxx` (Internet Gateway). The default VPC has this.

---

## Step 4: Get the Windows Administrator Password

Windows does not use the `.pem` to log in directly. The password is generated by AWS and encrypted with your key pair's public key. You decrypt it with the private key (the `.pem`).

1. **EC2 → Instances** → select the instance → **Connect**.
2. Open the **RDP client** tab.
3. Click **Get password**.
4. **Upload private key file** and choose your `.pem` (or paste its contents).
5. Click **Decrypt password**.
6. Copy the values:
   - **Username:** `Administrator`
   - **Password:** the decrypted string

Notes:

- The password is not available for the first ~4 to 10 minutes after launch. If the console says it is not ready, wait and retry.
- If you launched **without a key pair**, the password cannot be decrypted. Relaunch with a key pair.
- Use the username `Administrator`, **not** your local PC username.
- Paste the password instead of typing it (long, with look-alike characters).

---

## Step 5: Connect with Remote Desktop (RDP)

1. On your PC press the Windows key and open **Remote Desktop Connection** (`mstsc`).
2. In **Computer**, enter the instance's **public IPv4 address** (or public DNS).
3. Click **Connect**.
4. When prompted, choose **More choices → Use a different account**.
5. Username: `Administrator`, Password: the decrypted password.
6. Accept the certificate warning (**Yes**). This is normal for a fresh instance.

> The public IP changes when you stop/start the instance unless you attach an **Elastic IP**. Always re-check the IP before reconnecting.

---

## The Problem I Faced

Everything above was configured correctly, but RDP still failed:

```
This computer can't connect to the remote computer.
Try connecting again. If the problem continues, contact the owner of
the remote computer or your network administrator.

Error code: 0x904
Extended error code: 0x7
```

---

## How I Diagnosed It

### 1. Checked AWS-side configuration (all correct)

| Check | Result |
|---|---|
| Instance state | Running, public IPv4 assigned |
| Security group inbound | RDP TCP 3389 allowed |
| Network ACL inbound / outbound | Allow all |
| Instance size | Large enough |
| Age of instance | ~20 minutes, so not "still booting" |

### 2. Tested the port from my PC

```powershell
Test-NetConnection <public-ip> -Port 3389
```

Result: `TcpTestSucceeded : True`

> **Gotcha:** this only proves the TCP handshake completes. It does **not** prove that a full RDP session will work. A firewall or proxy can accept the connection and drop the RDP traffic afterwards.

### 3. Read the error carefully

`0x904` appeared **before** the login prompt. That means it is a **network-level failure**, not a wrong password or a Windows problem.

---

## Root Cause

My PC was on an **office network** (`19.x.x.x`). The office firewall allowed the TCP handshake on 3389 but interfered with the actual RDP session, so RDP failed with `0x904`.

Ways to confirm this (any one):

- Connect via a **phone hotspot** and retry. If it works there, the office network is the cause.
- Try from another network or a VPN.

---

## The Solution: Fleet Manager

**AWS Systems Manager → Fleet Manager** gives a Remote Desktop session **inside the browser** through the AWS Console. It uses **outbound HTTPS (443)** only, so port 3389 and the office firewall are not involved.

Requirements:

1. **SSM Agent** on the instance (preinstalled on Windows Server AMIs).
2. An **IAM role** with the `AmazonSSMManagedInstanceCore` policy attached to the instance.
3. Outbound HTTPS (443) access from the instance (the default outbound rule already allows it).

---

## How Fleet Manager Works

**Normal RDP** (inbound to the instance, can be blocked):

```
My PC ──── port 3389 ────► Internet ────► EC2 Instance
        (office firewall may drop this)
```

**Fleet Manager** (the instance calls out to AWS):

```
EC2 Instance ── outbound HTTPS 443 ──► AWS Systems Manager
                                              ▲
                                              │ HTTPS 443
                                        My Browser (AWS Console)
```

1. The SSM Agent inside Windows starts and looks for permissions.
2. The **IAM role** gives the instance permission to talk to Systems Manager.
3. The agent connects **out** to AWS and registers itself as a **managed node**.
4. When I click Connect in the console, AWS sends my session through that existing connection.

> **Fleet** = a group of servers/instances managed together. **Fleet Manager** = the console to manage that group.
> `AmazonSSMManagedInstanceCore` is an AWS **managed policy** (not a role). It is attached **to** a role.

---

## Fleet Manager Setup, Step by Step

> Use the same Region as the instance (us-east-1).

### Part 1: Create the IAM role

1. **IAM → Roles → Create role**.
2. Trusted entity type: **AWS service**. Use case: **EC2**. Click **Next**.
3. Search `AmazonSSMManagedInstanceCore` and tick it. Click **Next**.
4. Role name: e.g. `EC2-SSM-Role` (any name works). Click **Create role**.

### Part 2: Attach the role to the instance

1. **EC2 → Instances** → select the instance.
2. **Actions → Security → Modify IAM role**.
3. Select the role and click **Update IAM role**.
4. Verify: **Security** tab shows the IAM role name.

### Part 3: Wait for registration

1. Wait **5 to 10 minutes**.
2. **Systems Manager → Fleet Manager**, then click the **refresh** icon.
3. The instance should show under **Managed nodes** with **Ping status: Online**.

If it does not appear:

- Confirm the role is attached (Part 2, step 4) and contains the `AmazonSSMManagedInstanceCore` policy.
- Confirm you are in the correct Region.
- **Reboot** the instance (**Instance state → Reboot instance**), then check again after ~5 minutes.
- Optional: use **Configure Default Host Management** (banner in Fleet Manager). It lets Systems Manager manage EC2 instances without an instance profile.

### Part 4: Connect

1. In Fleet Manager, tick the instance.
2. **Node actions → Connect → Connect with Remote Desktop**.
3. Authentication type: **Key pair**.
4. Paste the entire contents of the `.pem` file (from `-----BEGIN RSA PRIVATE KEY-----` to `-----END RSA PRIVATE KEY-----`) or use **Browse**.
5. Click **Connect**. The Windows desktop opens in the browser.

**Alternative:** choose *Username and password*, then use `Administrator` plus the password decrypted in Step 4.

---

## Troubleshooting Cheat Sheet

| Symptom | Likely cause | What to check / do |
|---|---|---|
| RDP times out | SG, NACL, route, or local network | SG has TCP 3389 from your IP, NACL allows, route table has IGW, run `Test-NetConnection` |
| `TcpTestSucceeded: True` but RDP fails (`0x904`) | Firewall/proxy drops the RDP session | Try hotspot/VPN, or use **Fleet Manager** |
| "Credentials didn't work" | Wrong user or password | User is `Administrator`; decrypt again; choose *Use a different account* |
| "Password not available yet" | Instance still initializing | Wait a few minutes; wait for 2/2 status checks |
| Black screen or hangs after connect | Windows still starting | Wait, or *Actions → Monitor and troubleshoot → Get instance screenshot* |
| Cannot decrypt password | No key pair, or non-RSA key | Must launch with an RSA key pair |
| Not visible in Fleet Manager | No role, wrong Region, agent not registered | Verify role and policy, Region, reboot, wait 10 minutes |
| RDP disabled inside Windows (rare) | Custom image or setting changed | Fix via SSM (below) |

Useful commands:

```powershell
# From your PC: check that the RDP port is reachable
Test-NetConnection <public-ip> -Port 3389
```

```powershell
# On the instance (via SSM): re-enable RDP if it was disabled
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

---

## Security Best Practices

- Do not leave RDP (3389) open to `0.0.0.0/0`. Restrict it to **My IP**, or delete the rule entirely once Fleet Manager works.
- Only open HTTP/HTTPS if the instance really serves web traffic.
- Keep the `.pem` private. Add `*.pem` to `.gitignore`. Never commit keys.
- Do not publish account IDs, public IPs, or keys in public repositories.
- Prefer Fleet Manager / Session Manager over exposing management ports to the internet.
- Use a strong Administrator password and consider creating a separate admin user.

---

## Cleanup and Cost Control

**Stop** does not stop all charges, because EBS storage is still billed. **Terminate** removes the instance and its root volume.

| | Stop | Terminate |
|---|---|---|
| Instance / Windows license hourly charge | Stops | Stops |
| 30 GiB EBS volume | **Still billed** | Deleted by default |
| Data | Kept | **Lost permanently** |
| Can restart | Yes | No |

Cleanup steps:

1. Copy any important files out of Windows first.
2. **EC2 → Instances → Instance state → Terminate instance**. If disabled, turn off termination protection first (*Actions → Instance settings → Change termination protection*).
3. **EC2 → Volumes**: delete any leftover `available` volumes.
4. **EC2 → Elastic IPs**: release any unused addresses.
5. Optional (free, but tidy): delete the security group, the IAM role(s), and the key pair.
6. Optional: turn off Default Host Management (Fleet Manager → Settings) if enabled.
7. After a few days, check **Billing → Bills** to confirm no unexpected charges.

---

## Key Takeaways

1. Windows uses **RDP (3389)**, Linux uses **SSH (22)**.
2. Launch Windows with an **RSA key pair**. It is needed to decrypt the Administrator password.
3. Security group: allow **inbound TCP 3389 from My IP**; keep the default **outbound allow-all**.
4. The default NACL already allows everything; custom NACLs must allow 3389 in and ephemeral ports (1024-65535) out.
5. `Test-NetConnection` success does **not** guarantee RDP works. Corporate firewalls can drop the RDP session.
6. Error `0x904` before the login prompt means a **network problem**, not credentials.
7. **Fleet Manager** fixes it by using outbound HTTPS 443 through the SSM Agent. It needs an IAM role with `AmazonSSMManagedInstanceCore`.
8. **Terminate** (not just Stop) to fully stop billing.

# EKS From Abhishek <br></br>
EKS is an aws managed service. In kuberenetes, mainly there are 2 components one is control plane and other is data plane.. we can also say master node to control plane and worker nodes to data plane and it's upto us or our organization requirement like how much master nodes and worker nodes are needed but usually having 3 master nodes and 3 worker nodes are preferable. <br></br>
Let suppose we say we don't need eks we create a cluster all by ourselves.. so for 3 master and worker node architecture..we first have to launch 6 ec2 instances 3 for master and 3 for worker then with the help of kubeadm first we have to configure apiserver, etcd, scheduler, control plane in masternodes, and then do the desired configurations and installations in worker nodes and then integarate or attached the worker nodes with master nodes.. it is a very time taking and tedious work and contains many error.. now a days kops is present in market through which we can create a cluster containing master and worker nodes but if any issue comes in apiserver, etcd, scheduler then it is very diffficult to debug and also for 100 or 1000 clusters it is a very difficult thing to debug and manage...so here's comes a concept of aws eks <br></br>
AWS EKS is a aws managed kubernetes control plane(master nodes)..like aws is creating the master node and desired configurations on its own.. we donn't need to worry about anything..aws manages all the things itself and there's a very little chance of error... It also make the process easy of intergration/joining master node with worker node.. there are 2 options of creating worker nodes.. first one is launchh an ec2 instances and second one is using fargate.. fargate is a serveless compute..it manages, scales the instances according to the need).. so eks automate the masternode and fargate auutomate the worker node and overall this architecture make a raboust procedure... we can also use ec2 instances instead of fargate but for ec2 instancess we have to connfigure extra things llikee ASG, Monitoring etc <br></br>
ok, now we want to deploy the application on eks.. We say we have cluster consisting of 3 master nodes and 2 worker nodes and on 1 worker machine our application is deployed/present in the form of pod as you can see in picture.. <br></br>
![Basic Architecture](WhatsApp%20Image%202026-10-01%20at%202.44.25%20AM.jpeg)
Now, who can access this pod/application? for accessing here comes the concept of Services and there are three types of service.. <br></br>
1. Cluster IP <br></br>
2. NodePort <br></br>
3. Load Balancer <br></br>
Updated architecture when services are added <br></br>
![Service Added in Architecture](WhatsApp%20Image%202026-10-01%20at%202.44.48%20AM.jpeg)
First we discuss the clusterIP, In case of clusterIP pod/application is accessable by all the other machines present inside the cluster (like in our case of 2 Master and 3 worker nodes, all of them can access the applicatio/pod because they all are in same cluster)
![Cluster IP](WhatsApp%20Image%202026-10-01%20at%202.45.06%20AM.jpeg)

Secondly we discuss about NodePort, in case of nodeport, application can be accessed from any of the (filledcircle)IP address as shown in figure.. The nodes M1,M2,W1,W2,W3 are actually the EC2 instances and people who have access to these EC2 instances Ip addresses are able to access the application/Pod.. Let suppose this complete cluster is presennt in a private subnet and people that are present in private subnet know the ec2instance/node ip.. so they can access the application/pod using nodeip and port as you can see in pic2 below<br></br>
![NodePort](WhatsApp%20Image%202026-10-01%20at%202.45.30%20AM.jpeg) <br></br>
![NodePort](pic2.jpeg)

Now we discuss about Load Balancer, Previously in nodeport we said people who have access to the EC2 ip addresses/Nodes are able to access the application but most of the time this is not the case.. Application or nodes are usually present inside the private VPC so only people from private subnet can access it but people from public subnet are unable to access the application in private subnet so in that case Load Balancer is used to access the application outside of the private subnet.. Load Balaner provides the public ip address (ELastic IP address) through which application inside the private subnet can be accessable by the users<br></br>
![Load Balancer](WhatsApp%20Image%202026-10-01%20at%202.45.45%20AM.jpeg)

But loadbalancer mode is very costly if we have 10000 applications/pods using services then structure is very complex and very costly<br></br>
As Loadbalancer usage is complex and costly so we come up with a new approach called ingress resource. <br></br>
Ingress bascially routes the traffic inside the cluster.. we create a yaml file for ingress resource in which we define if any user wants to access example.com/abc route its request to a service from where it then goes to pod... but ingress can't do anything itself.. users cannot sent request directly to ingress so for that purpose LoadBalncer is used which is configured by ingress controller and present in a public subnet..Load balancer is the security guard of the office who let the outside people enter in the building and ingress is the reciptionist like if a person wants to go in HR Dept receptionist guide him the way.. in the same way load balancer allow the user to enter in private subnet and ingresss route the traffic to their specified application<br></br>
Ingress resource can't do anything itself.. it's actually the ingress controller who do the actual task.. ingress resource is just an yaml file.. ingress controller looks for ingress resource (yaml-file) and based on that resource(yaml-file) the controller creates the Application load Balancer.. Many Load Balancers supports the ingress even many have their own ingress controller.. nginx have their own ingress controller.. Ingress controller is also called the ALB controller<br></br>
Let suppose there's an nginx controller that we deployed in a kubernetes cluster.. what this nginx controller do? it looks for the ingress resource and then create the nginx load balancer if load balancer is already created then configure that loadbalancer according to the rules mentioned in ingress resource(yaml-file) so load balancer can perform the actions that are mentioned in ingress resource<br></br>
![Ingress](WhatsApp%20Image%202026-10-01%20at%202.46.24%20AM.jpeg)<br></br>

bs aik cheez yaad rakho.. start may ingress controller create hoga..kaisey create hoga? ingress resource (yaml file) ko dekh kay... aur phir ye ingress controller aws ka load balancer configure karey ga.. ingress controller ka kaam sirf itna ha kay is nay AWS API call kr kay AWS load balancer banana ha...aur ye load balancer further request ko service tk le kay jaye ga...ye ingress resource aur controller wala kaam sirf shuru may aik hi dafa hoga.. jb AWS load balancer ban gaya/configure ho gaya phir is controller ki zaroorat nhi ha..
![controller](controller.png)<br></br>

aur ye bhi yaad rakhna kay ingress controller aur ingress resource kuberenetes world ki cheezein hain aur AWS ALB Aws world ki cheez ha tou in ko communicate karwaney say pehle oidc connecter provider url wala kaam karna parey ga(for more detail of this topic visit: https://github.com/abdullahjan007/oidc_rbac_irsa-in-kuberenetes-and-eks)..phir aik custom policy banani parey gi..aur hum phir aik role bna kay us may custom policy attach karein gay than us role ko iamserviceaccount kay sath attach karein gay <br></br>
![ALB](ALB.png)<br></br>

When one AWS service wants to communicate with another aws service we create the iam roles.. in the same way when we create a kubernetes pods we can attach/integrate the iam role with kubernetes service accounts so they can access/talk-to other aws services when needed<br></br>
if we want to deploy pod on custom namespaces other than default then we have to add the another fargate profile for this purpose<br></br>

# Implementation of eks <br></br>
1. saab say pehle apney system pay aws cli,kubectl aur eksctl install kro aur aws cli configure kro <br></br>
2. phir ye command use kr kay cluster bnao with fargate eksctl create cluster --name demo-cluster --region us-east-1 --fargate <br></br>
3. ab cluster ban gaya ha tou kubeconfig upate kro [command: aws eks update-kubeconfig --region us-east-1 --name my-eks-cluster ]<br></br>
kubeconfig kia ha? ab dekho tumharey pas 3 clusters hain dev-cluster, staging-cluster, prod-cluster.. tumharey kubectl ko pta hi nhi hoga kay us nay kis cluster say communicate karna ha.. tou kubeconfig kubectl ko 3 cheezein bataye ga.. first api server kahan ha, second kubectl nay authenticate kaise karna ha, third us nay kis cluster say communicate karna ha.. jb kubectl kay pas ye teeno cheezein hogi aur hum jb kubectl get pods likhein gay tou wo humey sahi result la kay de ga.. <br></br>
4. abhi hamarey pas jo fargate profile thi wo default namespaces kay sath thi...phir humney aik new fargate profile create ki with namespace game-2048 [command: eksctl create fargateprofile --cluster demo-cluster --region us-east-1 --name alb-sample-app --namespace game-2048] abhi namespace actual may create nhi ha.. bs sirf ye specify kia ha humney kay deployments is namespace may hogi... namespace ko baad may proper create karein gay yaml file kay sath (not cnfrm.. fargate profile aur namespace waley concept ko abhi aik dafa dobara dekhna ha aj)...<br></br>
5. phir fargate profile create karney kay baad namespace, deployment, service aur ingress resource create kia using this command: kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml <br></br>

is point pay mujhe aik issue aya.. mainey cli pay jab kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml ye command use ki tou mera namespace, deployment, service aur ingress resource ban gaye.. aur jb ma cli pay kubectl get pods kr rha hu pods bhi a rhy hain.. but jb ma ui pay gaya aur udher resources waley tab ma ja kay dekha tou koi pod, deployment wagera kuch bhi show nhi ho rha..us ki reason ye thi kay ui pay ma root user kay sath login hua va tha aur cli pay AbdJan waley iam user kay sath login tha is liye user mismatch ki wajha say ui pay kuch show nhi ho rha tha.. but cli pay saab kuch a rha tha...phir is issue ko access entry kay through resolve kia.. steps are given below: <br></br>

Access entry banao: <br></br>
a. Cluster demo-cluster-1 mein Access tab kholo <br></br>
b. Create access entry pe click karo <br></br>
c. IAM principal mein apna console wala user/role select karo <br></br>
d. Type: Standard <br></br>
e. Policy: AmazonEKSClusterAdminPolicy (ya sirf dekhne ke liye AmazonEKSViewPolicy), access scope Cluster <br></br>
f. Create karo, phir Resources page refresh karo <br></br>
ab scenario kia hua.. cli pay abdjan wala user tha aur ui pay root user tou technically mainey root user ko access entry deni thi but mainey ghalti kr di.. ma AbdJan waley user ko access entry de rha tha jis ki wajha say mujhe 2 aur errors aye.. first error is: "The specified access entry resource is already in use in this cluster" is error ko dekhney kay baad mainey ye steps kiye: <br></br>
a. Cluster ke Access tab mein neeche IAM access entries list mein apna principal dhoondo <br></br>
b. Us entry pe click karo <br></br>
c. Access policies section mein Associate access policy pe click karo <br></br>
d. AmazonEKSClusterAdminPolicy select karo, scope Cluster, aur Add policy karo <br></br>
e. Resources page refresh karo <br></br>
ye uper waley steps kartey hue bhi mainey yehi ghalti ki.. AbdJan waley user ko select kia.. jis ki wajha say mera issue resolve na hua.. phir claude nay mujhe bola kay aws sts get-caller-identity kr kay cli pay apna user dekh aur ui may right-top-corner pay jidher Account ID likhi hoti ha udher apna user dekh.. ab jb dekha tou wohi mismatch UI pay root user aur cli pay AbdJan...phir claude ka jo response tha wo ma neechey share karta hu<br></br>
Yehi masla hai. Console mein tum root user se login ho, aur tumhara access entry sirf user/AbdJan ke liye hai. Root ka ARN alag hota hai, isliye Kubernetes root ko nahi pehchanta. <br></br>

Fix: Root ke liye access entry banao <br></br>

Tumhare terminal ki identity (user/AbdJan) ke paas cluster admin access hai, to terminal se hi kar do: <br></br>

aws eks create-access-entry --cluster-name demo-cluster-1 --region us-east-1 --principal-arn arn:aws:iam::3********9:root <br></br>

aws eks associate-access-policy --cluster-name demo-cluster-1 --region us-east-1 --principal-arn arn:aws:iam::3********9:root --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy --access-scope type=cluster <br></br>

Phir console mein Resources page refresh karo (1-2 minute lag sakte hain). <br></br>

Console/UI se karna ho to: Access tab, Create access entry, IAM principal mein arn:aws:iam::3********9:root paste karo, Standard type, aur AmazonEKSClusterAdminPolicy (scope: Cluster) attach karo. Pehle jo “already in use” error aaya tha wo AbdJan wale ARN pe tha, root pe nahi, to ab chalna chahiye. <br></br>

is tarha say mera ye wala issue resolve ho gaya <br></br>

6. phir is kay baad oidc (open ip connector) connect kia with this command:[eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve] ab ye kaam kyu kia.. samjho... ALB controller nay ingress resource dekh kay AWS ALB configure karna ha.. ab AWS ALB aws world ki cheez ha aur ALB controller kubernetes world ki cheez ha.. so, kubernetes world ki ccheez nay aws world ki cheez use karni ha tou oidc kay through ye dono worlds connect hogi aur phir role baney ga jo service account kay sath communicate karey  ga (for more detail of this topic visit: https://github.com/abdullahjan007/oidc_rbac_irsa-in-kuberenetes-and-eks)<br></br>
7. phir is kay baad aik custom policy banai [command: aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json]
aur then role ko serviceaccount kay sath attach kia using this [command: eksctl create iamserviceaccount --cluster=<your-cluster-name> --namespace=kube-system --name=aws-load-balancer-controller --role-name AmazonEKSLoadBalancerControllerRole --attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy --approve]
8. abhi tk oidc connection ho gaya ha... policy ban gayi ha.. role service account kay sath attach ho gaya ha.. ab hum actual ALB controller install karein gay aur helm chart ko use karein gay ALB controller install karney kay liye..commands are below: <br></br>
helm repo add eks https://aws.github.io/eks-charts <br></br>
helm repo update <br></br>
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=demo-cluster-1 --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller --set region=us-east-1 --set vpcId=<vpc-id> <br></br>
9. comtroller setup hogaya ha ye ab aws alb ko configure karey ga aur 5 min baad hum AWS load balanccer kholein gay tou hum running show ho rha ho ga.. phir hum jb us kay url ko browser pay kholein gay tb humey hamari deployed application mil jaye gi<br></br>

# IMP POINT<br></br>
1. alb controller or ingress controller actual may aik pod hi hota ha..aur ye cluster-level component ha tou ye usually us namespace may nhi hota jidher baqi application/pods hoti hain.. ye un say alaag namespace may hota ha most of the time<br></br>
2. jis tarha hum temporary access kay liye aws may role create kartey hain.. isi tarha temporary access kay liye hum eks may service accounts create kartey hain...aur phir role aur service account oidc kay through connect hotey hain <br></br>
# Q: what is fargate profile?<br></br>
Fargate profile EKS (Elastic Kubernetes Service) ka ek feature hai jo decide karta hai ke kaunse pods AWS Fargate (serverless compute) par chalein ge, EC2 worker nodes par nahi.<br></br>
Simple words mein:<br></br>
Aap ek profile banate ho jisme batate ho “is namespace (aur optionally in labels) wale pods Fargate par chalao”. Jab aise pod create hota hai, EKS automatically uske liye alag micro-VM bana deta hai. Aapko nodes manage, patch ya scale nahi karne parte.<br></br>
# is purey eks cluster ko karney may meray jo questions thay wo mainey aik document ki form may neechey explain kiye hain... un ko lazmi lazmi parhna for clearing the doubts<br></br>
# AWS EKS Practical — Fargate, Namespace, IRSA, IAM aur Helm Chart

## 1. Practical ka Overall Flow

Sab se pehle poori architecture ko samjho. Is diagram ko dekh kar tumhein samajh aayega ke application kahan deploy hoti hai aur AWS Load Balancer Controller AWS ke saath kaise communicate karta hai.

```text
AWS EKS Cluster
      |
      +-- game-2048 namespace
      |      +-- Deployment
      |      +-- Pods
      |      +-- Service
      |      +-- Ingress
      |
      +-- kube-system namespace
             +-- AWS Load Balancer Controller
                       |
                 ServiceAccount
                       |
                    IRSA/OIDC
                       |
                  AWS IAM Role
                       |
                    IAM Policy
                       |
              AWS APIs se ALB configure
```

### Is diagram ko kaise samjhein?

**game-2048 namespace:**

Yahan hamari application deploy hoti hai. Deployment Pods ko manage karta hai, Pods application run karte hain, Service Pods tak network access provide karti hai, aur Ingress application ke external HTTP/HTTPS traffic ko route karne ke rules define karta hai.

**kube-system namespace:**

Is namespace mein Kubernetes aur cluster se related system components run kar sakte hain. Hamare practical mein AWS Load Balancer Controller yahan run kar raha hai.

**AWS Load Balancer Controller:**

Jab hum application ke liye Ingress create karte hain, controller Ingress ko monitor karta hai aur configuration ke mutabiq AWS mein Application Load Balancer (ALB) create ya configure kar sakta hai.

**ServiceAccount → IRSA/OIDC → IAM Role → IAM Policy:**

Controller ko AWS APIs use karne ke liye permissions chahiye hoti hain. Kubernetes ServiceAccount controller ki identity hoti hai. IRSA aur OIDC ki madad se us identity ko AWS IAM Role ke saath associate kiya jata hai. IAM Policy define karti hai ke woh role AWS mein kya kar sakta hai.

> Important: ServiceAccount khud IAM Policy nahi hota. ServiceAccount Kubernetes ki identity hai, IAM Role AWS ki identity/permissions ka entry point hai, aur IAM Policy permissions define karti hai.

---

# 2. Fargate Profile aur Namespace

## Question 1: What is a Fargate Profile in AWS EKS?

### Answer

Fargate Profile EKS ko batata hai ke **kin Pods ko AWS Fargate par run karna hai**.

Simple example se samjho.

Tumhare paas ek office hai jahan different departments hain. Har department ke employees ko ek particular workspace assign kiya ja sakta hai.

Isi tarah:

* EKS Cluster = poora office.
* Namespace = office ka department.
* Pods = department ke employees.
* Fargate Profile = rule jo decide karta hai ke kin Pods ko Fargate par run karna hai.

Fargate Profile mein hum aam tor par do important cheezein define karte hain:

1. **Namespace selector:** Kis namespace ke Pods Fargate par run ho sakte hain.
2. **Label selectors (optional):** Us namespace ke andar kin labels wale Pods ko select karna hai.

For example, agar Fargate Profile `game-2048` namespace ko select karta hai, to is namespace ke matching Pods Fargate par schedule kiye ja sakte hain.

```text
EKS Cluster
    |
    +-- Fargate Profile
             |
             +-- Namespace: game-2048
                       |
                       +-- Matching Pods
                                |
                                +-- AWS Fargate
```

### Fargate ka faida kya hai?

Agar hum EC2 worker nodes use karte hain, to humein un nodes ki capacity aur infrastructure manage karna hota hai.

Fargate mein AWS selected Pods ke liye compute infrastructure manage karta hai. Humein un Pods ke liye EC2 worker nodes khud manage nahi karne parte.

**Yaad rakho:** Fargate Profile EKS cluster ko yeh nahi batata ke har Pod lazmi Fargate par run kare. Woh sirf matching rules define karta hai.

---

## Question 2: What is a Namespace in Kubernetes?

### Answer

Namespace Kubernetes cluster ke andar resources ko logically separate karne ka tareeqa hai.

Example:

```text
EKS Cluster
    |
    +-- game-2048
    |      +-- Deployment
    |      +-- Pods
    |      +-- Service
    |      +-- Ingress
    |
    +-- kube-system
    |      +-- System components
    |      +-- AWS Load Balancer Controller
    |
    +-- default
           +-- Other resources
```

Is example mein `game-2048`, `kube-system`, aur `default` alag namespaces hain.

Hum namespace use karke resources ko organize kar sakte hain. RBAC permissions aur resource quotas bhi namespace ke scope mein configure kiye ja sakte hain.

Namespace ko folder jaisa samjho: aik hi Kubernetes cluster ke andar different resources ko alag groups mein rakhne mein madad karta hai.

Lekin namespace apne aap mein separate EKS cluster nahi hota. Ye sab namespaces ek hi cluster ka hissa hain.

### Practical mein namespace kaise check karein?

Saare namespaces dekhne ke liye:

```bash
kubectl get namespaces
```

Ya short command:

```bash
kubectl get ns
```

Kisi particular namespace ke Pods check karne ke liye:

```bash
kubectl get pods -n game-2048
```

`-n` ka matlab `--namespace` hai.

---

## Question 3: Agar Fargate Profile `game-2048` namespace ke liye bana ho, to `kube-system` namespace ke Pods ka kya hoga?

### Answer

Agar Fargate Profile sirf `game-2048` namespace ko select karta hai, to `kube-system` ke Pods us profile ke selector se match nahi karte.

Iska matlab hai ke woh Pods **us Fargate Profile ki wajah se Fargate par schedule nahi honge**.

Ab un Pods ko run karne ke liye suitable compute capacity aur scheduling configuration honi chahiye. Agar cluster mein compatible EC2 managed node group ya doosri suitable compute capacity available hai, to Pods wahan schedule ho sakte hain.

```text
Fargate Profile
       |
       +-- game-2048 namespace
       |        |
       |        +-- Matching Pod -> Fargate
       |
       +-- kube-system namespace
                |
                +-- Is profile se match nahi karta
                         |
                         +-- Suitable compute capacity required
```

Yahan ek important baat hai: **Fargate Profile aur Namespace do different cheezein hain.**

* Namespace resources ko logically organize karta hai.
* Fargate Profile matching Pods ke liye Fargate scheduling rules define karta hai.

Agar kisi namespace ka Pod kisi Fargate Profile se match nahi karta aur koi doosri suitable compute capacity bhi available nahi hai, to Pod `Pending` reh sakta hai.

---

# 3. AWS Load Balancer Controller, IAM aur IRSA

## Question 4: What is IRSA in AWS EKS?

### Answer

IRSA ka full form hai **IAM Roles for Service Accounts**.

IRSA ka purpose yeh hai ke Kubernetes ke andar chalne wali application ya controller ko AWS resources access karne ke liye AWS IAM permissions di ja saken.

Example ke taur par, AWS Load Balancer Controller ko AWS APIs use karni hoti hain taake woh ALB create, update ya manage kar sake.

Lekin controller ko permissions kaise milengi?

Is ke liye hum Kubernetes ServiceAccount ko AWS IAM Role ke saath associate karte hain.

```text
Kubernetes Pod
      |
      v
Kubernetes ServiceAccount
      |
      v
OIDC Identity
      |
      v
AWS STS
      |
      v
Temporary AWS Credentials
      |
      v
AWS IAM Role ki Permissions
      |
      v
AWS APIs
```

Is flow ko step-by-step samjho:

1. AWS Load Balancer Controller ka Pod Kubernetes mein run karta hai.
2. Pod ek particular Kubernetes ServiceAccount use karta hai.
3. EKS ki OIDC-based identity configuration ke zariye Pod ki identity AWS ke saamne verify ki ja sakti hai.
4. AWS STS us trusted identity ke liye IAM Role assume karne ki request process karta hai.
5. Agar trust configuration aur permissions sahi hon, to controller ko temporary AWS credentials mil sakte hain.
6. Controller un credentials ko use karke allowed AWS APIs call karta hai.

### IRSA kyun use karte hain?

Agar controller ko ALB manage karna hai, to usay AWS permissions chahiye hongi.

Hum IRSA ke zariye us controller ko required IAM Role dete hain, bina AWS access keys ko manually application ke code ya configuration mein hardcode kiye.

**Important:** IRSA mein OIDC identity token aur AWS temporary credentials do different cheezein hain. OIDC token identity prove karne mein madad karta hai, jabke AWS STS se milne wale temporary credentials AWS APIs authenticate karne ke kaam aate hain.

---

## Question 5: What is an OIDC Provider URL in EKS?

### Answer

OIDC ka full form hai **OpenID Connect**.

EKS cluster ka OIDC issuer URL ek identity issuer ko identify karta hai. AWS is issuer ko trust karne ke liye IAM OIDC Identity Provider configure kar sakta hai.

Simple example:

Socho ek organization hai jahan security guard ko verify karna hai ke koi person waqai organization ka authorized member hai.

Organization ki identity system ek proof issue karti hai. Guard us proof ko trusted identity system ke against verify karta hai.

Isi tarah EKS ka OIDC issuer Kubernetes workload ki identity ko represent karne mein madad karta hai. AWS IAM ki trust configuration decide karti hai ke is issuer se aane wali kaunsi identity ko particular IAM Role assume karne ki permission hai.

```text
EKS Cluster
     |
     v
OIDC Issuer URL
     |
     v
AWS IAM OIDC Identity Provider
     |
     v
IAM Role ki Trust Policy
     |
     v
Authorized Kubernetes ServiceAccount
```

### Kya sirf OIDC URL configure karne se har Pod ko AWS access mil jata hai?

Nahi.

OIDC provider configure karna sirf identity trust ka ek hissa hai. AWS access ke liye trust policy, ServiceAccount identity aur IAM Role permissions bhi sahi honi chahiye.

### OIDC Provider aur IAM Role ka kya relation hai?

OIDC Provider AWS ko batata hai ke kis identity issuer par trust kiya ja raha hai.

IAM Role ki trust policy define karti hai ke kaunsi trusted identity us role ko assume kar sakti hai.

IAM Policy define karti hai ke role assume karne ke baad us identity ko AWS mein kya karne ki permission hai.

---

## Question 6: OIDC, Okta, Keycloak aur LDAP kya hain?

### Answer

Yeh sab identity aur authentication ke concepts se related hain, lekin inka role bilkul same nahi hai.

**OIDC (OpenID Connect):**

Identity verify karne ka protocol hai. Applications aur services is ke zariye user ya workload ki identity ke baare mein information hasil kar sakti hain.

**Okta:**

Identity management platform hai. Organizations users ki authentication, Single Sign-On (SSO), aur access management ke liye use karti hain.

**Keycloak:**

Open-source identity and access management solution hai. Isay authentication, SSO aur identity federation ke liye use kiya ja sakta hai.

**LDAP (Lightweight Directory Access Protocol):**

Directory services mein information access karne ka protocol hai. Misal ke taur par, organization ke users aur groups ki directory se information access karna.

### Simple comparison

| Technology | Basic role                                                         |
| ---------- | ------------------------------------------------------------------ |
| OIDC       | Identity aur authentication information exchange karne ka protocol |
| Okta       | Identity management platform                                       |
| Keycloak   | Identity management solution                                       |
| LDAP       | Directory information access karne ka protocol                     |

Yaad rakho: OIDC ek protocol hai, jabke Okta aur Keycloak identity platforms hain. LDAP directory access ka protocol hai. Yeh ek doosre ke alternatives hona zaroori nahi; ek organization inhein saath bhi use kar sakti hai.

---

# 4. Custom IAM Policy, IAM Role aur Kubernetes ServiceAccount

## Question 7: What is a Custom IAM Policy?

### Answer

IAM Policy permissions define karti hai. Yani AWS mein kaun sa action allow ya deny hai aur woh kis resource par apply hota hai.

Example ke taur par AWS Load Balancer Controller ko ALB manage karne ke liye kuch AWS APIs call karni hoti hain.

Hum us controller ko required permissions dene ke liye IAM Policy use karte hain.

Policy ka simplified example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "elasticloadbalancing:DescribeLoadBalancers"
      ],
      "Resource": "*"
    }
  ]
}
```

Yeh sirf concept samjhane ke liye simplified example hai. Actual AWS Load Balancer Controller ke liye yeh policy akeli sufficient nahi hai. Us ke liye controller ki version aur requirements ke mutabiq official permissions policy use karni chahiye.

### Custom Policy kyun banate hain?

Hum permissions ko apni requirement ke mutabiq define kar sakte hain.

Misal ke taur par, agar kisi component ko sirf kuch AWS actions ki zaroorat hai, to usay unnecessary permissions dene se bachna chahiye.

Is concept ko **Least Privilege Principle** kehte hain: identity ko sirf woh permissions do jo us ke kaam ke liye zaroori hain.

---

## Question 8: What is an AWS IAM Role?

### Answer

IAM Role ek AWS identity hai jise trusted entity assume kar sakti hai.

Role ke saath permissions policies attach ki ja sakti hain. Jab authorized entity role assume karti hai, to woh us role ki permissions ke mutabiq AWS resources access kar sakti hai.

Example:

AWS Load Balancer Controller ko ALB manage karna hai. Hum ek IAM Role banate hain, us role ki trust policy mein authorized Kubernetes ServiceAccount ko allow karte hain, aur role ke saath required IAM Policy attach karte hain.

```text
AWS IAM Role
      |
      +-- Trust Policy
      |       |
      |       +-- Kaun Role assume kar sakta hai?
      |
      +-- Permissions Policy
              |
              +-- Role kya AWS actions kar sakta hai?
```

### Trust Policy aur Permissions Policy mein kya farq hai?

**Trust Policy:** Yeh decide karti hai ke role ko kaun assume kar sakta hai.

**Permissions Policy:** Yeh decide karti hai ke role assume karne ke baad kaun se AWS actions allowed hain.

Dono ka purpose different hai.

---

## Question 9: What is a Kubernetes ServiceAccount?

### Answer

Kubernetes ServiceAccount ek identity hai jo Kubernetes ke andar Pods ko di ja sakti hai.

Jab koi Pod create hota hai, to woh ek ServiceAccount use kar sakta hai. Is identity ko Kubernetes API ke saath interact karne ke liye bhi use kiya ja sakta hai, depending on the permissions configured.

AWS EKS mein IRSA use karte waqt ServiceAccount ko AWS IAM Role ke saath associate kiya ja sakta hai.

Example:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: aws-load-balancer-controller
  namespace: kube-system
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/AmazonEKSLoadBalancerControllerRole
```

Is example mein:

* `kind: ServiceAccount` batata hai ke hum Kubernetes ServiceAccount bana rahe hain.
* `name` ServiceAccount ka naam hai.
* `namespace: kube-system` batata hai ke ServiceAccount kis namespace mein hoga.
* `eks.amazonaws.com/role-arn` annotation us IAM Role ka ARN specify karti hai jise IRSA ke through associate karna hai.

`123456789012` example AWS account ID hai. Practical mein isay apne actual account ID aur role ARN se replace karna hoga.

**Important:** Sirf ServiceAccount create karne se AWS permissions automatically nahi milti. OIDC provider, IAM Role trust policy, Role permissions aur Pod ki ServiceAccount configuration bhi sahi honi chahiye.

---

## Question 10: IAM Policy, IAM Role aur ServiceAccount mein kya difference hai?

### Answer

In teenon ko alag samajhna bohat zaroori hai.

| Component                 | Kaam                                                                         |
| ------------------------- | ---------------------------------------------------------------------------- |
| Kubernetes ServiceAccount | Kubernetes ke andar Pod ki identity                                          |
| AWS IAM Role              | AWS identity jise trusted entity assume kar sakti hai                        |
| IAM Policy                | AWS actions ki permissions define karti hai                                  |
| OIDC Provider             | Trusted identity issuer ko AWS IAM ke saath configure karta hai              |
| AWS STS                   | Role assume karne aur temporary credentials issue karne mein madad karta hai |

Example:

Socho tum ek employee ho.

* **ServiceAccount:** Tumhari organization ke andar tumhari identity.
* **IAM Role:** Woh AWS role jo tumhari verified identity assume kar sakti hai.
* **IAM Policy:** Woh permissions jo batati hain ke tum kya kar sakte ho.
* **OIDC:** Identity verify karne ke process ka ek hissa.
* **STS:** Authorized role assume karne par temporary AWS credentials hasil karne ka mechanism.

Is liye ServiceAccount aur IAM Role ek hi cheez nahi hain. IRSA unke darmiyan trust establish karne ka mechanism hai.

---

# 5. Helm Chart

## Question 11: Why do we use a Helm Chart?

### Answer

Helm Kubernetes ke liye package manager hai.

Jaise Ubuntu mein packages install karne ke liye `apt` use karte hain, isi tarah Kubernetes applications ko package aur deploy karne ke liye Helm use kar sakte hain.

Kisi application ko Kubernetes mein deploy karne ke liye humein multiple YAML files ki zaroorat ho sakti hai, jaise:

* Deployment
* Service
* ServiceAccount
* ConfigMap
* Ingress

Agar hum har resource ko manually manage karein, to configuration maintain karna mushkil ho sakta hai.

Helm Chart in Kubernetes resources ki templates aur configuration ko ek package mein organize karta hai.

Example:

```text
Helm Chart
    |
    +-- Deployment template
    +-- Service template
    +-- ServiceAccount template
    +-- Other resource templates
    +-- values.yaml
```

`values.yaml` mein configurable values rakhi ja sakti hain. Helm in values ki madad se Kubernetes resource manifests generate karta hai.

### Helm use karne ke faide

1. **Easy installation:** Multiple resources ko ek Helm release ke through install kiya ja sakta hai.
2. **Reusable configuration:** Different environments ke liye values change ki ja sakti hain.
3. **Upgrades:** Existing Helm release ko upgrade kiya ja sakta hai.
4. **Rollback:** Supported release history ki madad se previous release par wapas ja sakte hain.
5. **Consistency:** Configuration ko templates ke through standardize kiya ja sakta hai.

### AWS Load Balancer Controller ke liye Helm kyun use karte hain?

AWS Load Balancer Controller ek Kubernetes controller hai jo AWS load balancers ko manage karta hai.

Is controller ko manually deploy karne ke bajaye Helm Chart se install karna convenient hota hai, kyun ke chart us ke Kubernetes resources aur configuration ko manage karne mein madad karta hai.

Lekin Helm Chart khud IAM permissions create karne ka automatic replacement nahi hai. IAM Role, permissions policy aur OIDC/IRSA configuration ko bhi sahi configure karna hota hai.

---

# 6. Helm Install Command aur ServiceAccount

## Question 12: Why do we specify the ServiceAccount name in the Helm command?

### Answer

AWS Load Balancer Controller ko Kubernetes mein run karne ke liye ek ServiceAccount chahiye hota hai.

Agar hum IRSA use kar rahe hain, to us ServiceAccount ko specific IAM Role ke saath associate kiya hota hai.

Ab jab hum Helm Chart install karte hain, to humein Helm ko batana hota hai ke controller ke Pods ke liye kaunsa ServiceAccount use karna hai.

Example:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

Yeh command samajhne ke liye hai. Isay apne actual Helm repository setup, EKS cluster name aur required chart values ke mutabiq run karna hoga.

### Command ko step-by-step samjho

**1. `helm install`**

Helm ko ek nayi release install karne ke liye kehta hai.

**2. `aws-load-balancer-controller`**

Yeh Helm release ka naam hai. Is se controller ke chart ka naam lazmi tor par same hona zaroori nahi.

**3. `eks/aws-load-balancer-controller`**

Yeh Helm chart ka reference hai. `eks` chart repository ka alias hai, jo pehle configure kiya gaya hona chahiye.

**4. `-n kube-system`**

Controller ko `kube-system` namespace mein install karne ke liye namespace specify karta hai.

**5. `--set clusterName=my-cluster`**

Controller ki configuration mein EKS cluster ka naam set karta hai. `my-cluster` ko actual cluster name se replace karna hoga.

**6. `--set serviceAccount.create=false`**

Helm Chart ko kehta hai ke naya ServiceAccount create na kare.

Hum yeh option tab use karte hain jab required ServiceAccount pehle se create kiya gaya ho aur hum usi ko reuse karna chahte hon.

**7. `--set serviceAccount.name=aws-load-balancer-controller`**

Helm Chart ko batata hai ke controller ke liye `aws-load-balancer-controller` naam ka ServiceAccount use karna hai.

### `serviceAccount.create=false` kyun set kiya?

Socho humne pehle hi ek ServiceAccount create kiya hai:

```text
ServiceAccount:
aws-load-balancer-controller
        |
        +-- IAM Role annotation
```

Is ServiceAccount ke annotation mein required IAM Role ARN configured hai.

Ab agar Helm Chart ko naya ServiceAccount create karne diya jaye, to chart ki settings ke mutabiq ek doosra ServiceAccount create ho sakta hai.

Agar controller ka Pod us doosre ServiceAccount ko use kare, to pehle wale ServiceAccount par configured IAM Role association controller ke liye use nahi hogi.

Is liye hum kehte hain:

```bash
--set serviceAccount.create=false
```

Yani: "Helm, naya ServiceAccount mat banao. Jo ServiceAccount pehle se bana hua hai, usay use karo."

Phir:

```bash
--set serviceAccount.name=aws-load-balancer-controller
```

Yani: "Controller ke liye isi naam ka existing ServiceAccount use karo."

### Agar `serviceAccount.create=true` ho to?

Agar chart ki configuration `serviceAccount.create=true` ho, to Helm Chart ServiceAccount create kar sakta hai. Is case mein chart ke values ke mutabiq ServiceAccount annotations, including IAM Role ARN, configure karna zaroori ho sakta hai.

Dono approaches possible hain:

* Pehle ServiceAccount manually create karo aur Helm mein `create=false` set karo.
* Helm ko ServiceAccount create karne do aur chart values mein required configuration do.

Important yeh hai ke **controller ka Pod usi ServiceAccount ko use kare jiske saath required IAM Role association configure ki gayi hai.**

---

# 7. Complete Practical Flow — Step by Step

Ab poore practical ko ek sequence mein samjho.

### Step 1: EKS Cluster

AWS EKS cluster Kubernetes control plane provide karta hai. Is cluster mein application resources aur controller resources deploy honge.

### Step 2: Application Namespace

`game-2048` namespace mein application ke resources deploy kiye jate hain:

```text
game-2048
    |
    +-- Deployment
    +-- Pods
    +-- Service
    +-- Ingress
```

### Step 3: Fargate Profile

Agar application ke matching Pods ko AWS Fargate par run karna hai, to Fargate Profile ke namespace aur optional label selectors configure karte hain.

### Step 4: AWS Load Balancer Controller

Controller ko Kubernetes mein install karte hain. Is example mein controller `kube-system` namespace mein run karta hai.

### Step 5: Kubernetes ServiceAccount

Controller ke liye ServiceAccount configure karte hain:

```text
kube-system
    |
    +-- aws-load-balancer-controller
```

### Step 6: OIDC aur IRSA

EKS OIDC provider aur IAM Role ki trust policy configure karte hain taake authorized ServiceAccount ki identity verify hone par role assume kiya ja sake.

### Step 7: IAM Role aur IAM Policy

IAM Role ki trust policy define karti hai ke kaun role assume kar sakta hai. IAM Policy define karti hai ke role ke paas kaun se AWS permissions hongi.

### Step 8: Helm Chart

Helm Chart se controller install karte waqt us ka namespace, cluster name aur ServiceAccount configuration sahi set karte hain.

### Step 9: Ingress aur ALB

Jab application ke liye suitable Ingress resource create kiya jata hai, AWS Load Balancer Controller usay observe karta hai aur apni configuration aur permissions ke mutabiq AWS mein ALB create ya configure kar sakta hai.

```text
User
  |
  v
AWS Application Load Balancer
  |
  v
Kubernetes Ingress rules
  |
  v
Kubernetes Service
  |
  v
Application Pods
```

Yeh traffic ka conceptual flow hai. Actual routing ALB target type, Ingress configuration, Service configuration aur controller settings par depend karti hai.

---

# 8. Quick Revision — Interview Questions

### Q1. Fargate Profile kya karta hai?

Fargate Profile define karta hai ke namespace aur optional labels ke mutabiq kin Pods ko AWS Fargate par schedule kiya ja sakta hai.

### Q2. Namespace kya hai?

Namespace ek Kubernetes cluster ke resources ko logically organize aur separate karta hai.

### Q3. Kya har namespace ka Pod Fargate par run hota hai?

Nahi. Pod ko suitable Fargate Profile se match karna hota hai, ya us ke liye koi doosri suitable compute capacity honi chahiye.

### Q4. IRSA kya hai?

IRSA, IAM Roles for Service Accounts, Kubernetes ServiceAccount ko AWS IAM Role ke saath associate karne ka mechanism hai.

### Q5. OIDC Provider ka kya kaam hai?

OIDC Provider AWS ko ek trusted identity issuer ke saath configure karta hai, jiske tokens ko IAM trust configuration ke mutabiq verify kiya ja sakta hai.

### Q6. AWS STS kya karta hai?

AWS STS temporary security credentials issue karne aur authorized entities ko IAM Role assume karne mein madad karta hai.

### Q7. IAM Role aur IAM Policy mein kya farq hai?

IAM Role ek identity hai jo trusted entity assume kar sakti hai. IAM Policy permissions define karti hai.

### Q8. ServiceAccount kyun chahiye?

ServiceAccount Kubernetes ke andar Pod ki identity provide karta hai. IRSA ke through isi identity ko AWS IAM Role ke saath associate kiya ja sakta hai.

### Q9. Helm Chart kyun use karte hain?

Helm Chart Kubernetes resources ko templates aur configurable values ke zariye package, install aur manage karne mein madad karta hai.

### Q10. `serviceAccount.create=false` ka kya matlab hai?

Helm Chart ko naya ServiceAccount create na karne ka instruction deta hai. Isay tab use karte hain jab required ServiceAccount pehle se bana hua ho.

### Q11. `serviceAccount.name=aws-load-balancer-controller` kyun dete hain?

Taake Helm Chart controller ke liye specified ServiceAccount use kare, jiske saath required IAM Role association configure ki gayi ho.

### Q12. AWS Load Balancer Controller ko IAM permissions kyun chahiye?

Taake controller apni responsibilities ke mutabiq AWS APIs call kar sake, jaise ALB create, update aur manage karna.

---

# 9. Sab Se Important Concept

Poore practical ka central concept yeh hai:

**Kubernetes ServiceAccount identity provide karta hai → OIDC/IRSA trusted identity ko AWS IAM Role ke saath associate karte hain → IAM Role ki attached Policy AWS permissions define karti hai → controller authorized AWS APIs call karta hai.**

Aur doosri taraf:

**Helm Chart controller ko Kubernetes mein deploy aur configure karne mein madad karta hai → controller Ingress ko observe karta hai → configuration aur permissions ke mutabiq AWS ALB ko manage karta hai.**

Dono flows ek doosre se connected hain, lekin unka purpose different hai:

* Helm: Kubernetes application/controller installation aur configuration.
* ServiceAccount + IRSA: Kubernetes workload ki AWS identity aur authorization.
* IAM Role + IAM Policy: AWS mein trust aur permissions.
* Ingress + AWS Load Balancer Controller: Application traffic ke liye AWS load balancer configuration.

# ********************************************************
# SECRETS MANAGEMENT ON AWS <br></br>
Secrets management is a very important topic in aws and mostly secrets management questions are asked in interviews as well.. When we write ci/cd we have to deal with docker username, docker password, registery url, db username and passwords, these all are confidental data and we won't allow anyone to expose this.. so in order to make things secure we use three things in aws <br></br>
System Manager <br></br>
Secrets Manager <br></br>
HashiCorp Vault <br></br>

Now discuss when to use which one...
in case of docker image we need docker username, docker password and registery url.. username and registery url are secrets but not too confidential... so we can add these two secrets in systems manager... because secrets from system manager are easily accessable.. but when discuss about db passowords like things.... then we should go for secrets manager.. because in secret manager we can set a password rotate feature as well.. like rotate the passwords after 1 week.. so for most confidential data... secrets manager are very useful... in short, System manager is used for storing less sensitive information like registry url , docker username and Secret manager is used for storing the very sensitive information like DB pass , Docker  password.. We can also rotate the secrets as well in secrets manager...if we only use secrets manager then it is very costly so we use the combination of both secrets manager and system manager for storing the most confidential and less confidential secrets respectively <br></br>
When to use hashicorp vauult?
this system manager and secrets manager are aws managed services but hashicorp vault is not an aws managed service so if your orginzation works on hybrid cloud or multi cloud then you should go for hashcorp vault because it works on azure, aws, and gcp as well.. and it is an open source community and very secure secrets managed platform <br></br>
********************************
# Terraform from Abhsihek <br></br>
when we do terraform practical.. i login as an iam user AbdJan and fortunately my iam user has an admin access so i don't face any permission issue.. but if someone login with an iam user that don't have necessary permissions so he might face an issue while doing the practical.. that's why abhishek suggest kay first time do a practice with root user/account to avoid permission related issues <br></br>
Whenever we are going to create something new we first have to define the provider.. provider is basically in which we tell terraform to automate the infra on aws, or on azure or on gcp or on openstack, or on alibaba so for all this we have to first define the provider (not cnfrm) <br></br>

provider.tf: <br></br>
provider "aws" {  <br></br>
  <PROVIDER_ARGUMENTS>
  region   = "<region>" <br></br>
  access_key = "<access_key>" <br></br>
  secret_key = "<secret_key>" <br></br>
} <br></br>

provider block kuch is tarha ka dikhta ha but it is not a good prac kay access key aur secret key is tarha hardcode ki jaye.. so we simply give that access and secret key during aws configure command...an alternative approach is to create/define environment variable or tfrs file but it's a later topic <br></br>
we can also write every configuration in one file but it is a good thing to make separate files <br></br>
if we want to automate the things via terraform we first must know how things are created via UI.. like ager mainey EC2 instance terraform kay through banana ha tou mujhe pehle pta hona chahiye kay UI pay kaisey ma is ko banata hu kia neccesary things hain jo ma UI pay karta hu like ami select karta hu may, security group select karta hu.. ager ma nhi kru ga tou wo default select kr le ga..ye saab cheezein ager mujhe ui pay karni ati hogi tb hi ma easily terraform pay kr saku ga <br></br>
now in order to create something we write a resource block.. resource is something that creates an infra on our desisred provider like in our case it is aws <br></br>

main.tf: <br></br>
resource "aws_vp" "my_vpc"{ <br></br>
  cidr_block = "10.0.0.0/16" <br></br>
} <br></br>

in the above resource block we hardcode the cidr_block but the correct approach is to create a variables.tf file and refrence the value from their as you can see below:<br></br>

variable block may hum alaag say name = [value] nhi likhtey.. is may hum sirf resource ki configuration detay hain..name jo ha wo variable heading kay sath inverted commas may likha hota ha <br></br>
variables.tf: <br></br>
variable "cidr"{  <br></br>
  default = "10.0.0.0/16" <br></br>
} <br></br>

now my main.tf becomes <br></br>
main.tf: <br></br>
resource "aws_vpc" "my_vpc"{ <br></br>
  cidr_block = var.cidr <br></br>
} <br></br>
when we are writing the terraform code it is good practice to go to ui and see what necessary things we need to do inorder to create something.. like mainey subnet banana ha tou ma pehle ui pay jao ga aur dekhu ga kay subnet bananey kay liye mujhe kia kuch dena parey ga like vpc select karna parey ga, cidr range deni parey gi etc... so inshort keep ui as a reference as well <br></br>

main.tf: <br></br>
main.tf: <br></br>
resource "aws_vpc" "my_vpc"{ <br></br>
  cidr_block = var.cidr <br></br>
} <br></br>

resource "aws_subnet" "sub1" { <br></br>
  vpc = aws_vpc.my_vpc.id (yaha pay mainey wohi vpc select kia ha jo uper waley resource block may banaya ha <br></br>
  cider_block = "10.0.0.0/24" (is ko variable.tf may bhi define kr sakta tha... ye mainey is range (10.0.0.0/16) kay ander hi rakha ha <br></br>
  map_public_ip_on_launch=true <br></br>
} <br></br>

resource "aws_subnet" "sub2" { <br></br>
  vpc = aws_vpc.my_vpc.id (yaha pay mainey wohi vpc select kia ha jo uper waley resource block may banaya ha <br></br>
  cider_block = "10.0.1.0/24" (is ko variable.tf may bhi define kr sakta tha... ye mainey is range (10.0.0.0/16) kay ander hi rakha ha <br></br>
  map_public_ip_on_launch=true <br></br>
} <br></br>

abhi tk sirf vpc aur subnet blocks baney hain <br></br>

internet gateway bnaney ka simple tareeka ha bs pta hona chahiye kay kis vpc may banana ha <br></br>

resource "aws_internet_gateway" "igw"{ <br></br>
  vpc_id = aws_vpc.my_vpc.id (bs sirf define karna ha kay internet gateway kis vpc may banana ha ban jaye ga) <br></br>
} <br></br>

ab internet gateway tou ban gaya ha but routetable bhi tou banana ha naw vpc may jo traffic ko route karey ga from one point to another...like hamarey case may hum outbound wala kaam kr rhy hain.. hum kehtey hain kay subnet ya vpc kay ander jo kuch bhi ha wo internet gateway tk jaye tou us ko hum aisey define karen gay routetable may: <br></br>

resource "aws_route_table" "RT"{ <br></br>
  vpc_id = aws_vpc.my_vpc.id (saab say pehle btana ha kay kis vpc may route table banana ha) <br></br>
  route{ <br></br>
    cidr_block = "0.0.0.0/0" (means everything in subnet/vpc) <br></br>
    gateway_id = aws_internet_gateway.igw.id (internet gate way ki id) <br></br>
    (insort is route block may humney destination or target btaya ha kay all traffic of subet/vpc jo ha wo internet gateway tk jaye) <br></br>
  } <br></br>
} <br></br>

ab route tou bta diya ha route table ko kay us nay vpc kay ander all traffic ko internet gateway tk le kay jana ha but ye nhi btaya kay kis subnet say us nay all traffic ko internet gateway tk le kay jana ha..tou neechey hum subnet define karein gay jis ki traffic ko wo igw tk le kay jaye ga...UI may subnet association waley block may ja kay hum subnet ko select kartey hain aur terraform kay ander given below<br></br>

resource "aws_route_table_association" "rta1"{ <br></br>
  subnet_id = aws_subnet.sub1.id <br></br>
  rouute_table_id = aws_route_table.RT.id <br></br>
} <br></br>

resource "aws_route_table_association" "rta2"{ <br></br>
  subnet_id = aws_subnet.sub2.id <br></br>
  rouute_table_id = aws_route_table.RT.id <br></br>
} <br></br>

sidenote: default security group don't allow inbound rule, they only have outbounds rule, inbound rules are called ingress and outbound rules are called egress in terraform <br></br>

resource "aws_security_group" "mysg" { <br></br>
  name        = "custom-sg-terraform" <br></br>
  vpc_id      = aws_vpc.my_vpc.id <br></br>

} <br></br>
ingress { <br></br>
  description = "TLS from VPC" <br></br>
  from_port = 80 <br></br>
  to_port = 80 <br></br>
  ip_protocol = "tcp" <br></br>
  cidr_block = ["0.0.0.0/0"] <br></br>
} <br></br>

ingress { <br></br>
  description = "HTTP from VPC" <br></br>
  from_port = 22 <br></br>
  to_port = 22 <br></br>
  ip_protocol = "tcp" <br></br>
  cidr_block = ["0.0.0.0/0"] <br></br>
} <br></br>
egress{ <br></br>
  from_port = 0 <br></br>
  to_port = 0 <br></br>
  protocol = "-1" <br></br>
  cidr_block = ["0.0.0.0/0"] <br></br>
} <br></br>
tags = { <br></br>
  Name = "custom-sg-terraform" <br></br>
} <br></br>
} <br></br>
 ab s3 bucket bnani ha s3 bucket bananey ka simple scene ha.. simply aik unique bucket name rakho <br></br>
 resource "aws_s3_bucket" "example" { <br></br>
  bucket = "abdulla-s3-bucket-name-terraform-17102026" <br></br>
} <br></br>

is kay baad ec2 instance banana ha.. ec2 kay liye important things hoti hain ami select karna, security group select karna, subnet select karna kay kis subnet may ec2 hoga aur ec2 type select karna like t2.micro etc... aik aur important cheez ec2 banatey waqt option ata ha advance settings ka jis ko hum usually dekhtey nhi hain.. us advance settings waley option ka bilkul last point jo ha wo user data ka ha us may hum apney scripts wagera run kr saktey hain ya kuch installation wagera kr saktey hain.. like ma chahta hu kay jb mera ec2 instance run ho intially tou aik screen aye jis pay abdullah_king likha ho ya phir jb mera ec2 intially start ho tou us kay ander kuch tools already install ho tou is tarha ki cheezein ya script hum user data waley block may rakhtey hain... ab ager terraform kay through mainey ye script wagera run karna ho tou better option ye ha kay script kay liye alaag say file bna lo aur ec2 instance waley resource block may us file ko call kro... aik reminder ye script file encode honi chahiye base256 may.. tou is ko use karney say pehle base64encode llikhna ha jaisey may neechey likhu ga... <br></br>
resource "aws_instance" "webserver1"{ <br></br>
  ami = "ami-00498323523478" <br></br>
  instance_type = "t3.micro" <br></br>
  vpc_security_group_ids = [aws_security_group.mysg.id] <br></br>
  sunet_id = aws_subnet.sub1.id <br></br>
  user_data = base64encode(file("userdata.sh")) <br></br>
} <br></br>

resource "aws_instance" "webserver2"{ <br></br>
  ami = "ami-00498323523478" <br></br>
  instance_type = "t3.micro" <br></br>
  vpc_security_group_ids = [aws_security_group.mysg.id] <br></br>
  sunet_id = aws_subnet.sub2.id <br></br>
  user_data = base64encode(file("userdata1.sh")) <br></br>
} <br></br>

baqi sscript userdata.sh or userdata1.sh file may parey hain wo jb dekhna hoga tb abhishek ki github repo say dekh lena <br></br>
aik cheez aur jb mera ye script run hoga tou ye server ip show karey ga.. ab ye aisey show karey ga??  in ec2 we have something called metadata which stores all the data in a particular IP address which is 169.254.169.254 so with this we can get all the different type of data <br></br>

usually there are 3-4 types of load balancers but here we create an application load balancer <br></br>
ab scene ye hota ha kay load balancer banana easy ha like simply bta do kay load balancer banao us ki type or btao kay wo public hoga, private hoga ya internal hoga.. or kyu kay load balancer ka traffic kay sath kaam hota ha is liye security group define karna parta ha kay kia allow ha aur kia nhi.. aur load balancer multiple subnets may traffic route karta ha.. is liye subnet bhi dena/btana hota ha that's it as shown below: <br></br>
resource "aws_lb" "my_lb"{ <br></br>
    name = "mylb" <br></br>
    internal = false (means ye internal network load balancer nhi ha balkey public load balancer ha) <br></br>
    load_balancer_type = "applicaation" <br></br>
    security_groups = [aws_security_group.mysg.id] <br></br>
    subnets = [aws_subnet.sub1.id,aws_subnet.sub1.id] <br></br>
} <br></br>
jb hum load balancer banatey hain even ui kay through bhi tou humey target group define karna parta ha.. like hum load balancer ko btatey hain kay jb bhi koi call karey tou is target pay request send karna aur wo target phir agey request ko instance pay forward kar de ga.. jb hum ui kay through target group banatey hain tou hum name, port, protocol usually HTTP detay hain aur sath may btatey hain kay target group kis vpc may ha.. is kay ilawa healthcheck bhi hum target group may configure kartey hain<br></br>
resource "aws_lb_target_group" "mytg" { <br></br>
  name     = "mytg" <br></br>
  port     = 80 <br></br>
  protocol = "HTTP" <br></br>
  vpc_id   = aws_vpc.my_vpc.id <br></br>

  health_check { <br></br>
    path = "/" <br></br>
    port = traffic-port <br></br>
  } <br></br>
} <br></br>

abhi sirf target group bana ha.. but target group empty ha is kay ander kuch nhi ha.. tou ab hum apney instances ko is target group kay sath attach karein gay.. abhi kay liye hamarey 2 subnets aur 2 instances hain tou hum apni configuration ko 2 dafa likh dein gay for simplicity but usually loop ya count use hota for this multiple iteration..<br></br>
ab instance ko target groups may attach karney ka simple tareeka ha.. hum resource block may target group arn likhtey hain, instance id aur port likhtey hain.. so is say pta chal jata ha kay kis instance nay kis target group kay sath kis port pay attach hona ha <br></br>

resource "aws_lb_target_group_attachment" "attach1" { <br></br>
  target_group_arn = aws_lb_target_group.mytg.arn <br></br>
  target_id = aws_instance.webserver1.id <br></br>
  port = 80 <br></br>
} <br></br>

resource "aws_lb_target_group_attachment" "attach2" { <br></br>
  target_group_arn = aws_lb_target_group.mytg.arn <br></br>
  target_id = aws_instance.webserver2.id <br></br>
  port = 80 <br></br>
} <br></br>

abhi tk load balancer aur targret group ban gaya ha but ye apas may connect nhi hue abhi tk tou ab last step ye ha kay in ko connect karna ha apas may..(simply hum load balancer arn aur target group arn likh dein gay with necessary configurations tou kaam ho jaye ga) <br></br>

resource "aws_lb_listener" "listener" { <br></br>
  load_balancer_arn = aws_alb.myalb.arn <br></br>
  port = 80 <br></br>
  protocol ="HTTP" <br></br>
  (ye uper tk saari configuration load balancer ki hogayai ab neechey target group ki configuration add karein gay.. jis may hum define karein gay kay hamara target group request forward karta ha redirect karta ha ya kuch aur karta ha ) <br></br>
  default_action = { <br></br>
    target_group_arn = aws_lb_target_group.mytg.arn <br></br>
    type = "forward" <br></br>
  } <br></br>
} <br></br>

let supppose we want the output of load balancer dns name tou hum output wala block define kr dein gay.. output ki hum separate file output.tf bhi bna saktey hain.. kabhi kabhi organization hume ui ka access allow nhi karti aur hum nay kuch ips ya dns wagera dekhni hoti hain instances aur load balancers ki tou is case may hum output.tf files ka use kartey hain <br></br>
output "loadbalanerdns" { <br></br>
  load_balancer_dns = aws_lb.myalb.dns_name <br></br>
} <br></br>

# issues during practical of terraform<br></br>
issues naam/definition kay hi thay mostly like aws_route_table association tha, aws_route_table_subnet_association nhi tha.. isi tarha aws_lb tha aws_load_balancer nhi tha, isi tarha aws_lb_target_group_attachment tha.. baqi aur bhi chotey chotey issues thay like s3 bucket ki full permission nhi thi wo di.. loadbalancer same availablity zone may work nhi karta is liye subnet 1 ko alaag availablity zone may rakha aur subnet 2 ko alaag availabiliy zone may rakha... ec2 instance may jo secrurity group ko assign karnaey ki sahi key/command ye thi: vpc_security_groups_id = ... baqi isi tarha ki aur bhi choti choti mistakes thi wo prac kay sath resolve ho jayeein gi ya documentation dekh kay solve ho jayein gay, ya jb terraform ka full course kru ga tb ho jaye ga IA..... baqi apply kay baad url unreachable a rha tha tou target group dekha  us pay container unhealthy a rhy thay.. saab say pehle targret groups dekha kro.. containers unhealthy ho tou issue resolve kro.. issue ye tha kay simple http server wala script tha wo chal nhi rha tha phir apney instances may python 3 server wala code likha user_script may aur aur aik new line add ki user_data_replace_on_change = true is line ka kaam ye ha kay ye terraform apply pay saab kuch new nhi banaye gi sirf jo changings hain un ko remove/destroy kr kay new banaye gi.. (user_data_replace_on_change = true, taake script change hone par instance khud dobara ban jaye..Naye instances ban jayenge aur target group attachments bhi automatically update ho jayengi.) 
ye updated script ha: <br></br>
user_data = <<-EOF <br></br>
                #!/bin/bash <br></br>
                mkdir -p /var/www/site <br></br>
                cd /var/www/site <br></br>
                echo "Hello World from serverEC2 1" > index.html <br></br>
                nohup python3 -m http.server 80 > /var/log/webserver.log 2>&1 & <br></br>
                EOF <br></br>
# terraform prac wala code: <br></br>
# main.tf: <br></br>
resource "aws_vpc" "myvpc" { <br></br>
 cidr_block = var.cidr <br></br>
}
resource "aws_subnet" "mysubnet1" { <br></br>
 vpc_id = aws_vpc.myvpc.id <br></br>
 availability_zone = "us-east-1a" <br></br>
 cidr_block = var.subnt1_cidr <br></br>
} <br></br>
resource "aws_subnet" "mysubnet2" { <br></br>
 vpc_id = aws_vpc.myvpc.id <br></br>
 availability_zone = "us-east-1b" <br></br>
 cidr_block = var.subnt2_cidr <br></br>
} <br></br>

resource "aws_internet_gateway" "myigw" { <br></br>
 vpc_id = aws_vpc.myvpc.id <br></br>
} <br></br>

resource "aws_s3_bucket" "mys3"{ <br></br>
 bucket = "mybucket10-22-26" <br></br>
} <br></br>

resource "aws_s3_bucket_versioning" "mys3" { <br></br>
 bucket = aws_s3_bucket.mys3.id <br></br>

 versioning_configuration { <br></br>
  status = "Enabled" <br></br>
 } <br></br>
} <br></br>

resource "aws_route_table" "myrt" { <br></br>
 vpc_id = aws_vpc.myvpc.id <br></br>
 route { <br></br>
 cidr_block = "0.0.0.0/0" <br></br>
 gateway_id = aws_internet_gateway.myigw.id <br></br>
 } <br></br>
} <br></br>

resource "aws_route_table_association" "myrtsa1" { <br></br>
 subnet_id = aws_subnet.mysubnet1.id <br></br>
 route_table_id = aws_route_table.myrt.id <br></br>
} <br></br>

resource "aws_route_table_association" "myrtsa2" { <br></br>
 subnet_id = aws_subnet.mysubnet2.id <br></br>
 route_table_id = aws_route_table.myrt.id <br></br>
} <br></br>

resource "aws_security_group" "mysg1" { <br></br>
 vpc_id = aws_vpc.myvpc.id <br></br>
 ingress { <br></br>
 from_port = 22 <br></br>
 to_port = 22 <br></br>
 protocol = "tcp" <br></br>
 cidr_blocks = ["0.0.0.0/0"] <br></br>
 } <br></br>
 ingress { <br></br>
 from_port = 80 <br></br>
 to_port = 80 <br></br>
 protocol = "tcp" <br></br>
 cidr_blocks = ["0.0.0.0/0"] <br></br>
 } <br></br>
 egress { <br></br>
 from_port = 0 <br></br>
 to_port = 0 <br></br>
 protocol = "-1" <br></br>
 cidr_blocks = ["0.0.0.0/0"] <br></br>
 } <br></br>
} <br></br>
resource "aws_instance" "myinstance1" { <br></br>
    ami                         = "ami-0d97d7f07b25dd693" <br></br>
    instance_type               = "t3.micro" <br></br>
    subnet_id                   = aws_subnet.mysubnet1.id <br></br>
    vpc_security_group_ids      = [aws_security_group.mysg1.id] <br></br>
    user_data_replace_on_change = true <br></br>
    user_data = <<-EOF <br></br>
                #!/bin/bash <br></br>
                mkdir -p /var/www/site <br></br>
                cd /var/www/site <br></br>
                echo "Hello World from serverEC2 1" > index.html <br></br>
                nohup python3 -m http.server 80 > /var/log/webserver.log 2>&1 & <br></br>
                EOF <br></br>
} <br></br>

resource "aws_instance" "myinstance2" { <br></br>
    ami                         = "ami-0d97d7f07b25dd693" <br></br>
    instance_type               = "t3.micro" <br></br>
    subnet_id                   = aws_subnet.mysubnet2.id <br></br>
    vpc_security_group_ids      = [aws_security_group.mysg1.id] <br></br>
    user_data_replace_on_change = true <br></br>
    user_data = <<-EOF <br></br>
                #!/bin/bash <br></br>
                mkdir -p /var/www/site <br></br>
                cd /var/www/site <br></br>
                echo "Hello World from serverEC2 2" > index.html <br></br>
                nohup python3 -m http.server 80 > /var/log/webserver.log 2>&1 & <br></br>
                EOF <br></br>
} <br></br>

resource "aws_lb" "myalb" { <br></br>
 load_balancer_type = "application" <br></br>
 name = "myalb" <br></br>
 internal = false <br></br>
 ip_address_type = "ipv4" <br></br>
 subnets = [aws_subnet.mysubnet1.id, aws_subnet.mysubnet2.id] <br></br>
 security_groups = [aws_security_group.mysg1.id] <br></br>

} <br></br>

resource "aws_lb_target_group" "mytg" { <br></br>
 target_type = "instance" <br></br>
 protocol = "HTTP" <br></br>
 port = 80 <br></br>
 vpc_id = aws_vpc.myvpc.id <br></br>
} <br></br>

resource "aws_lb_target_group_attachment" "mytgas1" { <br></br>
 target_group_arn = aws_lb_target_group.mytg.arn <br></br>
 target_id = aws_instance.myinstance1.id <br></br>
} <br></br>

resource "aws_lb_target_group_attachment" "mytgas2" { <br></br>
 target_group_arn = aws_lb_target_group.mytg.arn <br></br>
 target_id = aws_instance.myinstance2.id <br></br>
} <br></br>

resource "aws_lb_listener" "mylb_listener" { <br></br>
 load_balancer_arn = aws_lb.myalb.arn <br></br>
 port = 80 <br></br>
 protocol = "HTTP" <br></br>
 default_action { <br></br>
 type = "forward" <br></br>
 target_group_arn = aws_lb_target_group.mytg.arn <br></br>
 } <br></br>
} <br></br>

# variables.tf: <br></br>
variable "cidr" { <br></br>
 default = "10.0.0.0/16" <br></br>
} <br></br>

variable "subnt1_cidr" { <br></br>
 default = "10.0.0.0/24" <br></br>
} <br></br>

variable "subnt2_cidr" { <br></br>
 default = "10.0.1.0/24" <br></br>
} <br></br>
# provider.tf <br></br>
terraform { <br></br>
  required_providers { <br></br>
    aws = { <br></br>
      source  = "hashicorp/aws" <br></br>
      version = "~> 6.0" <br></br>
    } <br></br>
  } <br></br>
} <br></br>

// Configure the AWS Provider <br></br>
provider "aws" { <br></br>
  region = "us-east-1" <br></br>
} <br></br>

# ******************************************************
# AWS Config <br></br>
It is used to identify the compliance and non-compliance of aws reources in your organization.. let suppose there's a rule in your company that detailed monitoring must be enabled for ec2 instances.. and we have 3 ec2 instances in our aws account.. if detailed monitoring is enabled for all 3 of them then we can say they are in compliance with organization and if detailed monitoring is not enabled then we can say they are non-compliance with organization... ab sirf ye scene ec2 instance kay liye nhi ha...aik account may multiple resources hotey hain aur saab ko organization compliance kay according rakhna hota ha aur ye responsibility kis ki ha? ans is devops engineer.. ab devops engineer ye kaam kaisey karta ha.. devops engineer go to config in aws and configure a set of rules and integrate them with lambda functions.. like let suppose ager koi new ec2 instance baney ga ya update hoga tou aws config trigger karey ga lambda function ko aur lambda function may humney custom code likha hua ha jo check karey ga kay ye compliance kay according ha ya nhi ? ager hoga tou config may compliancce likha aye ga else non-compiance likha aye ga..  jb bhi koi issue hota ha saab say pehle hum cloudwatch pay ja kay checkk kartey hain us issue ko.. cloud watch is simply like seeing logs in case of on-prem<br></br>
during practical abhishek faced an issue.. us ka lambda function trigger nhi ho rha tha so wo cloudwatch pay gaya udher us nay log group open kia aur latest logs dekhey.. logs may timeout error a rha tha.. bydefault lambda function may timeout 3s pay set hota ha us ko humney increase kr kay 10s kr diya tou issue resolve ho gaya <br></br>
jb bhi koi issue hua karey cloudwatch kay log groups may ja kay latest logs dekh liya kro <br></br> 
# Practical of config from Abhishek video <br></br>
simple sa scene ha saab say pehle config kholo aur setting may jao aur udher recorder ko enable kro.. recorder basically wo cheez ha jo ap kay aws resources ko dekhey ga track karey ga like pehle in ki kia state thi aur ab kia state ha (inshort track karey ga current state bhi aur history bhi).. recorder ma option hota ha ya tou all resources pay is ko laga do ya sirf kisi specific resources pay.. phir jo resources ap nay select kiye ho gay recoreder un ki state ko track karey ga.. phir is kay badd rules pay ao aur apney rules define kro.. like recoreder sirf track kr rha ha state.. but ap nay rules define karney hain kay ager ye setting ho tou compliant aur ye ho tou non-compliant etc ab recorder resource ko track karey ga aur rules ki basis pay resources identify ho gay kay ya compliant kay according ha ya nhi... <br></br>
rules define kartey hue 2 cheezein ha ya tou hum aws managed rules select karein ya phir customn rules banaye (aik imp point, config sirf bataiye ga kay resource compliant ha ya nhi.. incasee ager resource non-compliant hoga tou config khud us ko compliant nhi karey ga ya resolve nhi karey ga.. config sirf non-cmpliant show kr de ga).. ab scene ye ga kay let suppose ma custom rule bnata kay jb bhi koi cheez compliant kay according na ho.. tou lambda ftn trigger ho aur wo lambda ftn dekh kay fooran cheez ko bta de kay ye compliant ha ya nhi..mujhe manually re-evaluate na karna parey...tou jb custom rule banatey ho lambda ftn kay through tou option hota ha kay ap nay apney ftn ko kaisey trigger karna ha tou us may hum usually select kr detay hain kay jb koi change ho resource may tb lambda ftn trigger ho.. isi tarha ye rule create kartey waqt lambda ftn arn required hota ha so it is better kay custom rule create karney say pehle lambda ftn create kr lein aur lambda may timeout ko increase kr kay 10s kr dein phir is lambda arn ko custom rule may add kr dein.. ab let suppose hamarey config nay multiple resources ya lambda ftn say communicate karna ha tou config may bydefault service-linked role ban jata ha jo config ki communication allow karwa deta ha <br></br>

mainey config ka aik practical gpt kay through kia tha us may scene ye tha kay aik security group ko check karey ga ager port 22 every user kay liye enable hogi tou non-compliant aur ager nhi enable hogi tou compliant.. is process may lambda function ka role ye tha kay kay jaisey hi security group non-compliant hota ha tou lambda ftn trigger hota ha aur us security group ko delete kr deta ha... ab lambda ftn event bus/bridge kay through trigger ho rha tha like aws config recoreder security group ko check karta tha aur change/update honey pay json eventbus ko bhejta tha aur event bus matching prefix kay through kuch check kr kay lambda ftn trigger karta tha aur lambda us security group ko delete kr deta tha..is tarha ka kuch scenario tha but i am not cnfrm <br></br>
AWS Config Rule: Detect karta hai ke resource COMPLIANT hai ya NON_COMPLIANT. <br></br>
Event bus: AWS Config ka event receive karta hai. Tumhare setup mein yeh default event bus hai. <br></br>
EventBridge Rule: Event ka pattern check karta hai. Agar restricted-ssh ka NON_COMPLIANT event match ho, to Lambda invoke karwata hai. <br></br>

# AWS Config + AWS Lambda Auto Remediation — Practical Lab

## Project Overview

Is project ka maqsad AWS mein Security Group ki public SSH access ko automatically remove karna hai, jab AWS Config us resource ko `NON_COMPLIANT` detect kare aur matching event EventBridge tak pohanche.

Hum AWS Config, IAM, AWS Lambda aur Amazon EventBridge use karenge.

### Architecture

```text
AWS Config
    |
    | Compliance Change Event
    v
Amazon EventBridge
    |
    | NON_COMPLIANT event
    v
AWS Lambda
    |
    | Check Security Group and tags
    v
EC2 Security Group
    |
    v
Public SSH Rule Removed
```

### Technologies Used

- AWS Config
- Amazon EC2 Security Groups
- AWS IAM
- AWS Lambda
- Amazon EventBridge
- Python 3
- Boto3

### Lab Configuration

| Setting | Value |
|---|---|
| AWS Region | `us-east-1` |
| AWS Config Rule | `restricted-ssh` |
| Lambda Function | `aws-config-ssh-remediation` |
| EventBridge Rule | `aws-config-ssh-remediation-rule` |
| Lab Security Group | `aws-config-lambda-lab` |
| Required Tag | `Lab=AWSConfigLambdaLab` |
| Target Port | TCP `22` |
| Public IPv4 CIDR | `0.0.0.0/0` |

**Important:** Yeh lab dedicated test Security Group ke liye hai. Production Security Groups par isay bina review ke use na karein.

---

## Step 1 — AWS Config Setup

Sab se pehle AWS Console open karein aur region `us-east-1` select karein.

1. AWS Console mein **AWS Config** open karein.
2. AWS Config ko setup karein.
3. Configuration Recorder enable karein.
4. Resource recording settings mein ensure karein ke `AWS::EC2::SecurityGroup` resource type record ho raha ho.
5. Agar AWS Config service-linked role create karne ka option aaye, to usay create karne dein.

### AWS Config Service-Linked Role kya hai?

AWS Config ko AWS resources ki configuration read karne aur unki changes track karne ke liye permissions chahiye hoti hain.

AWS Config ka service-linked role aam tor par yeh hota hai:

`AWSServiceRoleForConfig`

Yeh AWS Config ko uske authorized operations perform karne ki permission deta hai.

**Note:** Resource type record na ho to AWS Config Security Group ki configuration ko expected tareeqay se evaluate nahi kar payega.

---

## Step 2 — AWS Config Managed Rule Create Karna

Ab hum AWS Config mein ek managed rule create karenge jo public SSH access ko detect karega.

1. AWS Config → **Rules** open karein.
2. **Add rule** par click karein.
3. AWS managed rules mein `restricted-ssh` search karein.
4. Rule select karein.
5. Rule ka naam `restricted-ssh` rakhein, agar console is naam ko configure karne ka option de.
6. Configuration review karein.
7. Rule create karein.

### Rule ka purpose

Yeh rule un Security Groups ko detect karta hai jin mein SSH port `22` public IPv4 address `0.0.0.0/0` se accessible ho.

Example of an insecure inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `0.0.0.0/0` |

`0.0.0.0/0` ka matlab hai ke rule IPv4 ke tamam addresses se traffic allow karta hai.

SSH ko poore internet ke liye open rakhna security risk hai.

### Compliance status

AWS Config evaluation ke baad resources ki status yeh ho sakti hai:

- `COMPLIANT`
- `NON_COMPLIANT`
- `NOT_APPLICABLE`
- `INSUFFICIENT_DATA`

Agar Security Group public SSH allow kar raha ho to woh `NON_COMPLIANT` ho sakta hai.

---

## Step 3 — Dedicated Lab Security Group Create Karna

Ab hum ek dedicated Security Group banayenge jahan Lambda remediation ko test kar sakein.

1. AWS Console → **EC2** open karein.
2. **Network & Security → Security Groups** par jayein.
3. **Create security group** select karein.
4. Security Group name rakhein:

   `aws-config-lambda-lab`

5. Description likhein:

   `Dedicated lab Security Group for AWS Config Lambda remediation`

6. VPC select karein.
7. Lab tag add karein:

| Key | Value |
|---|---|
| `Lab` | `AWSConfigLambdaLab` |

8. Inbound rules mein test ke liye yeh rule add karein:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `0.0.0.0/0` |

9. Security Group create karein aur uski ID note karein.

Example:

`sg-0123456789abcdef0`

Yeh sirf example hai. Apni actual Security Group ID use karein.

### Security precaution

Is Security Group ko kisi production EC2 instance ke saath attach na karein. Public SSH rule sirf isolated lab mein test karna hai.

---

## Step 4 — Lambda Execution Role aur IAM Policy

Lambda ko Security Group read karne aur matching inbound rule remove karne ke liye IAM permissions chahiye hoti hain.

### 4.1 Lambda execution role

Lambda function create karte waqt basic execution role create karein, ya existing role select karein.

Basic execution role mein CloudWatch Logs permissions bhi honi chahiye, taake Lambda ke logs dekhe ja sakein.

### 4.2 Inline IAM policy

IAM → Roles mein Lambda execution role open karein.

**Add permissions → Create inline policy → JSON** select karein.

Neeche policy mein `ACCOUNT_ID` aur `LAB_SECURITY_GROUP_ID` ko apni actual values se replace karein.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeSecurityGroups",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    },
    {
      "Sid": "RemovePublicSSHFromLabGroup",
      "Effect": "Allow",
      "Action": [
        "ec2:RevokeSecurityGroupIngress"
      ],
      "Resource": "arn:aws:ec2:us-east-1:ACCOUNT_ID:security-group/LAB_SECURITY_GROUP_ID"
    }
  ]
}
```

Policy ka naam rakh sakte hain:

`AWSConfigLambdaLabRemediationPolicy`

### Policy explanation

**`ec2:DescribeSecurityGroups`**

Lambda ko Security Group ki configuration, tags aur inbound rules read karne deta hai.

**`ec2:RevokeSecurityGroupIngress`**

Lambda ko Security Group ke inbound rules remove karne ki permission deta hai.

**Least privilege**

Remediation permission ko sirf dedicated lab Security Group ke ARN tak restrict kiya gaya hai. Is se Lambda ke permissions ka scope limited rehta hai.

IAM policy save karne ke baad confirm karein ke yeh sahi Lambda execution role ke saath attached hai.

---

## Step 5 — AWS Lambda Function Create Karna

Ab remediation logic ke liye Lambda function create karein.

1. AWS Console → **Lambda** open karein.
2. **Create function** par click karein.
3. `Author from scratch` select karein.
4. Function name:

   `aws-config-ssh-remediation`

5. Runtime: Python 3, jaise Python 3.12 agar available ho.
6. Architecture: `x86_64`.
7. Permissions mein Step 4 wala execution role select karein.
8. Function create karein.

### 5.1 Environment variable configure karna

Lambda → Configuration → Environment variables open karein.

Yeh variable add karein:

| Key | Value |
|---|---|
| `LAB_SECURITY_GROUP_ID` | Tumhari actual lab Security Group ID |

Example:

```text
LAB_SECURITY_GROUP_ID=sg-0123456789abcdef0
```

Actual ID use karna zaroori hai.

### 5.2 Python remediation code

Lambda ke **Code** tab mein `lambda_function.py` open karein aur yeh code paste karein:

```python
import boto3
import os

ec2 = boto3.client("ec2")

LAB_SECURITY_GROUP_ID = os.environ["LAB_SECURITY_GROUP_ID"]

EXPECTED_TAG_KEY = "Lab"
EXPECTED_TAG_VALUE = "AWSConfigLambdaLab"


def lambda_handler(event, context):

    # Sirf configured lab Security Group ko inspect karo.
    response = ec2.describe_security_groups(
        GroupIds=[LAB_SECURITY_GROUP_ID]
    )

    security_group = response["SecurityGroups"][0]

    # Lab tag verify karo.
    tags = {
        tag["Key"]: tag["Value"]
        for tag in security_group.get("Tags", [])
    }

    if tags.get(EXPECTED_TAG_KEY) != EXPECTED_TAG_VALUE:
        return {
            "status": "skipped",
            "reason": "Lab tag verification failed"
        }

    revoked_rules = []

    # Inbound permissions inspect karo.
    for permission in security_group.get("IpPermissions", []):

        protocol = permission.get("IpProtocol")

        # Sirf TCP port 22 ko target karo.
        if protocol != "tcp":
            continue

        if permission.get("FromPort") != 22:
            continue

        if permission.get("ToPort") != 22:
            continue

        # Sirf public IPv4 CIDR 0.0.0.0/0 remove karo.
        public_ranges = [
            {"CidrIp": item["CidrIp"]}
            for item in permission.get("IpRanges", [])
            if item.get("CidrIp") == "0.0.0.0/0"
        ]

        if not public_ranges:
            continue

        ec2.revoke_security_group_ingress(
            GroupId=LAB_SECURITY_GROUP_ID,
            IpPermissions=[
                {
                    "IpProtocol": "tcp",
                    "FromPort": 22,
                    "ToPort": 22,
                    "IpRanges": public_ranges
                }
            ]
        )

        revoked_rules.extend(public_ranges)

    return {
        "status": "completed",
        "security_group_id": LAB_SECURITY_GROUP_ID,
        "revoked_public_ssh_rules": revoked_rules
    }
```

Code paste karne ke baad **Deploy** par click karein.

### Code kaam kaise karta hai?

1. Environment variable se Security Group ID read karta hai.
2. AWS EC2 API se us Security Group ki details retrieve karta hai.
3. Confirm karta hai ke required lab tag maujood hai.
4. Sirf TCP port 22 ke inbound rules inspect karta hai.
5. `0.0.0.0/0` wali public IPv4 SSH rule ko remove karta hai.
6. Result return karta hai.

### Important limitations

Yeh code sirf public IPv4 SSH rule ko remove karta hai. Yeh:

- IPv6 source `::/0` ko remove nahi karta.
- Port 22 ke doosre source CIDRs ko remove nahi karta.
- Kisi doosre Security Group ko target nahi karta, jab tak environment variable badla na jaye.
- Event ke andar diye gaye `resourceId` ko inspect nahi karta; yeh configured lab Security Group ID ko use karta hai.

Is liye yeh lab-specific remediation hai, general-purpose remediation function nahi.

---

## Step 6 — Lambda Test Event Create Karna

Ab verify karein ke Lambda ka code correctly execute ho raha hai.

1. Lambda function `aws-config-ssh-remediation` open karein.
2. **Test** section mein jayein.
3. Create new test event select karein.
4. Event name rakhein:

   `test-ssh-remediation`

5. Event JSON mein yeh paste karein:

```json
{}
```

6. Save ya Create par click karein.

Is test ke liye empty JSON kaafi hai kyun ke Lambda handler event payload ko use nahi karta.

---

## Step 7 — Lambda Execute Karna aur Result Check Karna

Ab **Test** button click karein.

Agar Lambda successfully execute ho aur public SSH rule maujood ho, to output kuch is tarah ho sakta hai:

```json
{
  "status": "completed",
  "security_group_id": "sg-0123456789abcdef0",
  "revoked_public_ssh_rules": [
    {
      "CidrIp": "0.0.0.0/0"
    }
  ]
}
```

Actual Security Group ID tumhari apni hogi.

### Successful execution ka matlab

- Lambda execute hui.
- Security Group read hua.
- Lab tag verify hua.
- Public SSH rule identify hua.
- Rule remove karne ki API call successful hui.

Agar output mein yeh ho:

```json
{
  "status": "completed",
  "security_group_id": "sg-0123456789abcdef0",
  "revoked_public_ssh_rules": []
}
```

To iska matlab ho sakta hai ke public SSH rule pehle hi remove ho chuka hai ya matching rule maujood nahi tha.

Agar test fail ho, to execution result aur CloudWatch Logs mein exact error check karein.

---

## Step 8 — EC2 Security Group mein Verification

Lambda test successful hone ke baad actual Security Group inspect karein.

1. EC2 → **Security Groups** open karein.
2. `aws-config-lambda-lab` select karein.
3. **Inbound rules** tab open karein.
4. SSH/TCP/22 rule check karein.

Expected result:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `0.0.0.0/0` — removed |

Agar yeh rule remove ho gaya hai, to manual Lambda remediation successful hai.

### AWS Config status verify karna

AWS Config → Rules → `restricted-ssh` open karein.

Evaluation results mein lab Security Group ki compliance check karein.

Expected result:

`COMPLIANT`

Evaluation update hone mein kuch waqt lag sakta hai.

**Yaad rahe:** Manual Lambda test ki success se yeh prove hota hai ke remediation code kaam karta hai. Is se abhi automatic EventBridge triggering prove nahi hoti.

---

## Step 9 — EventBridge Rule Create Karna

Ab AWS Config ke compliance change events ko Lambda se connect karein.

### 9.1 EventBridge rule

AWS Console → **Amazon EventBridge → Rules → Create rule**

Yeh details configure karein:

| Setting | Value |
|---|---|
| Name | `aws-config-ssh-remediation-rule` |
| Event bus | `default` |
| Rule type | Rule with an event pattern |
| Target type | AWS service |
| Target | Lambda function |
| Lambda function | `aws-config-ssh-remediation` |

### 9.2 Event pattern

Custom event pattern mein yeh JSON use karein:

```json
{
  "source": [
    "aws.config"
  ],
  "detail-type": [
    "Config Rules Compliance Change"
  ],
  "detail": {
    "configRuleName": [
      "restricted-ssh"
    ],
    "newEvaluationResult": {
      "complianceType": [
        "NON_COMPLIANT"
      ]
    },
    "resourceType": [
      "AWS::EC2::SecurityGroup"
    ]
  }
}
```

### Event pattern ki explanation

**`source: aws.config`**

Sirf AWS Config ke events match karega.

**`detail-type: Config Rules Compliance Change`**

Config rule ki compliance state change se related events match karega.

**`configRuleName: restricted-ssh`**

Sirf specified AWS Config rule ke events match karega.

**`complianceType: NON_COMPLIANT`**

Sirf non-compliant result wala event match karega.

**`resourceType: AWS::EC2::SecurityGroup`**

Sirf EC2 Security Group resource ke events match karega.

### 9.3 Lambda ko target configure karna

1. Target type mein `AWS service` select karein.
2. Target ke liye `Lambda function` select karein.
3. Function `aws-config-ssh-remediation` choose karein.
4. Rule create karne ke baad uska status `Enabled` verify karein.
5. Lambda ke **Configuration → Triggers** section mein EventBridge rule listed hone ki tasdeeq karein.

Agar console Lambda invocation permission add karne ka option de, to confirm karein ke EventBridge rule ko Lambda invoke karne ki permission mil rahi hai.

### 9.4 Automatic triggering ka important point

Ab architecture yeh hai:

```text
AWS Config
    |
    | Config Rules Compliance Change
    v
Amazon EventBridge
    |
    | Matching NON_COMPLIANT event
    v
Lambda: aws-config-ssh-remediation
    |
    | Lab tag and SSH rule check
    v
Public IPv4 SSH rule removal
```

Lekin sirf EventBridge rule create karne se Lambda automatically execute nahi hoti. AWS Config ko matching event generate karna hoga aur EventBridge ko us event ko match karke Lambda invoke karna hoga.

Agar Security Group pehle hi `COMPLIANT` hai, to matching `NON_COMPLIANT` event na aana normal hai.

AWS Config compliance events best-effort delivery par based hote hain, is liye event delivery ko metrics aur logs se verify karna zaroori hai.

### Verification checklist

- [ ] AWS Config recorder enabled hai.
- [ ] `AWS::EC2::SecurityGroup` recording enabled hai.
- [ ] `restricted-ssh` rule created hai.
- [ ] Lab Security Group par `Lab=AWSConfigLambdaLab` tag hai.
- [ ] Lambda execution role mein required EC2 permissions hain.
- [ ] Lambda code deployed hai.
- [ ] `LAB_SECURITY_GROUP_ID` environment variable set hai.
- [ ] Manual Lambda test successful hai.
- [ ] Public IPv4 SSH rule remove ho gaya hai.
- [ ] EventBridge rule enabled hai.
- [ ] Lambda trigger configured hai.
- [ ] EventBridge invocation aur Lambda logs verify kiye gaye hain.

---

## Final Learning Summary

Is practical mein humne yeh seekha:

1. AWS Config resources ko record aur evaluate karta hai.
2. Managed rule `restricted-ssh` public SSH exposure detect kar sakta hai.
3. IAM execution role Lambda ko limited EC2 permissions deta hai.
4. AWS Lambda Python code ke through remediation perform karti hai.
5. Environment variables configuration ko code se separate rakhte hain.
6. EventBridge AWS Config ke matching compliance events par Lambda invoke kar sakta hai.
7. Manual test aur end-to-end automatic remediation alag cheezein hain.
8. Compliance, invocation metrics aur CloudWatch Logs se automation verify ki jati hai.

### Future improvements

- Lambda ko event ke `resourceId` ke against validate karna.
- IPv6 SSH exposure ko bhi handle karna.
- CloudWatch alarms aur error monitoring add karna.
- Multiple Security Groups ke liye controlled remediation design karna.
- Production use se pehle unit tests, permissions review aur rollback strategy implement karna.

**Security reminder:** Public SSH rule ko internet ke liye open rakhna sirf isolated lab mein test karein. Production mein SSH access ko approved IP ranges, VPN, bastion host ya AWS Systems Manager ke through control karein.

# *******************************************************
# Load Balancer from Abhishek <br></br>
Load balancer basically traffic ko manage karta ha., health check monitiring karta ha, routing, TLS/SSL termination, aur session persistence karta ha.. like hamarey pas multiple applications hain.. aur traffic ko server pay divide karta ha takey load distribute ho aur kisi container/app pay burden na aye...Aur traffic hamesha equally divide ho, yeh zaroori nahi. Yeh selected algorithm, server capacity, active connections aur configuration par depend karta hai.<br></br>
jb hum likhtey hain linkedin.com tou request hamarey pas say ho kay linkedin kay kisi server kay pas jati ha udher request receive honey kay baad server response generate karta ha aur response wapis user kay pas jata ha.. ab dekhney may tou ye bilkul simple step ha but actual may ye requst taqreeban 7 different layers say ho kay jati ha.. saab say pehle request jati ha layer 7 pay jis ko hum application layer boltey hain idher decide hota ha protocal like http protocal kay through jaye gi ya ftp kay through ya sftp kay through.. is kay baad next layer (layer 6) ati ha presentation layer.. yaha pay decide hota ha kay request jo layer 7 say ayi ha us ko secure karney kay liye us pay SSL certificates ya TLS certificates add hotey hain.. phir is kay baad layer 5 hoti ha session layer is layer may aik session cookie generate hoti ha user aur server kay darmyaan (request aur response kay darmayaan) is session cookie may timestamp, ip wagera is tarha ki cheezein hoti hain.. phir is kay baad request jati ha layer 4 pay called transport layer.. ye boht important layer ha yaha pay request small chunks and packets may split hoti ha.. (Reason is: ager request bari ho tou response time ziada ho jaye ga).. is liye request is layer may small chunks aur packets may split ho jati ha.. phir us kay baad ati ha layer 3 network layer ye basically transport layer say aney waley chunks/packets/request ko route karti ha.. phir ye route packets agey jatey hain layer 2 pay jis ko data layer boltey hain is layer may samjh lo imagine kro koi switch hota ha jo route hui vi traffic ko receive karta ha aur phir ye request switch say ho kay agey jati ha wires/cables wagera pay jo hamarilayer 1 ha physical layer (YE OSI MODEL KA FLOW ABHISHEK NAY BTAYA HA AUR MUJHE CONFIRM NHI HA KAY YE SAHI HA YA NHI.. OSI MODEL KA FLOW AIK DAFA LAZMI CONFIRM KARNA HA BAAD MAY) <br></br>

Jb humney layer 7 pay load balancer use karna hota ha tb hum ALB ka use kartey hain.. jb hum nay layer 4 (transport layer) pay load balancer use karna hota ha tb hum NLB use kartey hain.. hum simple request bhejte hain like secure wagera nhi hoti request but jb wo ALB kay pas ponchti ha tou ALB us pay SSL offloading wagera karta ha aur secure kr kay server ko bhejta ha.. it can also perform rencrypt passthrough etc..is wajha say ALB costly hota ha but also slow bhi hota ha kyu kay ALB can intercept the HTTP request and decide the load balancing technique and decide which server to forward through the requuest.... so is sarey process may time lagta ha so is wajha say ye slow hotey hain there's a hop/stoppage in between..advance load balancing technique ALB may hoti hain<br></br>
Network LB works at layer 4 (transport layer) it is very fast, have low latency/delay..Network LB HTTP request ko intercept nhi karta as comapre ko ALB.. ye mostly game server, video streaming servers pay use hota ha..ye request ko ip:port kay through forward kaarta ha..it is at transport layer so it performs routing based on TCP/UDP packets instead of HTTP packets.. NLB can create sticky session.. like i am watching 10 hour long movie on youtube then all my request are going to one specific server<br></br>
Let suppose i am working in a company jo Virtual applications like VPN or Firewalls pay kaam kartey hain tou is scenario may humey GWLB use karna hota ha kyu kay humey highly secure aur encrypted pacckets server tk ponchaney hotey hain ye kaam GWLB kar sakta ha although ALB aur NLB bhi secure hotey hain but not as much as compare to GWLB <br></br>

# Load Balancer meri apni understanding <br></br>
load balancer ka asal kaam traffic manage krna hota ha..let suppose aik server ha us pay traffic a rhi ha..ok ha ab wohi traffic increase ho jaye tou us aik server pay both ziada load a jaye ga...is liye hum kia kartey hain multiple servers add kr detay hain tou traffic un multiple servers may divide ho jati ha aur divide karta kon ha? ans is load balancer...load balancer healthy servers dekhta ha aur traffic distribute karta ha.. ye unhealthy servers ko monitor karta ha aur un pay traffic distribute nhi karta... <br></br>

load balancer ki 3 types hain.. ager load balancer ka kaam traffic distribute karnaa hi ha tou 3 types ki zaroorat kyu pari? ans is teen different load balancers.. different type of traffic ko manage kartey hain... <br></br>

Saab say Pehle discuss kartey hain Application Load Balancer....works on layer 7 <br></br>

As name suggests, ye application level ki traffic ko manage karta ha... <br></br>

ye HTTP request ko intercept kr kay headers, qwery string, route wagera dekh leta ha is may 2 tarha ki routing hoti ha host based and path based... abhi let suppose aik ecommerce website ha aur us kay endpoints hain /products,/payments,/customers tou is may path based routing is tarha say hogi.. example.com/products load balancer http/https request ko intercept karey ga aur dekhey ga acha products pay jana ha tou product waley server pay bhej de ga aur host based routing is tarha hoti ha... <br></br>

products.example.com, payments.example.com <br></br>
 
Ab hum discuss kartey hain Network Load Balancer... works on layer 4 <br></br>

ab lazmi nhi ha hamari haar traffic ya haar request HTTP/ HTTPS based ho ya web browser may hi khulti ho.. kuch traffic TCP/UDP/SSH/DNS based bhi hoti hain... let suppose aik company ha un kay aik system ha kay wo temp control kr kay metrices apney db server may daal dein gay yaha pay koi web interface ya Http/https ki zaroorat nhi ha.. simply temp calculate hoga us kay baad TCP ya UDP request db may chali jaye gi... is tarha kay scenario may network load balancer use hota ha like multiple dbs ho gi aur both ziada data hoga jo haar nano second baad a rha hoga.. tou is scenario may network load balancer use hoga.. ab TCP/UDP/SSL/TLS wagera ko samjhatey hain.. <br></br>

TCP hota ha transmission Control Protocol is may three way handshake hota ha ye communication ka reliable source ha.. ye proper data receive honey kay baad acknowledgment bhi bhejta ha..ye databaserelated work kay liye use hota ha.. phir ata ha UPD protocol..ye User Datagram Protocol hota ha.. is may data bs bhej deta ha..receive ho ya na ho none of its concern.. ye live video streaming aur videos games wagera may use hota ha.. ab socho ap WhatsApp pay call kr rhy ho aur packets transfer ho gay phir acknowledgment aye gi phir new packets transfer ho gay.. tou boht laag aye ga call may isi wajha say video streaming ya video call may udp use hota ha jidher acknowledgment ki zaroorat nhi hoti.. <br></br>

phir ata ha TLS aur SSL (SSL ab purana ho gaya ha mostly ab TLS hi use hota ha).. <br></br>

ye basically security kay use hotey hain.. ager HTTP request pay TLS certificate laga kay bheju tou ye HTTPS ban jaye ga... ab ye certificates asal may hotey kia hain.. in ka exact concept confirm nhi pta but jitna pta ha wo explain karta..scene ye hota ha kay request ko encrypt kr kay aik certificate key add kr kay bheja jata ha.. load balancer us certificate key ki value deta ha aur decrypt kr kay server ko bhejta ha ye SSL/TLS termination hota ha.. <br></br>
 
Ab hum discuss kartey hain Gateway Load Balancer GWLB..works on layer 3 <br></br>
ab jaisey NLB aur ALB traffic ko manage kartey hain aur request ko backend servers tk forward kartey hain..GWLB ka kaam ye nhi ha.. ye thora different tareekey say work karta ha... let suppose meri aik application ha aur ma chahta hu kay traffic meri application tk ponchney say Pehle aik security check/firewall say ho kay aye takey ma check kr saku jo request/traffic meri application tk a rhi wo koi attack, unauthorized access, ya koi malware wagera tou nhi ha.. ab is traffic ko check karney kay liye sirf aik firewall ha ab let suppose both ziada traffic ha jo sirf aik firewall pay ja rhi aur us firewall pay burden ziada ho rha ha tou hum multiple firewalls add kr dein gay ab multiple firewalls tou hain but traffic ko kia pta kay us nay kidher jana ha tou is scenario may GWLB use hota ha jo traffic ko multiple firewalls pay forward karta ha..phir firewall traffic ko rules kay according check karta ha aur malicious traffic ko block kr deta ha aur sahi wali traffic ko agey application ki tarf forward kr deta ha... <br></br>
GWLB may traffic forwarding kay GENEVE protocol use hota ha jo UDP 6081 pay acccessable ha....GENEVE protocol basically packets encapsulation ka kaam karta ha... GWLB actual packets ko GENEVE wrap/encapsulate kr kay agey firewall tk bhejta ha (not cnfrm) <br></br>
is kay ilawa GWLB may aik feature GatewayLoadBalancer endpoint ka bhi ha.. ye AWS Private link kay through work karta ha.. let suppose meray pas 2 VPC hain aik VPC pay request a rhi ha jidher GatewayLoadBalancer endpoint para hua ha aur dusrey VPC may actual firewall pari hui ha.. tou GWLB endpoint request ko aik VPC say dusrey tk forwatd karey ga...in short 2 VPCs kay darmyaan communication ka kaam karey ga.. usually 2 VPC AWS Private Link kay through communicate kartey hain... <br></br>
phir GWLB may aik feature hota ha flow stickness ka ye imp cheez ha... <br></br>
saab say Pehle 2 cheezein samjho <br></br>
Stateless Flow Stickness and Stateful Flow Stickness.. <br></br>
Stateless Flow Stickness may hota ye ha kay jb jb new packet aye ga new connect establish hoga aur Stateful Flow Stickness basically connection establish karti ha aur record/track rakhti ha.. letsuppose aik request ayi abc source say aur us nay jana ha xyz destination pay..source ka port ha 123 destination ka port ha 456 aur protocol ha TCP.. tou ab jb Pehle dafa request ayi aik connection establish hua aur request server 1/firewall 1 pay gayi... ab jb jb dobara aisi request aye gi jis ka source abc, destination xyz, sourceip 123, destinationip 456, protocol TCP hoga tb tb GWLB new connection establish nhi karey ga balkey request ko same server1/firewall 1 pay bhej de ga ye flow stickness hota ha GWLB may aur is process ko hum statefil Flowstickness bhi keh saktey hain (not cnfrm).. <br></br>
stateless flowstickness may hota ye ha kay ye haar packet kay liye new connection bnata ha.. (not cnfrm) <br></br>

# CHATGPT say jo Load Balancer samjha ha us ka link <br></br>
https://github.com/abdullahjan007/AWS-Load-Balancers-and-types.git

# Practical Implementation of AWS ALB <br></br>
aj mainey ABL ki practical implementation ki.. saab say pehle aik VPC create kia with two availability zones...load balancer ko atleast 2 AZ required hotey hain reason is kay ager aaik AZ down ho jaye tou load balancer rrequest dusrey AZ pay bhej de.. aisa nhi ha kay Lb aik AZ may work nhi karta..aik availability zone may multiple servers ho saktey hain aur LB traffic un multiple servers pay distribute kr sakta ha but ager pura AZ hi vich ho gaya tou phir kia hoga is wajha say ye condition manadatory kr di ha kay LB kay liye atleast 2 AZ must ho... <br></br>
1. First of all we create VPC with 2 AZ have public and private subnet with public IP enable.. <br></br>
2. phir SG create kiye is VPC may jis may HTTP aur SSH ko allow at port 80 and 22 respectively.. <br></br>
3. then 2 EC2 instances banaye.. <br></br>
4. Phir target group create kia..(target group create kartey waqt jo custom VPC select kia tha us may 2 instances show ho rhy thay kyu kay us VPC may total thay hi 2 instances.. phir un instances ko register kia) <br></br>
LB may 2 important cheezein hoti hain one is Listner and other is target group.. listner is bascially jaha pay load balancer internet say aney wali traffic ko listen kartey ha and target group is basically destination.. like load balancer listner say sun'ney kay baad traffic ko respective target group pay forward karta ha.. <br></br>
Listener -> Load Balancer -> Target group (not cnfrm) <br></br>
5. Target group kay baad LB waley section may gaya aur create ALB pay click kia <br></br>
6. Phir name diya, VPC select kia, SG select kia, dono AZs select kia..  <br></br>
Target group tou ban gaya tha ab bari ati ha listner/routing ki.. <br></br>
7. Listner my target group add kia..(for better understanding ui may ja kay dekh lena) <br></br>
8. phir Manage Rules pay click kr kay Listner ka new rule add kia..(Rule is ager listner request may app2 ho tou request tg2 ko bhejni ha else tg1 ko bhejni ha.. is tarkeey say dono servers utilize ho gaye..2 alaag listners nhi bnaney parey....like is may path based routing hui kay ager http://baseurl/aapp2 ho tou request server 2/tg2 pay bhejna else request tg1/server 1 pay bhejna) <br></br>
phir 2 min baad saab kuch chalney laag gaya.. <br></br>
but meray case may aik issue a rha tha 503 bad gateway.. ab bad gateway ka scene ye hota ha kay request jati ha nginx kay through but backend server say response nhi ata backend unreachable hota ha tou it means meray ec2 instances ka issue tha.. pehle mainey sg, tg, instances check kiye saab kuch active and running tha but issue samjh nhi a rha tha.. tou phir ec2 instance ko select kia.. actions kay dropdown may monitoring and scheduling a rha tha us pay gaya udher system logs ya server logs a rha tha us pat click kia tou mujhe logs show honey laag gaye aur issue samjh gaya kay meri index.html wali files hi create nhi hui thi server pay phir wo files manually instances kay ander ja kay create ki.. tou us kaay baad mera issue resolve ho gaya aur mera load balancer sahi work karney laag gaya... <br></br>

# IMP baat <br></br>
aik vpc dusrey vpc say vpc endpoint kay through connect hota ha aur is cheez may kuch concept aws private link ka bhi ha is ko bhi aik dafa dekh lena <br></br>

# Cloud Migration Process <br></br>
Jb bhi bari companies nay cloud pay shift hona hota ha tou wo proper strategy aur steps kay sath migrate karti hain.. waisey tou migration kay 7 stages hain but 5 components ko zehan may rakhein jin kay ander ye 7 stages cover hotey hain.. <br></br>
Preperation <br></br>
Planning <br></br>
Migrate <br></br>
Monitor <br></br>
Optimize <br></br>
Ab preparation ka kaam kidher ata ha.. letsuppose aik company ha us nay cloud pay migrate karna ha tou saab say pehle dekho kay us organization may monolithic architecture use ho rha ha ya microservices wala.. ager microservices architecture use ho rha ha phir tou ok scene ha.. preperation wala step complete ho gaya but ager monolithic architecture ha tou pehle hum monolitic architecture ko microservices may convert karna parey ga preperation waley step may? and why there's a need to convert monolithhic into microservices? Reason is this is world of containers.. containers are simple and lightweight and multiple applications are managed in the form of pod/containers in kuberenets is liye prefer ye hota ha kay haar microservice aas a separate container work karey aur koi issue aye tou wo as separate container hi easily debugg ho <br></br>
Phir next thing ati ha planning..planning may hum 2 cheezein decide kartey hain..
first is..hum actually plan kartey hain kay hum nay migration ka process kitney phases ya kitney steps may complete karna ha..like ma aik example leta hu hamarey pas 200 microservices hain aur hum nay plan kia ha kay hum 10 phases may in services ko migrate karein ge.. ab let suppose in 200 may say 50 services aisi hain jo bojt complex/critical hain tou hum nay plan kia ha kay in complex services ko last phase ya phase8 may migrate karein ge.. phir 20 services aisi hain.. jis pay sari logic/working depend karti hai tou hum nay plan kia ha kay in services ko phase 1 may migrate karein ge...is tarha ki cheezein planning may ati hain.. <br></br>
Aur secondly, hum decide kartey hain planning may kay hum nay cloud migration ki konsi startegy ko choose karna ha from seven (Rehost, Replatform, Repurchase, Refactor/Rearchitecture, Relocate, Retire, Retain).. Ye all sevem strategies ko yaad rakhna zaroori nhi ha.. hum ye 7 strategies use nhi kartey aik sath.. sirf 1 ya 2 services use kartey hain migrate karney kay liye..<br></br>
Rehost: (ye saab say widely ha.. is may cost optimization boht kaam hoti ha kyu kay ma as it is on-prem say uthatey hain aur cloud pay rakh detay hain.. cloud ki best practices ko use nhi kartey like scalability, Multiple AZ etc)<br></br>
It simply means lift and shift..like on-prem say uthao aur cloud pay shift kro.. It requires a zero effort or minimal effort <br></br>
Replatform (ye Rehost hi ha type of but is may hum cloud ki best practices ko use kartey hain like aws humey recommend karta ha kay ye kro.. for cost optimization tou hum un practices ko use kartey hain )<br></br>
Ab aws pay shift kr rha hu tou mujhe aaws kay advantages bhi chahiye tou hum multi region AZ, multiple EC2 clusters is tarha kay feature use kartey hain for more scalability.. inshort jis platform pay shift kr rhy hain us ka advantage letay hain.. <br></br>
Refactor/Rearchitecture <br></br>
Jaisey on-prem pay hamari application monolithic thi.. usko humney microservices may convert kia tou insshort us ka hum nay architecture change kr diya aur jb architecture chaange hota ha tou wo latest aavailabe resources/technology kaay hisaab say change hota ha.. tou ye refaactor/rearchitecture tha <br></br>

Relocate: <br></br>
Ab letsuppose ma on-prem pay bare metal kubernetes use kr rha tha but cloud pay ja kay ma EKS use kr rha hu tou ye Relocate ha simple..Relocate is very expensive so we have to use it very carefully.. Reson for being costly is one we have move to cloud and secondly we change the platform completely..<br></br>

Retain: <br></br>
kuch apps/servicess hain jo boht secure hain.. boht confidenntial data ha aur hamari organization bolti ha kay is ko cloud pay move na kro for security reasons tou aisi apps ko hum on-prem hi rehney detay hain aur baqi cloud may jo servicess migrate kr di hain un ko aik gateway kay through securey is on-prem wali service say ccommunicate karwa detay hain <br></br>

Retire: <br></br>
kuch services aisi hain jis pay koi user ya traffic nhi a rhi ya jo useless ho chuki hain cloud pay shift honeyy kay baad tou un ko retire/remove kr detay hain during migration <br></br>

Repurchase: <br></br>
Let suppose you are using VMware and now you move to cloud and looking for similar platform to purhase.. repurchase is a very very less R used in cloud mmigration process.. <br></br>

Preparation aur Planning tou dekh liya (Preparation aur Planning one time thing ha aik dafa jb ye dono cheezein decide ho gayi then we move towards next step which is migration) .. migration one time step nhi ha.. ye loop wala step ha..let suppose hum nay planning may decide kia tha kay hum app ko 10 phases may migrate karein ge.. pehle 20 microservices pehle.. phir next 20 and so on.. tou ab jb 200 services migrate karein ge tou us ki proper testing aur monitoring hogi.. 2-3 months tk kay ye sahi perform kr rhi hain.. koi issue tou nhi a rha.. beta testing type cheez bhi check kr lein ge.. jb 2-3 months tk sahi monitoring ho jaye gi.. phir us kay baad next 20 microservices ko cloud pay migrate karein gay aur phir un ki montioring/beta testing karein ge for next 2-3 months and so on so forth...phir is saab kay baaad jo migration ki ha us ko evaluate karein gay kay migration say humey kia benefit hua cost effective analysis karein ge.. then cheezo ko apni evaluation kay according optimize karein ge... ye ha proper scene <br></br>

During migration of databases we have to be very cautios.. first things is database ka backup le lo kisi pre-prod environmentt pay incase kuch kharab ha tou users ko pre-prod wali database pay route kr do.. aur second is AWS ki self manages databases use kro.. let suppose local pay may mysql use kr rha hu.. aur database management may boht effort lagti ha tou cloud payn RDS use kr lo jo AWS ki apni managed database ha simple <br></br>
