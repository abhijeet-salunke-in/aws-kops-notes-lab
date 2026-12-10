# Amazon EKS Cluster Setup Guide (Traditional Managed Node Group Approach)

This guide walks through setting up a production-ready Amazon Elastic Kubernetes Service (EKS) cluster using Managed Node Groups, IAM Roles for Service Accounts (IRSA), a dedicated EC2 bastion/management host, and EKS IAM Access Entries.

---

## Key Architecture & Troubleshooting Corrections (Review of Your Draft)

Before diving into the step-by-step guide, here are **four critical technical improvements** made to your original draft to prevent setup failures and security issues:

1. **Custom Configuration vs. EKS Auto Mode (Step 1):** Your title specifies the *"Traditional way"* (manually adding VPC CNI, kube-proxy, and Managed Node Groups), but Step 1 selected *"Quick configuration (with EKS Auto Mode)."* EKS Auto Mode automatically manages compute and networking add-ons, which conflicts with manually creating Managed Node Groups and manually installing VPC CNI. **Correction:** Use **Custom configuration** so you have full control over standard EKS components.
2. **Trust Policy Scope on the VPC CNI Role (Step 4):** Creating a Web Identity role in the IAM Console without editing its trust policy allows *any* service account in your cluster to assume the `AmazonEKS_CNI_Policy` role. **Correction:** Included an explicit sub-step to restrict the trust policy `sub` condition strictly to `system:serviceaccount:kube-system:aws-node`.
3. **Redundant `kubectl` Installation Commands (Step 7):** Your draft installed `kubectl` into `/usr/local/bin/kubectl` using `sudo install` and then immediately moved the binary to `~/.local/bin/kubectl`. **Correction:** Removed the duplicate move commands and added checksum verification (`sha256sum`) for security.
4. **Access Keys vs. EC2 IAM Instance Profile (Steps 6 & 7):** Hardcoding long-lived IAM user access keys inside an EC2 instance (`aws configure`) is a security risk. While your `eks-user` approach works well for learning and local laptops, an **IAM Instance Profile** attached directly to the `eks-manager` EC2 is noted as the production best practice.

---

## Step 1: Provision the Amazon EKS Control Plane

### Why This Step Exists
An EKS cluster consists of two planes: the **Control Plane** (managed by AWS, running the Kubernetes API server, etcd, and scheduler) and the **Data Plane** (your worker nodes). Before you can attach worker nodes or configure networking, AWS must provision the isolated Kubernetes Control Plane and assign it an IAM role so EKS can manage AWS resources (like Elastic Network Interfaces and Load Balancers) on your behalf.

### Instructions
1. Navigate to the **Amazon EKS Console** $\rightarrow$ **Clusters** $\rightarrow$ Click **Create cluster**.
2. Select **Custom configuration** (do *not* select Quick configuration with EKS Auto Mode, as you will manually configure standard add-ons and node groups).
3. **Configure Cluster Details:**
   * **Name:** `Cluster1`
   * **Cluster IAM Role:** Click **Create new role** (opens a new IAM tab).
     * Select **AWS service** $\rightarrow$ **EKS** $\rightarrow$ **EKS - Cluster**.
     * Keep the default `AmazonEKSClusterPolicy` attached.
     * **Role name:** `Cluster1-eks-cluster-role` (prefixing with the cluster name keeps multi-cluster environments organized).
     * Click **Create role**, return to the EKS tab, refresh the dropdown, and select `Cluster1-eks-cluster-role`.
4. **Specify Networking:**
   * Keep the default **VPC**, **Subnets**, and **Security Groups** selected.
   * **Cluster endpoint access:** Select **Public and private** (allows `kubectl` access from your EC2 instance while keeping node-to-control-plane traffic inside the VPC).
5. **Configure Observability & Add-ons (Optional during creation):**
   * Proceed through the remaining screens keeping defaults (or uncheck default add-ons if installing them manually in Step 2).
6. Click **Create** and wait until the cluster status changes from `Creating` to **`Active`** (typically 8–12 minutes).

---

## Step 2: Install Core Kubernetes Networking Add-ons

### Why This Step Exists
A raw Kubernetes Control Plane cannot route network traffic between Pods or Services on its own:
* **Amazon VPC CNI (`vpc-cni`):** Assigns real AWS VPC IP addresses directly to Kubernetes Pods so they can communicate natively within your VPC.
* **kube-proxy:** Maintains network rules (`iptables` or `IPVS`) on each worker node so Kubernetes `Service` IPs forward traffic to the correct backend Pods.
* **CoreDNS:** Provides internal cluster DNS resolution so Pods can discover services by name instead of IP address.

### Instructions
1. Open **EKS** $\rightarrow$ **Clusters** $\rightarrow$ **`Cluster1`**.
2. In the left navigation menu (or **Add-ons** tab), click **Get more add-ons**.
3. Select the following core add-ons:
   * **Amazon VPC CNI**
   * **kube-proxy**
   * **CoreDNS** *(recommended alongside VPC CNI and kube-proxy)*
4. Click **Next**.
5. On the **Configure selected add-ons settings** page, keep the default versions and configurations as they are, then click **Next**.
6. On the **Review and add** page, click **Create**.
7. Wait for the add-ons to finish provisioning (note: `CoreDNS` will remain in `Degraded` or `Pending` status until worker nodes are added in Step 3).

---

## Step 3: Create a Managed Node Group (Worker Nodes)

### Why This Step Exists
The Control Plane only orchestrates workloads; it does not run your application containers. A **Managed Node Group** provisions Amazon EC2 worker instances, automatically joins them to `Cluster1`, and handles OS patching and graceful node termination during updates.

### Instructions
1. Go to **EKS** $\rightarrow$ **Clusters** $\rightarrow$ **`Cluster1`** $\rightarrow$ **Compute** tab.
2. Scroll down to **Node groups** and click **Add node group**.
3. **Configure Node Group:**
   * **Name:** `Cluster1-nodegroup`
   * **Node IAM Role:** Click **Create new role** (opens IAM).
     * Select **AWS service** $\rightarrow$ **EC2** $\rightarrow$ **Next**.
     * Attach these three mandatory AWS managed policies:
       1. `AmazonEKSWorkerNodePolicy` (allows nodes to connect to the EKS Control Plane)
       2. `AmazonEKS_CNI_Policy` (allows the VPC CNI plugin to allocate IP addresses)
       3. `AmazonEC2ContainerRegistryReadOnly` (allows nodes to pull container images from Amazon ECR)
     * **Role name:** `Cluster1-eks-node-role`
     * Click **Create role**, return to the EKS tab, refresh, and select `Cluster1-eks-node-role`.
   * Click **Next**.
4. **Set Compute and Scaling Configuration:**
   * **AMI type:** Amazon Linux 2023 (`AL2023_x86_64_STANDARD` — default).
   * **Capacity type:** `On-Demand`
   * **Instance types:** Remove default selections and select only **`c7i-flex.large`** (ensure only 1 instance type is selected to keep lab behavior predictable).
   * **Disk size:** `20 GiB`
   * **Node group scaling configuration** (sized for cost-effective lab/practice usage):
     * **Desired size:** `1` node
     * **Minimum size:** `1` node
     * **Maximum size:** `1` node
   * Click **Next**.
5. **Specify Networking:**
   * Keep the default subnets and click **Next**.
6. Click **Create** and wait until the node group status becomes **`Active`** and `CoreDNS` turns **`Active`**.

---

## Step 4: Configure OIDC Provider and IRSA for Amazon VPC CNI

### Why This Step Exists
By default, Pods inherit the broad IAM permissions of the underlying EC2 worker node. **IAM Roles for Service Accounts (IRSA)** solves this security gap by linking a Kubernetes Service Account (`aws-node`) directly to a dedicated, least-privilege IAM Role (`eks-cni-plugin-role-cluster1`) via an **OpenID Connect (OIDC)** identity provider. This isolates network IP management permissions away from regular application Pods.

### Instructions

#### Part A: Register the Cluster's OIDC Identity Provider
1. Go to **EKS** $\rightarrow$ **Clusters** $\rightarrow$ **`Cluster1`** $\rightarrow$ **Overview / Details** section.
2. Copy the **OpenID Connect provider URL** (e.g., `https://oidc.eks.ap-south-1.amazonaws.com/id/XXXXXXXXXXXX`).
3. Open the **IAM Console** $\rightarrow$ **Identity providers** (left sidebar) $\rightarrow$ Click **Add provider**.
4. Configure the provider:
   * **Provider type:** `OpenID Connect`
   * **Provider URL:** Paste the copied OpenID Connect provider URL.
   * **Audience:** `sts.amazonaws.com`
5. Click **Add provider**.

#### Part B: Create the Least-Privilege IAM Role for VPC CNI
1. Go to **IAM** $\rightarrow$ **Roles** $\rightarrow$ Click **Create role**.
2. **Select trusted entity:**
   * **Trusted entity type:** `Web identity`
   * **Identity provider:** Select your newly added OIDC provider (`oidc.eks.ap-south-1.amazonaws.com/...`).
   * **Audience:** `sts.amazonaws.com`
   * Click **Next**.
3. **Add permissions:**
   * Search for and select **`AmazonEKS_CNI_Policy`**.
   * Click **Next**.
4. **Name and create:**
   * **Role name:** `eks-cni-plugin-role-cluster1`
   * Click **Create role**.
5. *(Security Best Practice)* Open `eks-cni-plugin-role-cluster1` $\rightarrow$ **Trust relationships** tab $\rightarrow$ **Edit trust policy**, and ensure the `Condition` block restricts access strictly to the VPC CNI service account (`system:serviceaccount:kube-system:aws-node`).

#### Part C: Attach the IAM Role to the VPC CNI Add-on
1. Return to **EKS** $\rightarrow$ **Clusters** $\rightarrow$ **`Cluster1`** $\rightarrow$ **Add-ons**.
2. Select **Amazon VPC CNI** $\rightarrow$ Click **Edit**.
3. Under **Select IAM role**, choose **`eks-cni-plugin-role-cluster1`**.
4. Click **Save changes**.

---

## Step 5: Launch the Management EC2 Instance (`eks-manager`) and Whitelist Security Groups

### Why This Step Exists
You need an administrative workstation with `kubectl` and the AWS CLI to interact with the cluster. Placing this workstation on an EC2 instance inside AWS gives you fast, reliable access to the cluster API. However, the EKS Control Plane firewall (Security Group) blocks inbound HTTPS traffic from unknown sources by default—so you must explicitly allow traffic from `eks-manager`'s Security Group.

### Instructions
1. Open the **EC2 Console** $\rightarrow$ **Instances** $\rightarrow$ Click **Launch instances**.
2. Configure the instance:
   * **Name:** `eks-manager`
   * **AMI:** Amazon Linux 2023 (or Amazon Linux 2)
   * **Instance type:** `t3.small` (provides sufficient memory for CLI tools and Helm/kubectl operations)
   * **Key pair:** Select an existing `.pem`/`.ppk` key pair (or create a new one) for SSH access.
   * **Network settings:** Ensure **Auto-assign public IP** is enabled so you can SSH into it.
3. Click **Launch instance**.
4. Open the newly created `eks-manager` instance $\rightarrow$ **Security** tab $\rightarrow$ Copy its **Security Group ID** (e.g., `sg-0123456789abcdef0`).
5. Navigate to **EKS** $\rightarrow$ **Clusters** $\rightarrow$ **`Cluster1`** $\rightarrow$ **Networking** tab.
6. Click the **Cluster security group** link (opens the EC2 Security Groups console).
7. Select **Inbound rules** $\rightarrow$ **Edit inbound rules** $\rightarrow$ **Add rule**:
   * **Type:** `HTTPS` (Port `443`)
   * **Source:** `Custom` $\rightarrow$ Paste the `eks-manager` Security Group ID (`sg-xxxxxxxx`).
8. Click **Save rules**.

---

## Step 6: Create an IAM User and Credentials for CLI Access

### Why This Step Exists
Before running `aws eks update-kubeconfig`, the AWS CLI needs an IAM identity with permission to call the `eks:DescribeCluster` API to retrieve the cluster endpoint and certificate authority data.

> **Production Note:** In production environments, attach an IAM Role directly to the `eks-manager` EC2 instance (Instance Profile) instead of generating static Access Keys. Use the IAM User steps below when working in lab accounts or connecting from a local laptop.

### Instructions
1. Open the **IAM Console** $\rightarrow$ **Users** $\rightarrow$ Click **Create user**.
2. **User name:** `eks-user` $\rightarrow$ Click **Next**.
3. Select **Attach policies directly** $\rightarrow$ Click **Create policy** (opens a new tab).
4. Switch to the **JSON** tab, replace the existing content with the following policy, and click **Next**:
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Action": "eks:*",
               "Resource": "*"
           }
       ]
   }


5. **Policy name:** `EKSFullAccess` $\rightarrow$ Click **Create policy**.
6. Return to the **Create user** tab, click the **Refresh** icon next to Permissions policies, search for and select **`EKSFullAccess`**, and click **Next** $\rightarrow$ **Create user**.
7. Generate programmatic credentials:
* Click on **`eks-user`** $\rightarrow$ **Security credentials** tab $\rightarrow$ **Access keys** $\rightarrow$ **Create access key**.
* Select **Command Line Interface (CLI)** $\rightarrow$ Check the confirmation box $\rightarrow$ Click **Next** $\rightarrow$ **Create access key**.
* Download the `.csv` or securely save both the **Access key ID** and **Secret access key**.



---

## Step 7: Install `kubectl` and Configure AWS CLI on `eks-manager`

### Why This Step Exists

`kubectl` is the official Kubernetes command-line client used to deploy applications and inspect cluster resources. Installing it on `eks-manager` and configuring the AWS CLI allows `kubectl` to generate temporary authentication tokens via `aws eks get-token` whenever you run a command.

### Instructions

1. Connect to your `eks-manager` EC2 instance via **SSH** or **EC2 Instance Connect**.
2. Download, verify, and install the latest stable `kubectl` binary:
```bash
# Download the latest stable kubectl binary and its SHA-256 checksum
curl -LO "[https://dl.k8s.io/release/$(curl](https://dl.k8s.io/release/$(curl) -L -s [https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl](https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl)"
curl -LO "[https://dl.k8s.io/release/$(curl](https://dl.k8s.io/release/$(curl) -L -s [https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256](https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256)"

# Verify the binary checksum (should output: kubectl: OK)
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# Install kubectl globally into /usr/local/bin
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Clean up downloaded temporary files and verify installation
rm -f kubectl kubectl.sha256
kubectl version --client

```


3. Configure the AWS CLI with your `eks-user` credentials:
```bash
aws configure

```


Enter the prompts as follows:
* **AWS Access Key ID:** `<your_eks-user_Access_Key>`
* **AWS Secret Access Key:** `<your_eks-user_Secret_Key>`
* **Default region name:** `ap-south-1`
* **Default output format:** `json`


4. Generate the local `kubeconfig` file for `Cluster1`:
```bash
aws eks update-kubeconfig --name Cluster1 --region ap-south-1

```


**Expected Output:**
```text
Added new context arn:aws:eks:ap-south-1:<ACCOUNT_ID>:cluster/Cluster1 to /home/ec2-user/.kube/config

```


5. Test cluster connectivity:
```bash
kubectl get pods

```


**Expected Error (at this stage):**
```text
error: You must be logged in to the server (the server has asked for the client to provide credentials)

```


*(This occurs because AWS IAM permissions alone do not grant Kubernetes RBAC permissions inside the cluster—proceed to Step 8 to authorize `eks-user`.)*

---

## Step 8: Grant Cluster Admin Access via EKS Access Entries

### Why This Step Exists

AWS separates **Control Plane API permissions** (granted by your `EKSFullAccess` IAM policy in Step 6) from **in-cluster Kubernetes RBAC authorization**. By default, only the IAM principal that originally created the cluster has `system:masters` admin privileges. Creating an **EKS Access Entry** maps your `eks-user` IAM ARN to Kubernetes admin permissions cleanly without needing to manually edit the legacy `aws-auth` ConfigMap.

### Instructions

1. Open the **EKS Console** $\rightarrow$ **Clusters** $\rightarrow$ **`Cluster1`** $\rightarrow$ **Access** tab.
2. Under **IAM access entries**, click **Create access entry**.
3. **Configure IAM access entry:**
* **IAM principal ARN:** Search for and select `eks-user` (`arn:aws:iam::<ACCOUNT_ID>:user/eks-user`).
* **Type:** `Standard`
* Click **Next**.


4. **Add access policy:**
* **Policy name:** Select **`AmazonEKSClusterAdminPolicy`** from the dropdown.
* **Access scope:** `Cluster`
* Click **Add policy**, then click **Next**.


5. Review the settings and click **Create**.
6. Return to your `eks-manager` EC2 terminal and verify access:
```bash
kubectl get nodes
kubectl get pods -A
