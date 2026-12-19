# Creating a Virtual Machine (EC2 Instance) in AWS

**Goal:** Create a subnet inside a VPC, then launch an EC2 instance into it and connect over SSH.

---

## Step 1: Review the VPC

Before creating the subnet, confirm which VPC it will live in.

<img width="241" height="356" alt="image" src="https://github.com/user-attachments/assets/eabb33aa-46f9-4f0a-a58a-10d9c878fc34" />

---

## Step 2: Create a Subnet

**Navigate to:** VPC console → **Subnets** → **Create subnet**

<img width="263" height="143" alt="image" src="https://github.com/user-attachments/assets/b2695905-b885-4853-a2fa-e7192208415a" />
<img width="312" height="83" alt="image" src="https://github.com/user-attachments/assets/533b6f47-618a-4c5e-a4da-a58f1ae4c064" />

| Setting | Value |
|---|---|
| VPC | |
| Subnet name | |
| Availability Zone | |
| IPv4 subnet CIDR block | `10.0.0.0/28` |

The subnet was created successfully.

> **Note:** A `/28` block has 16 addresses, but AWS reserves 5 in every subnet, leaving **11 usable IPs**. `/28` is the smallest subnet size AWS allows.

---

## Step 3: Launch an Instance in EC2

**Navigate to:** EC2 console → **Launch instance**

<img width="613" height="452" alt="image" src="https://github.com/user-attachments/assets/6f720a85-16b5-4208-9848-f3b889861731" />
<img width="495" height="392" alt="image" src="https://github.com/user-attachments/assets/25091e6d-34b1-489d-ab25-44a0fcba083f" />

| Setting | Value |
|---|---|
| Name | |
| AMI | |
| Instance type | |
| Key pair | Create a new SSH key pair |
| Network (VPC / Subnet) | The VPC and subnet created in Step 2 |
| Firewall | Allow **SSH** traffic from anywhere |

<img width="491" height="165" alt="image" src="https://github.com/user-attachments/assets/803784ae-8e30-41be-89f0-674163617a7f" />

> **Security note:** Allowing SSH from anywhere (`0.0.0.0/0`) is fine for a short practice exercise, but in real environments restrict port 22 to **your own IP** (select **My IP**).

> **Gotcha:** To connect over SSH, the subnet needs a route to
