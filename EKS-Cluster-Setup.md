# Amazon EKS Cluster Setup Guide (Traditional Managed Node Group Approach)

This guide walks through setting up an Amazon EKS cluster using Managed Node Groups, IAM Roles for Service Accounts (IRSA), a dedicated EC2 management host, and EKS IAM Access Entries.

---

## Key Architecture & Troubleshooting Corrections

Before starting, understand these four important improvements:

1. **Custom Configuration vs. EKS Auto Mode (Step 1):** We are learning the traditional way of creating an EKS cluster. In this approach, we manually configure networking add-ons and worker nodes. EKS Auto Mode manages many of these things automatically. That's why we select **Custom configuration**.

2. **Trust Policy Scope on the VPC CNI Role (Step 4):** We create an IAM Role for the VPC CNI plugin. But we don't want every Pod in our cluster to use this role. We restrict it so only the `aws-node` service account can use it.

3. **Redundant `kubectl` Installation Commands (Step 7):** We need only one installation location for kubectl. The installation commands are included to make the binary available to the system.

4. **Access Keys vs. EC2 IAM Instance Profile (Steps 6 & 7):** We can use IAM User access keys for learning, but storing permanent access keys inside an EC2 instance is not a good production practice. In production, we attach an IAM Role directly to the Manager EC2 so it can access AWS services without storing access keys.

---

## Step 1: Provision the Amazon EKS Control Plane

### Why This Step Exists

Before running applications, we first need to create a Kubernetes cluster.

An EKS cluster has two main parts:

- **Control Plane:** Managed by AWS. It manages the Kubernetes cluster, schedules Pods, and maintains the cluster's desired state.
- **Data Plane:** Contains our worker nodes (EC2 instances). These nodes actually run our application containers.

Think of the Control Plane as the manager and the Worker Nodes as the machines doing the actual work.

We first create the Control Plane because our worker nodes need a Kubernetes cluster to join.

We also provide an IAM Role so AWS EKS can perform the AWS operations required to manage the cluster.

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

Creating the EKS cluster gives us the Kubernetes Control Plane, but Kubernetes also needs networking components to make Pods and Services communicate.

These add-ons handle different networking responsibilities:

* **Amazon VPC CNI (`vpc-cni`):** Gives Pods IP addresses from the AWS VPC network. This allows Pods to communicate with other resources over the network.
* **kube-proxy:** Handles communication through Kubernetes Services. For example, when a Service receives a request, kube-proxy helps forward it to the correct Pod.
* **CoreDNS:** Provides DNS inside the cluster. For example, one application can communicate with another application using its Service name instead of remembering its IP address.

In simple words, VPC CNI handles Pod networking, kube-proxy handles Service networking, and CoreDNS handles name resolution.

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

Our EKS Control Plane manages the cluster, but it doesn't run our application containers.

For that, we need worker nodes.

A Managed Node Group creates EC2 instances and automatically connects them to our EKS cluster.

These EC2 instances provide CPU, RAM, and storage for running our Pods.

We use Managed Node Groups because AWS helps us manage node provisioning, updates, and replacement when necessary.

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

Our worker nodes need IAM permissions to manage Pod networking.

By default, Pods can potentially use permissions available through the worker node's IAM Role. This is not ideal because we don't want every application Pod to get permissions meant for networking.

To solve this, we use **IRSA (IAM Roles for Service Accounts)**.

IRSA connects a Kubernetes Service Account with a specific IAM Role.

In our case:

- Kubernetes Service Account: `aws-node`
- IAM Role: `eks-cni-plugin-role-cluster1`
- IAM Policy: `AmazonEKS_CNI_Policy`

This means the VPC CNI plugin can use the required AWS permissions through its own IAM Role, instead of depending on the worker node's general permissions.

The OIDC Provider establishes trust between AWS IAM and the identity issued by our EKS cluster.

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

We need a machine from which we can control our EKS cluster.

We create a separate EC2 instance called `eks-manager`. We install tools like AWS CLI and kubectl on it.

This instance is our management machine. We use it to send commands to the Kubernetes API Server, such as creating Deployments, checking Pods, and managing Kubernetes resources.

The Manager EC2 is different from the worker node:

- Manager EC2: Used by us to manage the cluster.
- Worker Node EC2: Used by Kubernetes to run application containers.

We also configure the Security Group to allow HTTPS traffic (port 443) from the Manager EC2 to the EKS Cluster API endpoint.

Remember: This Security Group rule only allows network communication. It does not automatically give the Manager EC2 Kubernetes administrator permissions.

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

When we run `aws eks update-kubeconfig`, AWS CLI needs to contact the EKS service and get information about our cluster.

For this, the IAM identity needs permission to call the `eks:DescribeCluster` API.

But remember, this permission only allows the user to retrieve cluster connection details. It does not automatically allow that user to view Pods, create Deployments, or manage Kubernetes resources.

Those Kubernetes permissions are configured separately through EKS Access Entries and Kubernetes RBAC.

For this learning setup, we create an IAM User and generate access keys to authenticate AWS CLI commands.

In production, we should attach an IAM Role directly to the Manager EC2 instead of storing permanent access keys on the machine.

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
   ```
5. **Policy name:** `EKSFullAccess` $\rightarrow$ **Create policy**.
6. Return to the **Create user** tab, click the **Refresh** icon next to Permissions policies, search for and select **`EKSFullAccess`**, and click **Next** $\rightarrow$ **Create user**.
7. Generate programmatic credentials:
   * Click on **`eks-user`** $\rightarrow$ **Security credentials** tab $\rightarrow$ **Access keys** $\rightarrow$ **Create access key**.
   * Select **Command Line Interface (CLI)** $\rightarrow$ Check the confirmation box $\rightarrow$ Click **Next** $\rightarrow$ **Create access key**.
   * Download the `.csv` or securely save both the **Access key ID** and **Secret access key**.

---

## Step 7: Install `kubectl` and Configure AWS CLI on `eks-manager`

### Why This Step Exists

Now that we have created the Manager EC2, we need to install the tools required to communicate with our EKS cluster.

- **AWS CLI:** Allows us to communicate with AWS services from the terminal.
- **kubectl:** Allows us to communicate with the Kubernetes API Server and manage Kubernetes resources.

When we run `aws eks update-kubeconfig`, AWS CLI downloads the cluster's connection information and saves it in the kubeconfig file.

Whenever we run a kubectl command, kubectl uses that configuration and asks AWS CLI to generate a temporary authentication token.

This token helps EKS identify which AWS IAM user or role is trying to access the cluster.

### Instructions

1. Connect to your `eks-manager` EC2 instance via **SSH** or **EC2 Instance Connect**.
2. Download, verify, and install the latest stable `kubectl` binary:
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

chmod +x kubectl
mkdir -p ~/.local/bin
mv ./kubectl ~/.local/bin/kubectl
# and then append (or prepend) ~/.local/bin to $PATH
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
error: You must be logged in to the server (the server has asked the client to provide credentials)
```

*(This happens because AWS IAM authentication and Kubernetes authorization are two different things. The IAM user can authenticate with AWS, but EKS has not yet been given Kubernetes permissions for that user. We will grant those permissions in Step 8.)*

---

## Step 8: Grant Cluster Admin Access via EKS Access Entries

### Why This Step Exists

Now we need to tell EKS what the IAM user is allowed to do inside Kubernetes.

Remember:

- IAM permissions allow access to AWS services.
- EKS Access Entries connect an IAM identity to the EKS cluster.
- Kubernetes permissions decide what that identity can do inside the cluster.

In the previous step, we configured AWS CLI and generated kubeconfig. But that alone did not make our IAM user a Kubernetes administrator.

Now we create an EKS Access Entry for `eks-user` and associate the `AmazonEKSClusterAdminPolicy` with it.

This gives the IAM user full administrative access to the Kubernetes cluster.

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
```

---

**End of EKS Cluster Setup Guide**
