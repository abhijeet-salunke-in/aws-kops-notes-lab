# AWS EKS Cluster Setup -- Traditional Managed Node Group Approach

> **Purpose:** This document explains how to create an Amazon EKS
> cluster using the standard EKS control plane and a managed node group,
> prepare its networking and add-ons, and connect to it from a separate
> Manager EC2 instance.
>
> **Scope:** This document covers cluster setup and initial
> administrator access only. It does **not** cover Kubernetes RBAC,
> namespaces, Roles, RoleBindings, Developer access, or Tester access.
>
> **Example values used throughout**
>
>   Item                     Example
>   ------------------------ --------------------------------
>   Cluster name             `Cluster1`
>   AWS Region               `ap-south-1`
>   Node group name          `Cluster1-nodegroup`
>   Manager EC2 name         `eks-manager`
>   IAM administrator user   `eks-user`
>   CNI IAM role             `eks-cni-plugin-role-cluster1`
>   Example AWS account ID   `144410074489`
>
> Replace these example values with the values in your own AWS account.

------------------------------------------------------------------------

## 1. Understand the architecture before creating resources

Amazon EKS runs the Kubernetes control plane for you. The control plane
contains the Kubernetes API server and other control-plane components.
Your worker nodes run application Pods.

For this setup, the main components are:

-   **EKS cluster:** The managed Kubernetes control plane.
-   **Managed node group:** A group of EC2 worker nodes managed through
    EKS.
-   **EKS cluster IAM role:** Allows the EKS service to manage the AWS
    resources required for the control plane.
-   **Node IAM role:** Gives worker nodes the AWS permissions they need
    to join the cluster and pull container images.
-   **EKS add-ons:** Install and manage important Kubernetes components
    such as VPC CNI, kube-proxy and CoreDNS.
-   **VPC CNI IAM role:** Gives the VPC CNI component the AWS
    permissions it needs to manage pod networking when using IRSA.
-   **Manager EC2:** An administration machine from which you run AWS
    CLI and `kubectl`.
-   **IAM identity / EKS access entry:** Identifies which AWS principal
    may authenticate to the Kubernetes API and what Kubernetes
    permissions it receives.

### Important: Standard EKS versus EKS Auto Mode

The original notes selected **Quick configuration (with EKS Auto Mode)**
and then manually created a managed node group and configured the VPC
CNI IAM role.

These are different operating models:

-   **EKS Auto Mode** automates more of the compute, networking,
    load-balancing and storage infrastructure. It manages its own node
    provisioning and networking capabilities.
-   **Standard EKS with a managed node group** gives you a conventional
    worker-node setup in which you manage the node group and the
    relevant add-ons.

This guide documents **Standard EKS with a managed node group**, because
that matches the later steps in the practical (manual node group, VPC
CNI add-on and CNI IAM role).

When creating the cluster, choose the standard/custom cluster
configuration rather than Quick configuration with EKS Auto Mode. Do not
enable Auto Mode for this particular walkthrough. If you intentionally
choose Auto Mode, follow the Auto Mode-specific setup instead; do not
blindly repeat the standard node-group and CNI instructions below.

------------------------------------------------------------------------

## 2. Create the EKS cluster (control plane)

1.  Open **AWS Console → Elastic Kubernetes Service (EKS) → Clusters →
    Create cluster**.
2.  Choose the standard/custom cluster configuration, not Quick
    configuration with EKS Auto Mode.
3.  Under cluster configuration, enter:
    -   **Name:** `Cluster1`
    -   **Kubernetes version:** Choose a version currently offered and
        supported in your Region.
    -   **Cluster IAM role:** Create or select an EKS cluster service
        role.
4.  For the cluster role, use the AWS-recommended EKS cluster role
    permissions. The role is assumed by the EKS service; it is not the
    role used by a developer or by a worker node.
5.  Select the VPC and subnets in which EKS should place its network
    interfaces. For a learning cluster, the default VPC can be used if
    it meets the cluster networking requirements. For production, plan
    the VPC, subnets, IP capacity, routing and availability zones
    deliberately.
6.  Review the remaining settings, then create the cluster.

**Why this step exists**

An EKS cluster is the managed Kubernetes control plane. It provides the
Kubernetes API endpoint and coordinates the cluster. The cluster IAM
role allows the EKS service to perform the AWS-side operations needed to
manage the control plane. It does not automatically grant a human user
Kubernetes administrator permissions.

**Important role distinction**

-   **Cluster IAM role:** Selected when creating the EKS cluster;
    trusted by the EKS service.
-   **Node IAM role:** Used by EC2 worker nodes; selected when creating
    the managed node group.
-   **Human administrator identity:** A separate IAM user or role that
    is granted cluster access through an EKS access entry.

In the standard workflow, you do not select a worker-node IAM role as
the cluster service role.

**Wait for:** The cluster status to become `ACTIVE` before continuing.

------------------------------------------------------------------------

## 3. Check cluster networking and endpoint settings

Open **EKS → Clusters → Cluster1 → Networking** and review:

-   VPC ID
-   Subnet IDs
-   Cluster security group
-   Kubernetes API endpoint access settings

The API endpoint can be configured for public access, private access, or
both.

**Why this step exists**

The Manager EC2, worker nodes and Kubernetes API endpoint must be able
to communicate over the required network paths. Security groups, routes,
subnet placement and endpoint settings determine whether that
communication is possible.

**Learning recommendation**

For a simple lab, a public API endpoint with restricted public access
can be convenient. If the Manager EC2 is inside the cluster VPC, private
endpoint access can also be used. For production, prefer private API
endpoint access where practical and restrict all network paths to
approved administration networks.

Do not assume that adding a security-group rule alone makes the endpoint
reachable: routing, endpoint access settings, network ACLs and
security-group rules must all be correct.

------------------------------------------------------------------------

## 4. Install and verify EKS managed add-ons

Open **EKS → Clusters → Cluster1 → Add-ons → Get more add-ons**.

Install or verify these standard add-ons:

  -----------------------------------------------------------------------
  Add-on                              Purpose
  ----------------------------------- -----------------------------------
  `vpc-cni` (Amazon VPC CNI)          Provides pod networking by
                                      assigning VPC network addresses to
                                      Pods and configuring pod network
                                      interfaces.

  `kube-proxy`                        Maintains network rules that allow
                                      Kubernetes Services to route
                                      traffic to the appropriate Pods.

  `coredns`                           Provides DNS-based service
                                      discovery inside the Kubernetes
                                      cluster.
  -----------------------------------------------------------------------

For each add-on:

1.  Select the add-on.
2.  Continue to the configuration page.
3.  Keep the default settings for a basic lab unless you have a reason
    to customize them.
4.  Review and create the add-on.
5.  Wait for its status to become `ACTIVE`.

If an add-on is already installed, verify its status and version rather
than creating a duplicate.

**Why these add-ons exist**

-   Without a working CNI, Pods cannot obtain the required cluster
    network connectivity.
-   kube-proxy implements Service networking on standard EKS worker
    nodes.
-   CoreDNS allows Pods to resolve Kubernetes Service names, for example
    `my-service.my-namespace.svc.cluster.local`.

**Note:** EKS Auto Mode has different built-in networking behavior. This
add-on procedure is for the standard managed-node-group architecture
described in this guide.

------------------------------------------------------------------------

## 5. Create the worker-node IAM role

The worker-node role is used by EC2 instances in the managed node group.

1.  Open **AWS Console → IAM → Roles → Create role**.
2.  Choose **AWS service** as the trusted entity and select the EC2 use
    case.
3.  Attach the required worker-node policies. For a standard managed
    node group, the usual baseline policies are:
    -   `AmazonEKSWorkerNodePolicy`
    -   `AmazonEC2ContainerRegistryPullOnly`
4.  Give the role a clear name, for example:
    -   `Cluster1-NodeRole`
5.  Create the role.

**Why this role exists**

Worker nodes need AWS permissions to register with the EKS cluster,
obtain information needed to operate as nodes and pull container images
from Amazon ECR.

**CNI permission note**

The VPC CNI component also needs AWS permissions to manage networking. A
common least-privilege arrangement is to give `AmazonEKS_CNI_Policy` to
the VPC CNI service account through IRSA or EKS Pod Identity, rather
than leaving that policy on every worker-node role. If you use a
dedicated CNI role in Step 7, do not also grant the same CNI permissions
to the node role unless your chosen configuration specifically requires
it.

------------------------------------------------------------------------

## 6. Create a managed node group

1.  Open **EKS → Clusters → Cluster1 → Compute → Add node group**.
2.  Under node group configuration, enter:
    -   **Name:** `Cluster1-nodegroup`
    -   **Node IAM role:** Select the worker-node role created in Step
        5.
3.  Continue to compute configuration:
    -   **AMI type:** Use an EKS-supported Amazon Linux AMI option
        suitable for the cluster version and architecture.
    -   **Capacity type:** `On-Demand` for a predictable learning
        environment.
    -   **Instance type:** Example: `c7i-flex.large`, if it is available
        in the selected Availability Zones and Region. Choose an
        instance type based on workload, cost and availability.
    -   **Disk size:** `20 GiB` for a small lab, if sufficient for the
        expected images and workloads.
4.  Under scaling configuration, a small lab can use:
    -   **Desired size:** `1`
    -   **Minimum size:** `1`
    -   **Maximum size:** `1`
5.  Review networking settings. Select subnets that belong to the
    cluster VPC and meet the node-group requirements.
6.  Review the configuration and create the node group.
7.  Wait for the node group status to become `ACTIVE`.

**Why this step exists**

The EKS control plane does not run your application containers. Worker
nodes provide the compute capacity on which Kubernetes schedules Pods. A
managed node group lets AWS and EKS manage the EC2 Auto Scaling group
lifecycle and coordinate node registration with the cluster.

**Scaling note**

A desired/minimum/maximum size of `1` is suitable only for a small lab.
It provides no worker-node redundancy. Production clusters normally use
multiple nodes across multiple Availability Zones and scaling settings
appropriate to workload demand.

**Verify the nodes**

After the node group is active, connect with an administrator identity
and run:

``` bash
kubectl get nodes -o wide
```

Expected: the worker node should appear with status `Ready`.

------------------------------------------------------------------------

## 7. Configure VPC CNI permissions with an OIDC provider (IRSA)

This step is for the standard VPC CNI add-on when using **IAM Roles for
Service Accounts (IRSA)**. It gives the VPC CNI Kubernetes service
account the AWS permissions it needs without giving those permissions to
every Pod or relying on broad worker-node permissions.

### 7.1 Get the cluster OIDC issuer URL

1.  Open **EKS → Clusters → Cluster1 → Overview / Cluster details**.
2.  Find the **OpenID Connect provider URL / OIDC issuer URL**.
3.  Copy the URL.

It will look similar to:

``` text
https://oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLEOIDCID
```

Use the actual URL shown for your cluster; do not copy an example URL.

### 7.2 Add the OIDC identity provider in IAM

1.  Open **IAM → Identity providers → Add provider**.
2.  Select provider type **OpenID Connect**.
3.  Paste the cluster OIDC issuer URL as the provider URL.
4.  Set the audience to:

``` text
sts.amazonaws.com
```

5.  Add the provider.

**Why this step exists**

IRSA uses the EKS cluster's OIDC issuer to identify Kubernetes service
accounts. AWS STS can validate a service-account token from that issuer
and issue temporary AWS credentials to the IAM role trusted by that
service account.

### 7.3 Create the CNI IAM role

1.  Open **IAM → Roles → Create role**.
2.  Select **Web identity** as the trusted entity type.
3.  Select the OIDC provider created in Step 7.2.
4.  Select audience `sts.amazonaws.com`.
5.  Attach the policy:

``` text
AmazonEKS_CNI_Policy
```

6.  Name the role:

``` text
eks-cni-plugin-role-cluster1
```

7.  Create the role.

**Security improvement:** Review the role's trust policy after creation.
Restrict it to the VPC CNI service account, normally
`system:serviceaccount:kube-system:aws-node`, and the intended cluster
OIDC provider. Do not leave a broad trust policy that allows arbitrary
service accounts from the provider to assume the role.

A typical trust-policy condition uses the OIDC issuer's `sub` claim for:

``` text
system:serviceaccount:kube-system:aws-node
```

and its `aud` claim for:

``` text
sts.amazonaws.com
```

### 7.4 Associate the role with the VPC CNI add-on

1.  Open **EKS → Clusters → Cluster1 → Add-ons**.
2.  Select **Amazon VPC CNI**.
3.  Choose **Edit**.
4.  In the IAM role / service-account role field, select:

``` text
eks-cni-plugin-role-cluster1
```

5.  Save the changes and wait for the add-on to become `ACTIVE`.

**Why this step exists**

Creating the OIDC provider and IAM role is not enough by itself. The VPC
CNI add-on must be configured to use that role. This associates the CNI
service account with the IAM permissions it needs.

**Alternative:** EKS Pod Identity is another way to provide AWS
permissions to Kubernetes workloads. It can be used instead of IRSA when
supported and configured for the add-on. Do not configure both methods
unnecessarily.

------------------------------------------------------------------------

## 8. Create a separate Manager EC2 instance

A Manager EC2 is an administration machine used to run AWS CLI,
`kubectl` and other cluster-management tools. It is separate from the
EKS worker nodes.

1.  Open **EC2 → Instances → Launch instances**.
2.  Enter:
    -   **Name:** `eks-manager`
    -   **AMI:** Amazon Linux (a currently supported Amazon Linux image)
    -   **Instance type:** `t3.small` as a small learning-lab example;
        select a larger size if required.
    -   **Key pair:** Select or create a key pair and store the private
        key securely.
    -   **VPC and subnet:** Place the Manager EC2 where it can reach the
        EKS API endpoint.
    -   **Security group:** Use a dedicated security group for the
        Manager EC2.
3.  Launch the instance.

**Why this step exists**

The Manager EC2 provides a consistent place to administer the cluster
without installing administration tools on worker nodes. Worker nodes
should run workloads, not act as general-purpose administrator
workstations.

**Production recommendation**

Instead of putting long-lived IAM user access keys on the Manager EC2,
attach a dedicated EC2 IAM role (instance profile) with only the AWS
permissions needed for administration. Use a controlled human identity
such as IAM Identity Center for interactive access where appropriate.

------------------------------------------------------------------------

## 9. Allow Manager EC2 network access to the EKS API endpoint

1.  Open **EC2 → Instances → eks-manager → Security**.
2.  Copy the Manager EC2 security group ID.
3.  Open **EKS → Clusters → Cluster1 → Networking**.
4.  Open the cluster security group.
5.  If required by your endpoint configuration, add an inbound rule:
    -   **Type:** HTTPS
    -   **Protocol:** TCP
    -   **Port:** `443`
    -   **Source:** The Manager EC2 security group ID
6.  Save the rule.

**Why this step exists**

The Kubernetes API server uses HTTPS on TCP port 443. The security-group
rule allows network traffic from the Manager EC2 security group to the
cluster security group.

**Important networking qualification**

This rule is not universally required in every EKS network design.
Whether it is needed depends on public/private endpoint settings and the
security-group rules already present. For a private endpoint, the
Manager EC2 must have VPC network connectivity and the required
security-group access. For a public endpoint, public endpoint access
CIDRs and the Manager EC2's outbound path also matter.

Do not open port 443 to `0.0.0.0/0` just to make the connection work.
Restrict access to the required source.

------------------------------------------------------------------------

## 10. Create an IAM identity for initial cluster administration

This is the original learning-lab approach using an IAM user. It is
included to document the practical, but it is not the preferred
production pattern.

1.  Open **IAM → Users → Create user**.
2.  Enter a name, for example:

``` text
eks-user
```

3.  Select **Attach policies directly**.
4.  Create a custom IAM policy for the AWS API permission needed to
    retrieve cluster connection details.
5.  For this workflow, the user needs `eks:DescribeCluster` on the
    intended cluster. Example policy:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "eks:DescribeCluster",
      "Resource": "arn:aws:eks:ap-south-1:144410074489:cluster/Cluster1"
    }
  ]
}
```

Replace the account ID, Region and cluster name with your own values.

6.  Name the policy, for example:

``` text
EKSDescribeClusterPolicy
```

7.  Attach the policy to `eks-user` and create the user.
8.  If following this IAM-user lab, create an access key for CLI use and
    store it securely.

### Important: AWS IAM permissions are not Kubernetes permissions

The IAM policy above allows the AWS CLI to call `eks:DescribeCluster`,
which is used by `aws eks update-kubeconfig` to retrieve the cluster
endpoint and certificate information.

It does **not** make the user a Kubernetes administrator.

Kubernetes API authentication and authorization are separate. The IAM
principal must also be registered with the EKS cluster using an EKS
access entry and granted Kubernetes permissions through an EKS access
policy or Kubernetes RBAC.

### Why not use `eks:*`?

The original notes used:

``` json
{
  "Effect": "Allow",
  "Action": "eks:*",
  "Resource": "*"
}
```

That is much broader than necessary for retrieving cluster details. It
allows the IAM user to call many EKS management APIs and should not be
used merely to connect `kubectl`.

For production, avoid long-lived IAM user access keys. Prefer IAM
Identity Center, federated access and IAM roles with temporary
credentials.

------------------------------------------------------------------------

## 11. Install AWS CLI and kubectl on Manager EC2

Connect to the Manager EC2 using SSH.

### 11.1 Install AWS CLI

Check whether AWS CLI is already installed:

``` bash
aws --version
```

If it is not installed, install the AWS CLI v2 using the official AWS
installation instructions for your operating system.

### 11.2 Install kubectl

Download the latest stable `kubectl` binary for Linux x86-64:

``` bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Download its checksum:

``` bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
```

Validate the download:

``` bash
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Install it:

``` bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify:

``` bash
kubectl version --client
```

**Why this step exists**

-   AWS CLI authenticates to AWS and retrieves EKS cluster connection
    information.
-   `kubectl` is the Kubernetes command-line client. It communicates
    with the Kubernetes API server to inspect and manage Kubernetes
    resources.

**Version note:** Use a `kubectl` version supported by the Kubernetes
version of your EKS cluster. Kubernetes supports `kubectl` within one
minor version older or newer than the API server.

------------------------------------------------------------------------

## 12. Configure AWS CLI credentials on Manager EC2

### Learning-lab IAM-user method

If using the IAM user created in Step 10, configure a named profile:

``` bash
aws configure --profile eks-user
```

Enter the user's values when prompted:

``` text
AWS Access Key ID: <your_access_key>
AWS Secret Access Key: <your_secret_key>
Default region name: ap-south-1
Default output format: json
```

Verify which identity the profile uses:

``` bash
aws sts get-caller-identity --profile eks-user
```

**Why this step exists**

AWS CLI needs credentials to make AWS API calls. A named profile keeps
this identity separate from other profiles on the Manager EC2.

**Security warning**

Do not put access keys in shell scripts, Git repositories, screenshots
or shared documents. Do not share the Secret Access Key. If an access
key is exposed, deactivate and rotate it immediately.

### Production method

If an IAM role is attached to the Manager EC2 instance, AWS CLI can
obtain temporary credentials from the EC2 instance profile. In that
case, do not run `aws configure` with permanent user keys. Verify the
attached role using:

``` bash
aws sts get-caller-identity
```

------------------------------------------------------------------------

## 13. Create or update the kubeconfig file

Run:

``` bash
aws eks update-kubeconfig \
  --name Cluster1 \
  --region ap-south-1 \
  --profile eks-user
```

If using the EC2 instance profile instead of a named IAM user profile,
omit `--profile eks-user`.

Expected output is similar to:

``` text
Added new context arn:aws:eks:ap-south-1:144410074489:cluster/Cluster1
to /home/ec2-user/.kube/config
```

**Why this step exists**

The kubeconfig file tells `kubectl` how to connect to the Kubernetes API
server. It stores cluster endpoint and certificate information and
specifies an authentication mechanism. For EKS, the AWS CLI exec plugin
obtains a short-lived authentication token when `kubectl` needs one.

The kubeconfig update does not itself grant Kubernetes permissions.

------------------------------------------------------------------------

## 14. Create an EKS access entry for the administrator

If the IAM identity used by `kubectl` is not already authorized, it must
be added to the cluster.

1.  Open **EKS → Clusters → Cluster1 → Access**.
2.  Check that the cluster authentication mode supports access entries:
    -   `API`, or
    -   `API_AND_CONFIG_MAP`.
3.  Under **IAM access entries**, choose **Create access entry**.
4.  Select the IAM principal ARN for `eks-user`.
5.  Choose principal type **Standard**.
6.  To grant initial administrator access for this learning lab,
    associate:
    -   **Access policy:** `AmazonEKSClusterAdminPolicy`
    -   **Access scope:** `Cluster`
7.  Review and create the access entry.

**Why this step exists**

The access entry tells EKS which IAM principal is allowed to
authenticate to the Kubernetes API and associates it with the configured
Kubernetes authorization mechanism. `AmazonEKSClusterAdminPolicy` grants
cluster-wide Kubernetes administrator permissions.

**Important distinction**

-   `eks:DescribeCluster` is an AWS IAM permission used to retrieve
    cluster information.
-   `AmazonEKSClusterAdminPolicy` is an EKS access policy that grants
    Kubernetes cluster-admin permissions.
-   These are different permissions evaluated at different layers.

For a production environment, use an approved human identity or role,
restrict administrator access, and grant day-to-day users only the
permissions they need.

------------------------------------------------------------------------

## 15. Verify cluster access from Manager EC2

After the access entry has been created, run the kubeconfig command
again if needed:

``` bash
aws eks update-kubeconfig \
  --name Cluster1 \
  --region ap-south-1 \
  --profile eks-user
```

Check the Kubernetes nodes:

``` bash
kubectl get nodes -o wide
```

Check Pods in all namespaces:

``` bash
kubectl get pods -A
```

Check the system namespace:

``` bash
kubectl get pods -n kube-system
```

Check cluster information:

``` bash
kubectl cluster-info
```

**Expected results**

-   The API server responds successfully.
-   Worker nodes appear with status `Ready`.
-   System Pods are present in `kube-system`.
-   The cluster can return Kubernetes resources.

If you run:

``` bash
kubectl get pods
```

and see:

``` text
No resources found in default namespace.
```

that means the request succeeded but there are no Pods in the `default`
namespace. It does not mean the entire cluster is empty or that system
components are missing. Use `kubectl get pods -A` to inspect Pods in all
namespaces.

------------------------------------------------------------------------

## 16. Troubleshooting common connection issues

### Error: `You must be logged in to the server`

Possible causes:

-   The IAM principal is missing an EKS access entry.
-   The access entry is for a different IAM principal than the
    credentials currently in use.
-   The principal has not been granted Kubernetes permissions.
-   The AWS CLI profile is using different credentials from the ones
    expected.

Checks:

``` bash
aws sts get-caller-identity --profile eks-user
```

``` bash
aws eks list-access-entries \
  --cluster-name Cluster1 \
  --region ap-south-1
```

Confirm that the IAM ARN returned by `get-caller-identity` matches the
principal ARN in the EKS access entry.

### Error: `AccessDeniedException` for `eks:DescribeCluster`

The IAM identity used by AWS CLI does not have permission to call
`eks:DescribeCluster` on the requested cluster. Check the IAM policy,
profile and cluster ARN.

### Error: timeout or inability to reach the API server

Check:

-   EKS endpoint public/private access settings.
-   Manager EC2 VPC and subnet placement.
-   Route tables and network ACLs.
-   Manager EC2 outbound rules.
-   Cluster security-group inbound rules.
-   DNS resolution and endpoint reachability.

### Nodes are not `Ready`

Check:

-   Node group status in the EKS console.
-   Node IAM role and required policies.
-   Subnet IP availability and routing.
-   VPC CNI add-on health.
-   kube-proxy and CoreDNS add-on status.
-   Node and cluster security-group communication.

Useful commands:

``` bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl describe node <node-name>
```

------------------------------------------------------------------------

## 17. Final setup checklist

  ------------------------------------------------------------------------
                           No. Task                  Expected result
  ---------------------------- --------------------- ---------------------
                             1 Create standard EKS   Cluster status
                               cluster               `ACTIVE`

                             2 Review VPC and        Correct VPC, subnets
                               endpoint networking   and endpoint settings

                             3 Install/verify VPC    Add-ons `ACTIVE`
                               CNI, kube-proxy and   
                               CoreDNS               

                             4 Create worker-node    Required node
                               IAM role              policies attached

                             5 Create managed node   Node group `ACTIVE`
                               group                 

                             6 Configure VPC CNI IAM CNI add-on uses the
                               role using IRSA       intended role

                             7 Create Manager EC2    Instance running and
                                                     network-reachable

                             8 Configure required    Manager can reach the
                               security-group access EKS API endpoint

                             9 Create administrator  IAM identity
                               IAM identity          available

                            10 Install AWS CLI and   Both commands work
                               kubectl               

                            11 Configure AWS         Correct identity
                               credentials           returned

                            12 Update kubeconfig     Cluster context added

                            13 Create EKS            Administrator
                               administrator access  authorized
                               entry                 

                            14 Verify nodes and Pods Nodes `Ready`; system
                                                     Pods healthy
  ------------------------------------------------------------------------

------------------------------------------------------------------------

## 18. Cleanup and cost considerations

EKS clusters, EC2 instances, EBS volumes, load balancers, public IPv4
addresses and other associated resources can incur charges.

When the lab is finished:

1.  Delete the managed node group.
2.  Delete the EKS cluster.
3.  Terminate the Manager EC2 if it is no longer needed.
4.  Check for leftover EBS volumes, load balancers and Elastic IPs.
5.  Remove IAM users, access keys, custom IAM policies and custom roles
    only if they were created solely for this lab and are no longer
    needed.
6.  Check CloudWatch log groups if cluster logging was enabled.

Do not delete shared VPCs, subnets, security groups or IAM roles that
other workloads use.

------------------------------------------------------------------------

## Key concepts to remember

  -----------------------------------------------------------------------
  Component                           Main responsibility
  ----------------------------------- -----------------------------------
  EKS cluster IAM role                Allows the EKS service to manage
                                      control-plane-related AWS resources

  Node IAM role                       Gives worker nodes required AWS
                                      permissions

  VPC CNI                             Provides Pod networking

  kube-proxy                          Implements Kubernetes Service
                                      networking

  CoreDNS                             Provides in-cluster DNS

  OIDC provider                       Establishes trust for Kubernetes
                                      service-account identity through
                                      IRSA

  CNI IAM role                        Grants AWS networking permissions
                                      to the VPC CNI service account

  Manager EC2                         Provides a machine for cluster
                                      administration

  IAM policy `eks:DescribeCluster`    Allows the AWS CLI to retrieve
                                      cluster details

  EKS access entry                    Connects an IAM principal to EKS
                                      authentication and authorization

  `AmazonEKSClusterAdminPolicy`       Grants cluster-wide Kubernetes
                                      administrator permissions

  kubeconfig                          Stores cluster connection and
                                      authentication configuration

  kubectl                             Sends commands to the Kubernetes
                                      API server
  -----------------------------------------------------------------------

**End result:** A standard Amazon EKS cluster with a managed EC2 node
group, required networking and DNS add-ons, a separate Manager EC2, and
an IAM administrator identity authorized to manage the Kubernetes
cluster.
