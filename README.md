AWS Lab: VPC with NACL (2 Public + 1 Private Subnet)

# Step 1: Create VPC

Name: VPC-NACL-LAB

CIDR: 10.0.0.0/24

# Step 2: Create Subnets

Create 3 subnets inside the VPC:

Manager Public Subnet 1

CIDR: 10.0.0.0/26

AZ: ap-south-1a

Employee Public Subnet 2

CIDR: 10.0.0.64/26

AZ: ap-south-1b

Private Subnet

CIDR: 10.0.0.128/25

AZ: ap-south-1a

# Step 3: Create Internet Gateway (IGW)

Name: IGW-NACL-LAB

Attach it to the VPC

# Step 4: Create Route Tables

Public Route Table

Name: NACL-RT

Add Route:

0.0.0.0/0 → IGW

Associate with:

Manager Public Subnet 1

Employee Public Subnet 2

Private Route Table

By default, local route exists (no internet access)

Associate with:

Private Subnet

# Step 5: Launch EC2 Instances

# Manager (Public Instance)

Instance type: t2.micro

VPC: VPC-NACL-LAB

Subnet: Manager Public Subnet 1

Auto-assign Public IP: Enabled

Security Group: Allow ALL traffic (for lab only)

# Employee (Public Instance)

Instance type: t2.micro

Subnet: Employee Public Subnet 2

Auto-assign Public IP: Enabled

Security Group: Allow ALL traffic

# Private Instance

Instance type: t2.micro

Subnet: Private Subnet

Auto-assign Public IP: Disabled

Security Group: Allow ALL traffic

# Step 6: Connectivity Test (Before NACL)

SSH into Manager and Employee instances

From both instances:

ping <private-instance-ip>

You should be able to communicate because:

All are in same VPC

Security Group allows all traffic

# Step 7: Create NACL (Main Part)

Name: NACL-PRIVATE

Attach to: VPC-NACL-LAB

# Step 8: Configure NACL Rules (Stateless)

Associate this NACL with Private Subnet

Inbound Rules

Rule #	Type	Protocol	Port	Source	Action

100	All Traffic	ALL	ALL	10.0.0.0/26	ALLOW

110	All Traffic	ALL	ALL	10.0.0.64/26	ALLOW

*	ALL	ALL	ALL	0.0.0.0/0	DENY
*	
Outbound Rules

Rule #	Type	Protocol	Port	Destination	

100	All Traffic	ALL	ALL	10.0.0.0/26	ALLOW

110	All Traffic	ALL	ALL	10.0.0.64/26	ALLOW

*	ALL	ALL	ALL	0.0.0.0/0	DENY
  
# Step 9: Subnet Association

Go to NACL → Subnet Associations

Select: Private Subnet

# Step 10: Test After NACL

From Manager / Employee:

ping <private-instance-ip>

✔ Should work (allowed CIDR)

Try from outside or other CIDR → ❌ Denied

# Important Interview Points

NACL is stateless
→ You must allow both inbound and outbound

Works at subnet level
→ Not applied to individual instances

Rule priority matters
→ Lower number = higher priority

Default NACL = allow all

Custom NACL = deny by default

Security Group vs NACL

Security Group = stateful

NACL = stateless

Optional Advanced Test (Bastion Access)

From Manager instance:

ssh ec2-user@<private-ip>


Or:

curl http://<private-ip>
