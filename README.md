
# Lab: VPC with NACL (2 Public + 1 Private Subnet)

# Step 1: Create VPC

Name: VPC-NACL-LAB

CIDR: 10.0.0.0/16

# Step 2: Create Subnets

Create 3 subnets:

Public Subnet 1

CIDR: 10.0.1.0/24

AZ: ap-south-1a

Public Subnet 2

CIDR: 10.0.2.0/24

AZ: ap-south-1b

Private Subnet

CIDR: 10.0.3.0/24

AZ: ap-south-1a

# Step 3: Create Internet Gateway (IGW)

Name: IGW-NACL-LAB

Attach to VPC

# Step 4: Create Route Tables

Public Route Table

Name: RT-PUBLIC

Add route:

0.0.0.0/0 → IGW

Associate:

Public Subnet 1

Public Subnet 2

Private Route Table

Name: RT-PRIVATE

No internet route (or NAT if needed)

Associate:

Private Subnet

# Step 5: Launch EC2 Instances

2 Public Instances

Subnet: Public Subnet 1 & 2

Auto-assign Public IP: Enabled

1 Private Instance

Subnet: Private Subnet

No Public IP

# Step 6: Create NACL (Main Part)

Create NACL

Name: NACL-PRIVATE

Attach to VPC

# Step 7: Configure NACL Rules

Inbound Rules

Rule #	Type	Protocol	Port	Source	Allow/Deny
100	all traffic 	public subet 1 CIDR    ALLOW

*	ALL	ALL	ALL	0.0.0.0/0	DENY
*	
Outbound Rules

Rule #	Type	Protocol	Port	Destination	Allow/Deny

100 ALL TRAFFIC PUBLIC SUBNET1 CIDR  ALLOW

100	ALL	ALL	ALL	0.0.0.0/0	ALLOW

# Step 8: Subnet Association

Go to NACL → Subnet Associations

Select: Private Subnet

# Important Understanding (Very Important for Interview)


NACL is stateless

→ You must allow both inbound and outbound traffic

Works at subnet level, not instance level

Default NACL allows all, custom NACL is restrictive

# Optional Test

Try SSH into private instance via public instance (bastion)

Check:

ping private-ip
curl http://private-ip

