# Creating a Virtual Private Cloud (VPC)

**Goal:** Create a VPC that gives full control over the network configuration, including **subnets, route tables, and gateways**.

A **VPC** is a logically isolated virtual network inside AWS where you launch your resources (EC2, RDS, load balancers and so on). You choose the IP range, divide it into subnets, and control how traffic flows in and out.

---

## Step 1: Open the VPC Console

**Navigate to:** AWS Console → search **VPC** → **Create VPC**

<img width="983" height="447" alt="image" src="https://github.com/user-attachments/assets/98362464-61d0-4f6b-9438-3829259d4d5a" />

---

## Step 2: Configure the VPC

<img width="1423" height="397" alt="image" src="https://github.com/user-attachments/assets/8ef2488d-7f0e-4614-a239-7c1863fa8922" />

| Setting | Value |
|---|---|
| Resources to create | VPC only / VPC and more |
| Name tag | |
| IPv4 CIDR block | e.g. `10.0.0.0/16` |
| Number of AZs | |
| Public subnets | |
| Private subnets | |
| NAT gateway | None / 1 per AZ |

> **Tip:** Choosing **VPC and more** creates the subnets, route tables, and internet gateway for you in one step.

---

## Core VPC Components

| Component | What it does |
|---|---|
| **CIDR block** | The VPC's private IP range (for example `10.0.0.0/16`) |
| **Subnet** | A slice of the VPC's IP range that lives in **one Availability Zone** |
| **Route table** | Rules that decide where subnet traffic goes |
| **Internet Gateway (IGW)** | Connects the VPC to the internet (two-way) |
| **NAT Gateway** | Lets private subnets reach the internet **outbound only** |
| **Security group** | Stateful firewall at the **instance** level |
| **Network ACL** | Stateless firewall at the **subnet** level |

### Public vs Private Subnet
- **Public subnet:** its route table has a route to an **Internet Gateway** (`0.0.0.0/0 → igw-xxxx`)
- **Private subnet:** no direct route to the IGW; it uses a **NAT Gateway** for outbound access

---

## Key Takeaways
- A VPC is **regional**, and subnets are **AZ-specific**
- A subnet is "public" only because of its **route table**, not its name
- Use **multiple AZs** for high availability
- Security groups are **stateful**; NACLs are **stateless**


create a Virtual Private Cloud (VPC) that allows for control over your network configurations, subnets, routing tables, and gateways

<img width="983" height="447" alt="image" src="https://github.com/user-attachments/assets/98362464-61d0-4f6b-9438-3829259d4d5a" />

<img width="1423" height="397" alt="image" src="https://github.com/user-attachments/assets/8ef2488d-7f0e-4614-a239-7c1863fa8922" />
