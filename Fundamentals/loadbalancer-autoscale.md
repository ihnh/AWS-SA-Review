# Load Balancing, Auto Scaling and Launch Templates

## 1. Elastic Load Balancing (ELB)

A load balancer **evenly distributes incoming traffic across multiple EC2 instances**. This prevents server overload, supports **high availability**, and enables efficient **horizontal scaling**.

### Types of Load Balancers

| Type | Layer | Best for |
|---|---|---|
| **Application Load Balancer (ALB)** | 7 (HTTP/HTTPS) | Web apps, path/host-based routing, microservices |
| **Network Load Balancer (NLB)** | 4 (TCP/UDP/TLS) | Extreme performance, low latency, static IPs |
| **Gateway Load Balancer (GWLB)** | 3 (IP) | Third-party virtual appliances (firewalls, inspection) |
| **Classic Load Balancer (CLB)** | 4 and 7 | Legacy; not recommended for new workloads |

### How It Works

<img width="876" height="806" alt="image" src="https://github.com/user-attachments/assets/3460fda2-8987-4017-af40-d96460fc09c7" />

1. Users send requests.
2. The requests hit the load balancer.
3. The load balancer routes them to the **primary target group**.
4. If traffic exceeds the primary group's capacity, the load balancer activates the **secondary group** and distributes traffic evenly across all instances.

---

## 2. Elasticity and EC2 Auto Scaling

**Elasticity** means a system can scale **up or down based on demand**. EC2 instances achieve this through **EC2 Auto Scaling**, an AWS service that automatically adjusts the number of running instances based on real-time usage. This **reduces cost** and **prevents over-provisioning**.

### How It Works

<img width="582" height="480" alt="image" src="https://github.com/user-attachments/assets/f9a4c566-49a5-4c39-b820-81fea3df84c8" />

1. Users send requests.
2. Auto Scaling monitors demand (for example, through CloudWatch metrics).
3. If demand exceeds the capacity of existing instances, it **launches new EC2 instances**.
4. When demand drops, it **terminates the extra instances** to save cost.

---

## 3. Load Balancer vs Auto Scaling

*Think first before scrolling.*

<img width="1040" height="423" alt="image" src="https://github.com/user-attachments/assets/94e86dc0-5053-40d7-b745-8dbf6ab9f307" />

| | Load Balancer | Auto Scaling |
|---|---|---|
| **Purpose** | Distributes traffic across existing instances | Adds or removes instances based on demand |
| **Solves** | Uneven load, single points of failure | Too much or too little capacity |
| **Scaling type** | Doesn't scale anything itself | Horizontal scaling (out/in) |

**They work best together:** Auto Scaling changes the number of instances, and the load balancer spreads traffic across whatever instances currently exist.

---

## 4. Creating a Launch Template

**Objective:** Ensure instances can automatically scale up or down with demand, keeping the application highly available.

A **launch template** defines a reusable EC2 configuration (AMI, instance type, key pair, security group, user data and so on). When used with Auto Scaling, every new instance launches with **consistent settings**.

<img width="213" height="282" alt="image" src="https://github.com/user-attachments/assets/ab06c853-6d58-475a-a772-402c45f34439" />

**Navigate to:** EC2 Dashboard → Launch Templates → Create launch template

<img width="873" height="416" alt="image" src="https://github.com/user-attachments/assets/0d3a6b41-d1f0-42c3-9f08-a7598cddba78" />
<img width="681" height="322" alt="image" src="https://github.com/user-attachments/assets/1836fc2a-6c49-4c4c-82ce-bae8f5130120" />

### Configuration

1. Enter a **template name** and **description**. Select the option to receive **Auto Scaling guidance**.
2. Configure the AMI and instance type:

| Setting | Value |
|---|---|
| Amazon Machine Image | Amazon Linux 2023 AMI |
| Instance type | `t2.small` |

<img width="567" height="532" alt="image" src="https://github.com/user-attachments/assets/7c892584-34cb-44f9-a7d4-2231cd723f36" />

3. Configure the **key pair** and **firewall settings**, using the existing security group `default`.

<img width="312" height="181" alt="image" src="https://github.com/user-attachments/assets/9be6c3c3-5950-4c58-8374-940c0b890298" />
<img width="478" height="377" alt="image" src="https://github.com/user-attachments/assets/bc10b129-14cc-4363-bd3a-7bc7e5385001" />

---

## 5. Example Scenario: Auto Scaling Group Capacity

| Setting | Value | Meaning |
|---|---|---|
| **Minimum capacity** | 2 | At least two instances always run, for redundancy |
| **Desired capacity** | 3 | The number maintained during normal operation |
| **Maximum capacity** | 10 | The ceiling during high demand |

The Auto Scaling Group launches new instances when demand exceeds capacity and terminates instances when demand falls, **always staying within the minimum and maximum bounds**.

---

## Key Takeaways
- **ELB** = distributes traffic; **Auto Scaling** = adjusts instance count
- **Launch template** = the blueprint Auto Scaling uses to create instances
- **Min / Desired / Max** capacity define the Auto Scaling Group's limits
- Use **ALB** for HTTP/HTTPS, **NLB** for high-performance TCP/UDP, **GWLB** for network appliances
