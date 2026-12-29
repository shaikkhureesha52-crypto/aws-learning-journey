# AWS EC2 (Elastic Compute Cloud)

Amazon EC2 is a cloud computing service provided by AWS that allows users to create and manage virtual servers in the cloud.

These virtual servers are called **EC2 Instances**.

EC2 eliminates the need to purchase and maintain physical servers.

### Key Features of EC2

- Provides scalable computing capacity.
- Supports Linux and Windows operating systems.
- Allows users to select CPU, memory, and storage configurations.
- Supports different instance types based on application requirements.
- Integrates with AWS services such as VPC, EBS, IAM, and CloudWatch.
- Offers multiple pricing options.

### Components of EC2

- **AMI:** Template used to launch an EC2 instance.
- **Instance Type:** Defines CPU, memory, and computing capacity.
- **EBS:** Provides persistent storage.
- **Key Pair:** Used for secure authentication.
- **Security Group:** Controls inbound and outbound network traffic.
- **VPC:** Provides an isolated virtual network.
- **Subnet:** Defines the network where an instance is launched.

### EC2 Instance Types

- **General Purpose (T, M):** Balanced CPU, memory, and networking resources.
- **Compute Optimized (C):** Suitable for CPU-intensive applications.
- **Memory Optimized (R, X):** Suitable for memory-intensive workloads.
- **Storage Optimized (I, D):** Suitable for storage-intensive applications.
- **Accelerated Computing (G, P):** Suitable for GPU-based workloads.

---

# AMI (Amazon Machine Image)

An Amazon Machine Image (AMI) is a preconfigured template used to launch EC2 instances.

An AMI contains the information required to create a virtual server.

### AMI Contains

- Operating system.
- Application software.
- System configurations.
- Root volume information.
- Launch permissions.

### Benefits of AMI

- Enables faster EC2 deployment.
- Provides consistent server configurations.
- Allows users to launch multiple identical instances.
- Supports backup and recovery workflows.
- Reduces manual configuration.

### Example

Suppose we have configured an EC2 instance with Ubuntu, Apache, and application software.

We can create an AMI from that instance and use it to launch multiple EC2 instances with the same configuration.

---

# Types of AMI

AMIs can be categorized based on their ownership and storage configuration.

## 1. AWS-Provided AMI

AWS-provided AMIs are maintained or supplied by Amazon Web Services.

### Examples

- Amazon Linux
- AWS-provided Windows Server images

## 2. AWS Marketplace AMI

AWS Marketplace AMIs are images provided by software vendors.

They may contain preinstalled applications and licensed software.

### Examples

- Preconfigured application servers.
- Database software images.
- Security software images.

## 3. Community AMI

Community AMIs are publicly shared images created by AWS users.

### Important Points

- Available for use by other AWS accounts.
- May contain custom software configurations.
- Should be verified before use for security reasons.

## 4. Custom AMI

A Custom AMI is created by a user from an existing EC2 instance.

### Benefits

- Reuses configured operating systems.
- Reduces deployment time.
- Maintains consistent configurations.
- Supports application deployment and recovery.

## AMI Types Based on Storage

### EBS-Backed AMI

An EBS-backed AMI uses an Amazon EBS volume as the root volume.

- Supports stopping and restarting instances.
- Root volume data persists while the instance is stopped.
- Recommended for most modern EC2 deployments.

### Instance-Store-Backed AMI

An instance-store-backed AMI uses temporary instance storage as its root volume.

- Does not support the stopped state.
- Data is lost when the instance terminates.
- Considered a legacy option.

---

# EBS (Elastic Block Store)

Amazon EBS is a block-level storage service used with EC2 instances.

It provides persistent storage that can exist independently of an EC2 instance.

EBS works like a virtual hard disk attached to a virtual machine.

### Key Features of EBS

- Provides persistent block storage.
- Supports EBS snapshots.
- Supports encryption.
- Allows storage resizing.
- Offers multiple volume types.
- Can be attached to compatible EC2 instances.
- Supports backup and recovery.

### Important Points

- EBS volumes normally belong to a specific Availability Zone.
- An EBS volume and EC2 instance must normally be in the same Availability Zone.
- EBS data persists when an EC2 instance is stopped.
- EBS volumes may be deleted during instance termination depending on configuration.

## EBS Snapshot

An EBS Snapshot is a point-in-time backup of an EBS volume.

### Uses of EBS Snapshots

- Backup and recovery.
- Disaster recovery.
- Creating new EBS volumes.
- Data migration.
- Restoring application data.

---

# EBS vs EC2 Instance Store

Amazon EC2 supports different storage options, including EBS and Instance Store.

EBS provides persistent block storage, while Instance Store provides temporary storage physically attached to the host machine.

### EBS

- Persistent storage.
- Data survives EC2 instance stopping.
- Supports snapshots.
- Can be detached and reattached to compatible instances.
- Suitable for databases and application data.
- Storage charges are separate from EC2 compute charges.

### Instance Store

- Temporary storage.
- Data is lost when an instance stops or terminates.
- Does not support native EBS snapshots.
- Cannot be independently detached and reattached.
- Suitable for temporary files and caches.
- Available only with supported EC2 instance types.

### Example

**EBS:** Storing important database files.

**Instance Store:** Storing temporary cache files.

---

# EBS Volume Types

Amazon EBS provides different volume types based on performance and workload requirements.

## 1. General Purpose SSD (gp3)

gp3 is a general-purpose SSD volume designed for a wide range of workloads.

### Use Cases

- Boot volumes.
- Development environments.
- Application servers.
- Small and medium databases.

### Features

- SSD-based storage.
- Balanced price and performance.
- Allows independent configuration of storage size and performance.

## 2. General Purpose SSD (gp2)

gp2 is an earlier-generation general-purpose SSD volume.

### Use Cases

- Boot volumes.
- General applications.
- Development and testing environments.

### Features

- SSD-based storage.
- Performance depends partly on volume size.

## 3. Provisioned IOPS SSD (io2)

io2 is designed for workloads requiring high storage performance.

### Use Cases

- High-performance databases.
- Transaction-intensive applications.
- Business-critical workloads.

### Features

- High IOPS performance.
- Designed for demanding applications.
- Supports provisioned IOPS.

## 4. Provisioned IOPS SSD (io1)

io1 is an earlier-generation Provisioned IOPS SSD volume.

### Use Cases

- I/O-intensive databases.
- Applications requiring predictable storage performance.

## 5. Throughput Optimized HDD (st1)

st1 is an HDD-based storage volume optimized for throughput-intensive workloads.

### Use Cases

- Big data processing.
- Log processing.
- Large sequential workloads.

### Important

- Not supported as an EC2 boot volume.

## 6. Cold HDD (sc1)

sc1 is a low-cost HDD-based storage volume for infrequently accessed data.

### Use Cases

- Infrequently accessed datasets.
- Low-cost storage workloads.

### Important

- Not supported as an EC2 boot volume.

---

# EC2 Pricing Models

AWS provides different EC2 pricing options depending on workload requirements.

## 1. On-Demand Instances

On-Demand Instances allow users to pay for compute resources as needed.

### Features

- No long-term commitment.
- Flexible usage.
- Suitable for unpredictable workloads.

### Use Cases

- Development.
- Testing.
- Short-term applications.

## 2. Reserved Instances

Reserved Instances provide discounted pricing for eligible EC2 usage in exchange for a commitment.

### Features

- Available with one-year or three-year terms.
- Suitable for predictable workloads.
- Can reduce costs compared to On-Demand pricing.

### Use Cases

- Production applications.
- Long-running workloads.
- Predictable server requirements.

## 3. Spot Instances

Spot Instances allow users to access spare AWS computing capacity at discounted prices.

### Features

- Lower prices compared to On-Demand.
- Instances may be interrupted by AWS.
- Suitable for fault-tolerant workloads.

### Use Cases

- Batch processing.
- Data analysis.
- Flexible background processing.

## 4. Savings Plans

Savings Plans provide discounted compute pricing in exchange for a consistent usage commitment.

### Features

- One-year or three-year commitment options.
- Helps reduce compute costs.
- Suitable for predictable compute usage.

## 5. Dedicated Hosts

Dedicated Hosts provide physical servers dedicated to a single AWS customer.

### Use Cases

- Software licensing requirements.
- Dedicated hardware workloads.
- Compliance-related requirements.

### Important EC2 Pricing Points

- EC2 compute charges depend on the pricing option and usage.
- EBS storage can generate separate charges.
- Data transfer may generate additional charges.
- Public IPv4 addresses may generate additional charges.
- Stopping an instance does not automatically remove all associated costs.

---

# EC2 Key Pair

An EC2 Key Pair is a set of cryptographic keys used for secure authentication.

A key pair consists of two keys.

## 1. Public Key

The public key is associated with the EC2 instance.

It is used as part of the authentication process.

## 2. Private Key

The private key is securely stored by the user.

It is used to authenticate when connecting to an EC2 instance.

### Common Key Formats

- **.pem:** Commonly used with OpenSSH.
- **.ppk:** Commonly used with PuTTY.

### Example

Key Pair Name:

`devops-kp`

Private Key File:

`devops-kp.pem`

### Key Pair Best Practices

- Never share private keys.
- Never upload private keys to GitHub.
- Store private keys securely.
- Use appropriate file permissions.
- Replace compromised credentials.

---

# SSH (Secure Shell)

SSH is a network protocol used to securely connect to remote computers.

It is commonly used to connect to Linux EC2 instances.

### Key Features of SSH

- Secure remote access.
- Encrypted communication.
- Supports key-based authentication.
- Allows remote command execution.
- Commonly uses TCP port 22.

## Requirements for SSH Connection

- Running EC2 instance.
- Correct private key.
- Correct Linux username.
- Network connectivity.
- Security Group allowing SSH traffic.
- Public IP address or another reachable network path.

## SSH Connection to Amazon Linux

```bash
ssh -i devops-kp.pem ec2-user@PUBLIC_IP
