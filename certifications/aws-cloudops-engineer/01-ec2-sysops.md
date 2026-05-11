# AWS EC2 Technical Reference: SSH & Placement Groups

This documentation covers essential configurations for Amazon EC2, focusing on connectivity troubleshooting and physical instance placement strategies.

## Table of Contents
1. [EC2 SSH Connectivity Troubleshooting](#1-ec2-ssh-connectivity-troubleshooting)
    * [Key Pair Permissions](#key-pair-permissions)
    * [Operating System Authentication](#operating-system-authentication)
    * [Network and Security Configuration](#network-and-security-configuration)
    * [Instance Health and Performance](#instance-health-and-performance)
2. [EC2 Placement Groups](#2-ec2-placement-groups)
    * [Comparison: Pros, Cons, & Boundaries](#comparison-pros-cons--boundaries)
    * [Use Cases & Key Takeaways](#use-cases--key-takeaways)
    * [Creating a Placement Group via AWS CLI](#creating-a-placement-group-via-aws-cli)
    * [Important Constraints](#important-constraints)

---

## 1. EC2 SSH Connectivity Troubleshooting
This section provides a technical guide to diagnosing and resolving common SSH connection issues when deploying new EC2 instances.

### Key Pair Permissions
The most common client-side error is **"Unprotected private key file"**. SSH requires the private key (`.pem` file) to have restricted permissions to prevent unauthorized access.
* **Requirement:** The file must be readable only by the owner.
* **Solution (Linux/macOS):** Run the following command:
    ```bash
    chmod 400 your-key-pair.pem
    ```
* **Windows Note:** When using PuTTY (legacy versions), you must convert the `.pem` file to `.ppk` using **PuTTYgen**.

### Operating System Authentication
Using the wrong username will result in **"Permission denied"** or **"Connection closed"** errors. The default username is determined by the AMI:

| AMI / Distribution | Default Username |
| :--- | :--- |
| **Amazon Linux 2 / 2023** | `ec2-user` |
| **Ubuntu** | `ubuntu` |
| **Debian** | `admin` |
| **CentOS** | `centos` |
| **RHEL** | `ec2-user` or `root` |
| **Bitnami** | `bitnami` |

### Network and Security Configuration
A **"Connection timed out"** error usually indicates that the network traffic is being blocked before it reaches the instance:
* **Security Groups (SG):** Ensure an Inbound Rule allows **TCP Port 22** from your specific Public IP.
* **Network ACLs (NACL):** Check that the subnet ACL allows inbound traffic on port 22 and outbound traffic on ephemeral ports (1024-65535).
* **Route Tables:** The subnet must have a route (`0.0.0.0/0`) pointing to an **Internet Gateway (IGW)**.
* **Public IP:** Verify the instance has a Public IPv4 or an Elastic IP assigned.

### Instance Health and Performance
* **CPU Utilization:** If the instance CPU load is at 100%, the SSH daemon (`sshd`) may fail to respond.
* **Status Checks:** Verify that the EC2 Console shows **"2/2 checks passed"**.
* **Initialization:** New instances may take a few minutes to start services; wait for the status to stabilize.

---

## 2. EC2 Placement Groups

An **EC2 Placement Group** is a logical configuration that determines how your EC2 instances are physically distributed across the underlying AWS hardware. Choosing the right strategy allows you to optimize for either network performance or high availability.

---

### 2. EC2 Placement Groups

1. **Cluster Placement Groups**
   * Groups instances physically close together within a single **Availability Zone (AZ)**.
   * **Goal:** Ultra-low network latency and maximum throughput.
   * **Best For:** HPC, Big Data, and tightly coupled node communication.

2. **Partition Placement Groups**
   * Divides the group into logical segments called "partitions." Each partition has its own set of racks.
   * **Goal:** Isolate hardware failures while allowing large-scale deployments.
   * **Best For:** HDFS, HBase, Cassandra, and Kafka.

3. **Spread Placement Groups**
   * Places each individual instance on a distinct physical rack with its own network and power.
   * **Goal:** Maximum reliability at the instance level.
   * **Best For:** Critical applications (e.g., primary and standby databases) that must be kept separate.

---

### Comparison: Pros, Cons, & Boundaries

| Feature | Cluster | Partition | Spread |
| :--- | :--- | :--- | :--- |
| **Network Latency** | Lowest | Moderate | Normal |
| **Throughput** | Highest (10Gbps+) | High | Normal |
| **Failure Isolation** | Low (Single Rack/AZ) | High (Partition level) | Highest (Instance level) |
| **Scale Limit** | Limited by AZ capacity | Hundreds of instances | **7 instances per AZ** |

---

### Use Cases & Key Takeaways

### Pros
*   **Performance:** Drastically improves speed for applications requiring frequent inter-node talk (Cluster).
*   **Resiliency:** Minimizes the "blast radius" of a hardware or rack failure (Spread/Partition).
*   **Cost:** Creating and using placement groups is **free**; you only pay for the instances.

### Cons
*   **Capacity Errors:** You may encounter "Insufficient Capacity" errors if AWS cannot find enough contiguous hardware to satisfy the placement logic.
*   **Rigidity:** You cannot simply move a running instance into a group; it must be stopped or re-launched from an AMI.

---

### Creating a Placement Group via AWS CLI

Using the AWS CLI allows for faster automation and integration into deployment scripts. To manage placement groups, you primarily use the `create-placement-group` command.

### 1. Create a New Group
To create a group, you must specify the **group-name** and the **strategy** (`cluster`, `partition`, or `spread`).

**Example: Creating a Cluster group**
```bash
aws ec2 create-placement-group \
    --group-name MyHighPerformanceCluster \
    --strategy cluster
```

---

### Important Constraints
1.  **Scope:** Placement groups cannot span across multiple **Regions**.
2.  **Naming:** The name must be unique within your AWS account for that specific Region.
3.  **Best Practice:** Launch all required instances in a group at the same time to ensure AWS can reserve the necessary physical capacity.
4.  **Migration:** To move an existing instance into a group, you must stop the instance and use the AWS CLI command `modify-instance-placement`, or create an AMI and relaunch it.
