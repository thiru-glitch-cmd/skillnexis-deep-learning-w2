
# Week 1: Introduction to Cloud Computing & AWS Basics — Solutions & Guide

This document contains the written deliverables (summary report and theory answers) and step-by-step hands-on instructions for **Week 1 Assignments**, **Mini Project**, and **Practice Questions**.

---

## Part 1: Written Answers & Core AWS Services Report
*(Covers Assignment 2 and Practice Questions 1, 4, and 5)*

### 1. Difference Between IaaS, PaaS, and SaaS
*(Practice Question 1)*

Cloud computing services are commonly categorized into three main service models based on how much of the underlying stack you manage versus the cloud provider:

| Feature | **IaaS (Infrastructure as a Service)** | **PaaS (Platform as a Service)** | **SaaS (Software as a Service)** |
| :--- | :--- | :--- | :--- |
| **What it provides** | Virtualized computing resources over the internet (VMs, storage, networking). | A managed platform and runtime environment for developing, running, and managing applications. | Complete, ready-to-use software applications delivered over the internet. |
| **What you manage** | OS, middleware, runtime, data, and applications. | Your application code and data. | Only your user settings, data, and access. |
| **Provider manages** | Physical servers, storage, networking, and virtualization. | Hardware, OS, runtime, scaling, patching, and infrastructure. | Everything (infrastructure, platform, application, updates). |
| **Best for** | Maximum control and flexibility over infrastructure. | Developers who want to focus on code without managing servers. | End users and businesses needing out-of-the-box software. |
| **AWS Examples** | Amazon EC2, Amazon EBS, Amazon VPC | AWS Elastic Beanstalk, AWS App Runner, AWS Lambda | Amazon WorkMail, Amazon Chime, Quick Suite |

---

### 2. AWS Global Infrastructure: Regions & Availability Zones
*(Practice Question 4)*

- **AWS Region:** A physical geographical location in the world where AWS clusters data centers. Each Region is completely independent and isolated from other Regions to provide fault tolerance and stability, and contains multiple Availability Zones.
- **Availability Zone (AZ):** One or more discrete data centers within an AWS Region, each with redundant power, networking, and connectivity, housed in separate physical facilities.
- **Why they matter:**
  - Deploying applications and databases across **multiple Availability Zones** protects against single-data-center failures, enabling **high availability**, **fault tolerance**, and **scalability**.
  - Choosing the right **Region** helps reduce latency for end users, meet data residency/compliance requirements, and optimize costs.

---

### 3. Core AWS Services Summary Report
*(Covers Assignment 2: EC2, S3, RDS, Lambda & Practice Question 5: EC2, S3, Lambda)*

#### A. Amazon EC2 (Elastic Compute Cloud)
- **Category:** Compute (IaaS / Virtual Machines)
- **Function:** Provides secure, resizable compute capacity (virtual servers called *instances*) in the cloud.
- **Key Capabilities:**
  - Boot and configure virtual servers in minutes instead of procuring physical hardware.
  - Scale capacity up or down as workload demands change.
  - Flexible pricing models: **On-Demand** (pay by hour/second), **Spot Instances** (up to 90% discount for fault-tolerant workloads), **Reserved Instances** / **Savings Plans** (up to 72% discount for committed usage), and **Dedicated Hosts**.
- **Common Use Cases:** Hosting web applications, running backend services, batch processing, development/testing environments, and high-performance computing.

#### B. Amazon S3 (Simple Storage Service)
- **Category:** Storage (Object Storage)
- **Function:** Scalable, durable, and secure object storage for storing and retrieving any amount of data from anywhere.
- **Key Capabilities:**
  - Designed for **99.999999999% (11 9s)** of durability.
  - Fine-grained access control using **IAM policies**, **Bucket Policies**, and **Block Public Access** settings.
  - Multiple storage classes for cost optimization (e.g., **S3 Standard**, **S3 Intelligent-Tiering**, **S3 Standard-IA**, **S3 Glacier**).
  - Supports **Lifecycle Policies** (automatic tiering/expiration) and **S3 Object Lock** (WORM protection).
- **Common Use Cases:** Static website hosting, application asset storage, backups and disaster recovery, data lakes, and archival storage.

#### C. Amazon RDS (Relational Database Service)
- **Category:** Databases (Managed Relational Database)
- **Function:** Makes it easy to set up, operate, and scale relational databases in the cloud while automating administrative tasks.
- **Key Capabilities:**
  - Automates hardware provisioning, database setup, OS/DB patching, and automated backups.
  - Supports six database engines: **MySQL**, **MariaDB**, **PostgreSQL**, **Oracle Database**, **Microsoft SQL Server**, and **Amazon RDS on AWS Outposts** (with **Amazon Aurora** as AWS's high-performance cloud-native option).
  - Supports **Multi-AZ deployments** for high availability and **Read Replicas** for scaling read traffic.
- **Common Use Cases:** E-commerce platforms, CRM/ERP systems, and traditional transactional web/mobile applications.

#### D. AWS Lambda
- **Category:** Compute (Serverless / Function-as-a-Service)
- **Function:** Lets you run code without provisioning or managing servers.
- **Key Capabilities:**
  - **Zero server administration:** AWS handles provisioning, scaling, and high availability automatically.
  - **Pay-per-use pricing:** You pay only for the compute time you consume—there is no charge when your code is not running.
  - **Event-driven:** Automatically triggered by other AWS services (e.g., S3 file uploads, API Gateway HTTP requests, EventBridge events) or invoked directly from web/mobile apps.
- **Common Use Cases:** Serverless APIs/backends, real-time file/image processing, automated scheduled tasks, and event-driven microservices.

---

## Part 2: Step-by-Step Hands-On Checklist
*(Covers Assignment 1, Mini Project, and Practice Questions 2 & 3)*

### Step 1: Set Up AWS Free Tier Account & Explore Console *(Assignment 1)*
1. Go to [aws.amazon.com/free](https://aws.amazon.com/free) and click **Create a Free Account**.
2. Complete registration (email, root password, contact info, billing/card verification — Free Tier is not charged unless you exceed free limits).
3. **Security Best Practice:** Enable **MFA (Multi-Factor Authentication)** on your root account under **IAM -> Dashboard -> Add MFA**.
4. Explore the **AWS Management Console**:
   - Check the top-right **Region selector** (e.g., `us-east-1` N. Virginia) to see available AWS Regions.
   - Use the top search bar to inspect **EC2**, **S3**, **RDS**, **Lambda**, and **IAM**.

---

### Step 2: Create and Configure IAM User & Role *(Assignment 1, Mini Project, Practice Q2)*
1. Open the **IAM Console** -> **Users** -> **Create user**.
2. Enter a username (e.g., `week1-student-user`) and check **Provide user access to the AWS Management Console**.
3. Choose **I want to create an IAM user**, set a custom password, and click **Next**.
4. On **Set permissions**, choose **Attach policies directly**:
   - For general practice: attach `AmazonS3FullAccess` and `AmazonEC2ReadOnlyAccess` (or create a custom least-privilege policy—see Mini Project policy below).
5. Review and click **Create user**. Save the **Console sign-in URL**, username, and password.
6. **Assign/Create an IAM Role** *(Assignment 1)*:
   - Go to **IAM -> Roles -> Create role**.
   - Select **AWS service** -> **EC2** -> **Next**.
   - Attach `AmazonS3ReadOnlyAccess`, name the role (e.g., `EC2-S3-ReadOnly-Role`), and click **Create role**.

---

### Step 3: Launch an EC2 Instance *(Practice Question 3)*
1. Open the **EC2 Console** (ensure you are in a Free Tier-friendly region like `us-east-1`).
2. Click **Launch instance**.
3. Configure:
   - **Name:** `week1-test-server`
   - **AMI:** `Amazon Linux 2023 AMI` (Free tier eligible)
   - **Instance type:** `t2.micro` or `t3.micro` (Free tier eligible)
   - **Key pair:** Create a new key pair (`.pem`) or proceed without one if only testing launch.
   - **Network settings:** Allow SSH (port 22) from *My IP* (and HTTP port 80 if testing a web page).
4. Click **Launch instance**, wait for **Instance state** to become `Running`, and verify the **Availability Zone** it launched in.
5. **Cleanup:** When finished, select the instance -> **Instance state -> Terminate instance** to avoid charges.

---

### Step 4: Mini Project — IAM & S3 Hands-On Project *(Week 1 Mini Project)*

#### A. Create IAM User with Specific S3 Permissions
1. In **IAM -> Policies -> Create policy -> JSON**, paste this policy (replace `YOUR-BUCKET-NAME` with your bucket name):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:ListBucket",
           "s3:GetObject",
           "s3:PutObject",
           "s3:PutBucketPolicy"
         ],
         "Resource": [
           "arn:aws:s3:::YOUR-BUCKET-NAME",
           "arn:aws:s3:::YOUR-BUCKET-NAME/*"
         ]
       }
     ]
   }
   ```
2. Name it `Week1-S3-Project-Policy` and attach it to your IAM user.

#### B. Create an S3 Bucket and Upload Static Files
1. Open **S3 Console** -> **Create bucket**.
2. Enter a globally unique bucket name (e.g., `week1-iam-s3-project-yourname-2026`).
3. Under **Block Public Access settings for this bucket**:
   - Uncheck **Block all public access** and check the acknowledgment box (since this project tests public bucket policy access).
4. Click **Create bucket**.
5. Open your bucket -> **Upload** -> upload a static file (for example, a simple `index.html` file).

#### C. Configure Public Access and Test Bucket Policy
1. In your bucket, go to the **Permissions** tab -> **Bucket policy** -> **Edit**.
2. Paste the following policy (replace `YOUR-BUCKET-NAME`):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
       }
     ]
   }
   ```
3. Click **Save changes**.
4. **Test access:** Go to **Objects** -> click `index.html` -> copy the **Object URL** and open it in an incognito browser window. It should load publicly without an `AccessDenied` error.
5. **Cleanup:** Empty and delete the bucket when done if you don't need to keep it running.
