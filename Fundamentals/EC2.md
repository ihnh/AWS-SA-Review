# Exercise: Launching a Web Server on EC2

**Goal:** Set up an EC2 instance that will launch a web server and host a website.

---

## Step 1: Choose the AMI and Architecture

An **Amazon Machine Image (AMI)** is the template (OS and preinstalled software) used to launch the instance.

Apply the following configuration from the dropdowns:

| Setting | Value |
|---|---|
| Amazon Machine Image | Amazon Linux 2023 AMI |
| Architecture | 64-bit (x86) |

<img width="1002" height="517" alt="image" src="https://github.com/user-attachments/assets/0fff4dc2-ef15-4624-8e6d-cac90d6155eb" />
<img width="847" height="482" alt="image" src="https://github.com/user-attachments/assets/458778be-86cf-48d2-b9a0-abe63919cd06" />

---

## Step 2: Select the Instance Type

The instance type defines the hardware the instance uses: **compute power, memory, storage and networking capacity**. Instance types are grouped into **families**, for example general purpose and compute optimized.

- **Instance type:** `t2.small`

<img width="807" height="167" alt="image" src="https://github.com/user-attachments/assets/175c9628-19c7-44e5-92a0-0523b3711401" />
<img width="477" height="432" alt="image" src="https://github.com/user-attachments/assets/91075317-74d4-4987-acd7-3d1503e57217" />

> **Note:** `t2.small` is not Free Tier eligible (`t2.micro` is, depending on your account), so it incurs a small hourly charge.

---

## Step 3: Create a Key Pair

A **key pair** lets us securely connect to the instance (for example over SSH). Select **Create new key pair** and fill in:

| Setting | Value |
|---|---|
| Key pair name | `WebServerEC2` |
| Key pair type | RSA |
| Private key file format | `.pem` |

<img width="227" height="103" alt="image" src="https://github.com/user-attachments/assets/db81ff51-b4ec-47df-b26b-e35851522b43" />

> **Note:** The private key downloads only once. Store it safely and never commit it to Git. Use `.pem` for OpenSSH (Linux/macOS) and `.ppk` for PuTTY.

---

## Step 4: Network Settings (Firewall / Security Group)

Network settings were configured according to company policy, so an existing security group is used.

- Select **Select existing security group**
- Security group: `default`

<img width="576" height="123" alt="image" src="https://github.com/user-attachments/assets/09cc0123-a9cc-49f8-bd54-798a3655a37a" />

> **Gotcha:** The default security group only allows inbound traffic from other members of the same group. For the website to be reachable from a browser, the group needs an inbound rule for **HTTP (port 80)**.

---

## Step 5: Storage

- No changes. The default root volume is used.

---

## Step 6: User Data (Advanced Details)

In **Advanced details → User data**, I uploaded a bash script (`bash.txt`). **User data** is a set of commands or a script that runs automatically **once, at first launch**, as the root user. Here it installs and starts the web server.

<img width="608" height="270" alt="image" src="https://github.com/user-attachments/assets/1a67bd49-b975-4df2-8f6c-384c9b46642e" />
<img width="441" height="402" alt="image" src="https://github.com/user-attachments/assets/c86e8855-a380-43d3-bd68-8baa7b89b490" />
<img width="246" height="108" alt="image" src="https://github.com/user-attachments/assets/976974c7-07ee-4200-ab80-966ffe66ef52" />

```bash
# Paste the contents of your user data script here
```

---

## Key Takeaways
- **AMI** = the OS template; **instance type** = the hardware size
- **Key pair** = secure access to the instance
- **Security group** = instance-level, stateful firewall
- **User data** = automation that runs at first boot

## Cleanup
- Terminate the instance when finished to avoid charges


