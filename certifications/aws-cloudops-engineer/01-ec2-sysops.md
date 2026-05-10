# AWS EC2 Placement Groups

An **EC2 Placement Group** is a logical configuration that determines how your EC2 instances are physically distributed across the underlying AWS hardware. Choosing the right strategy allows you to optimize for either network performance or high availability.

---

## 🛠 Placement Group Types

### 1. Cluster Placement Groups
Clusters instances physically close together within a single **Availability Zone (AZ)**, often on the same rack.
*   **Goal:** Ultra-low network latency and maximum throughput.
*   **Best For:** High-Performance Computing (HPC), Big Data (Hadoop/Spark), and tightly coupled node communication.

### 2. Partition Placement Groups
Divides the group into logical segments called "partitions." AWS ensures that each partition has its own set of racks.
*   **Goal:** Isolate hardware failures while allowing large-scale deployments.
*   **Best For:** Large distributed workloads like HDFS, HBase, Cassandra, and Kafka.

### 3. Spread Placement Groups
Strictly places each individual instance on a distinct physical rack with its own network and power source.
*   **Goal:** Maximum reliability at the instance level.
*   **Best For:** Critical applications with a small number of instances (e.g., primary and standby databases) that must be kept separate.

---

## 📊 Comparison: Pros, Cons, & Boundaries

| Feature | Cluster | Partition | Spread |
| :--- | :--- | :--- | :--- |
| **Network Latency** | Lowest | Moderate | Normal |
| **Throughput** | Highest (10Gbps+) | High | Normal |
| **Failure Isolation** | Low (Single Rack/AZ) | High (Partition level) | Highest (Instance level) |
| **Scale Limit** | Limited by AZ capacity | Hundreds of instances | **7 instances per AZ** |

---

## 💡 Use Cases & Key Takeaways

### Pros
*   **Performance:** Drastically improves speed for applications requiring frequent inter-node talk (Cluster).
*   **Resiliency:** Minimizes the "blast radius" of a hardware or rack failure (Spread/Partition).
*   **Cost:** Creating and using placement groups is **free**; you only pay for the instances.

### Cons
*   **Capacity Errors:** You may encounter "Insufficient Capacity" errors if AWS cannot find enough contiguous hardware to satisfy the placement logic.
*   **Rigidity:** You cannot simply move a running instance into a group; it must be stopped or re-launched from an AMI.

---

## ⌨️ Creating a Placement Group via AWS CLI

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

## ⚠️ Important Constraints
1.  **Scope:** Placement groups cannot span across multiple **Regions**.
2.  **Naming:** The name must be unique within your AWS account for that specific Region.
3.  **Best Practice:** Launch all required instances in a group at the same time to ensure AWS can reserve the necessary physical capacity.
4.  **Migration:** To move an existing instance into a group, you must stop the instance and use the AWS CLI command `modify-instance-placement`, or create an AMI and relaunch it.