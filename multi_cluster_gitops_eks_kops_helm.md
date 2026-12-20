# Multi-Cluster GitOps: EKS + KOPS with Argo CD and Helm

## 1. Project overview

This project deploys the same Node.js Todo application to two Kubernetes
clusters:

-   **Amazon EKS** --- managed Kubernetes cluster.
-   **KOPS** --- self-managed Kubernetes cluster.
-   **Argo CD** --- installed on EKS and used as the central GitOps
    controller for both clusters.
-   **clusters-manager EC2** --- administration machine used to
    configure and operate both clusters.
-   **GitHub Actions** --- CI/CD pipeline that tests the code, builds
    and scans the Docker image, pushes it to Amazon ECR, and updates the
    Helm chart image tag in Git.
-   **Helm** --- packages the Kubernetes resources into a reusable
    chart. Argo CD renders the chart and deploys its resources.

### High-level flow

``` text
Developer pushes code to GitHub (main)
                 |
                 v
        GitHub Actions pipeline
        1. ESLint and unit tests
        2. Build Docker image
        3. Trivy image scan
        4. Push image to Amazon ECR
        5. Update helm/values.yaml image tag
                 |
                 v
       Git repository is updated
                 |
                 v
         Argo CD on EKS detects
           the desired-state change
                 |
           +-----+-----+
           |           |
           v           v
         EKS          KOPS
       Application  Application
```

**Important:** The manager EC2 is an administration machine. The
application pods run on the EKS and KOPS worker nodes. Argo CD runs on
EKS and connects to the KOPS Kubernetes API remotely.

------------------------------------------------------------------------

## 2. Environment details

The values below describe this project. Replace them if your environment
changes.

  ---------------------------------------------------------------------------------------------------------
  Item                                Value
  ----------------------------------- ---------------------------------------------------------------------
  AWS region                          `ap-southeast-2`

  EKS cluster                         `cluster1`

  EKS context                         `eks-cluster1`

  KOPS cluster                        `abhi.k8s.local`

  KOPS context                        `abhi.k8s.local`

  KOPS state store                    `s3://abhis-kops-v1`

  Manager EC2                         `clusters-manager`

  Argo CD namespace                   `argocd`

  Argo CD version                     `v3.6.7`

  Argo CD Project                     `multi-cluster-project`

  EKS Application                     `eks-nodejs-todo-app`

  KOPS Application                    `kops-nodejs-todo-app`

  Application namespace               `default`

  Git branch                          `main`

  Git repository                      `https://github.com/abhijeet-salunke-in/GitActions-nodejs-cicd.git`

  Helm chart path                     `helm`
  ---------------------------------------------------------------------------------------------------------

The AWS account ID and credentials are intentionally not included in
this document. Use GitHub Actions secrets and IAM roles rather than
putting credentials in source control.

------------------------------------------------------------------------

## 3. Create the EKS cluster

Create the EKS cluster in the AWS Console or with the AWS CLI.

The project used an EKS cluster named `cluster1` in `ap-southeast-2`.

Make sure the cluster has:

-   A working Kubernetes control plane.
-   A managed node group with worker nodes.
-   Required EKS add-ons, such as VPC CNI and kube-proxy.
-   An IAM role for the worker nodes.
-   Network access appropriate for the manager EC2 and the later Argo
    CD-to-KOPS connection.

**Why?** EKS provides the first Kubernetes environment. We install Argo
CD here so it can act as the central GitOps controller.

------------------------------------------------------------------------

## 4. Create and configure the manager EC2

Create an EC2 instance to administer both clusters. In this project it
is called `clusters-manager`.

Connect to it using SSH or EC2 Instance Connect.

Install and configure the tools needed for the project:

-   AWS CLI
-   `kubectl`
-   KOPS
-   Argo CD CLI
-   Helm
-   Git

Check that commands are available:

``` bash
aws --version
kubectl version --client
kops version
argocd version --client
helm version
git --version
```

**Why?** A dedicated management machine gives us one place to run
administration commands for both clusters. It does not host the
application workload.

### AWS identity and permissions

Configure AWS access for the manager EC2 using an attached IAM instance
profile/role where possible. Grant only the permissions required to
manage the relevant EKS, KOPS, EC2, IAM and S3 resources.

Avoid hardcoding AWS access keys in scripts or Git repositories. If
long-lived keys were exposed, deactivate/rotate them.

------------------------------------------------------------------------

## 5. Configure access to EKS from the manager EC2

Run:

``` bash
aws eks update-kubeconfig \
  --region ap-southeast-2 \
  --name cluster1
```

List contexts:

``` bash
kubectl config get-contexts
```

Check the EKS nodes:

``` bash
kubectl --context eks-cluster1 get nodes
```

**Why?** `update-kubeconfig` adds the EKS cluster connection details and
authentication configuration to the manager's kubeconfig. The context
lets `kubectl` select the EKS cluster.

------------------------------------------------------------------------

## 6. Create/configure the KOPS cluster

KOPS manages a Kubernetes cluster using AWS infrastructure. Configure
its state store:

``` bash
export KOPS_STATE_STORE=s3://abhis-kops-v1
```

The KOPS state store contains the cluster's desired configuration and
state. Ensure the manager EC2 IAM role can access the bucket.

Create or manage the KOPS cluster using the project's KOPS configuration
and installation procedure. The exact `kops create cluster` command
depends on the chosen topology, network, zones, instance types, and KOPS
version; use the command matching the actual cluster configuration
rather than copying an unrelated example.

After the cluster is created and validated, update kubeconfig:

``` bash
kops export kubeconfig abhi.k8s.local
```

Check contexts and nodes:

``` bash
kubectl config get-contexts
kubectl --context abhi.k8s.local get nodes
```

**Why?** The manager now has a kubeconfig context for KOPS as well as
EKS. A context is a local client configuration; it does not by itself
register the cluster with Argo CD.

### Verify both clusters

``` bash
kubectl --context eks-cluster1 get nodes
kubectl --context abhi.k8s.local get nodes
```

Both clusters should show their expected nodes as `Ready`.

------------------------------------------------------------------------

## 7. Install Argo CD on EKS

Create the namespace:

``` bash
kubectl --context eks-cluster1 create namespace argocd
```

Install the Argo CD release selected for this project:

``` bash
kubectl --context eks-cluster1 apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```

Check the pods:

``` bash
kubectl --context eks-cluster1 get pods -n argocd
```

Check the deployments:

``` bash
kubectl --context eks-cluster1 get deployments -n argocd
```

If the ApplicationSet controller requires its CRD, apply the matching
Argo CD CRD manifests for the same version:

``` bash
kubectl --context eks-cluster1 apply --server-side -k \
  "https://github.com/argoproj/argo-cd/manifests/crds?ref=v3.6.7"
```

Then check the ApplicationSet controller:

``` bash
kubectl --context eks-cluster1 rollout status \
  deployment/argocd-applicationset-controller -n argocd
```

**Why?** Argo CD continuously compares the desired configuration in Git
with the live Kubernetes resources. Installing it on EKS gives us one
central controller.

------------------------------------------------------------------------

## 8. Access the Argo CD UI and CLI

For temporary testing, port-forward the Argo CD server:

``` bash
kubectl --context eks-cluster1 port-forward \
  --address 0.0.0.0 \
  svc/argocd-server \
  -n argocd 8080:443
```

Open:

``` text
https://<MANAGER-EC2-PUBLIC-IP>:8080
```

The browser may warn about the self-signed certificate. This is expected
for the default installation.

Retrieve the initial admin password:

``` bash
kubectl --context eks-cluster1 -n argocd get secret \
  argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
echo
```

Log in with the CLI:

``` bash
argocd login localhost:8080 \
  --username admin \
  --password "<INITIAL-ADMIN-PASSWORD>" \
  --insecure
```

Check the CLI:

``` bash
argocd version
```

**Security:** Do not expose port `8080` to the entire internet. Restrict
the EC2 security-group inbound rule to your trusted IP for temporary
testing. Prefer private access through VPN or an SSH tunnel for ongoing
administration. Change the initial admin password and use appropriate
accounts/RBAC.

------------------------------------------------------------------------

## 9. Verify network connectivity from Argo CD to KOPS

Argo CD runs inside EKS, so it must be able to reach the KOPS Kubernetes
API endpoint.

Check the KOPS API endpoint:

``` bash
kubectl --context abhi.k8s.local cluster-info
```

Check the network path from an appropriate test pod in EKS to the KOPS
API endpoint. A response such as HTTP `401 Unauthorized` can indicate
that the endpoint is reachable but the test request is unauthenticated.
It does **not** prove that Argo CD has authorization.

Check the AWS network configuration, routing, security groups and
network ACLs as needed. Allow only the required API traffic between the
Argo CD environment and the KOPS API endpoint.

**Why?** Registering a remote cluster is not enough if the Argo CD pods
cannot reach its Kubernetes API server.

------------------------------------------------------------------------

## 10. Register KOPS with Argo CD

The manager EC2 already has the KOPS kubeconfig context. Register it:

``` bash
argocd cluster add abhi.k8s.local --name kops-cluster
```

List registered clusters:

``` bash
argocd cluster list
```

Expected destinations include:

-   `https://kubernetes.default.svc` --- the in-cluster EKS destination.
-   The KOPS API server URL --- registered as `kops-cluster`.

**Why?** Argo CD needs a registered destination and credentials to
manage a remote Kubernetes cluster. The `argocd cluster add` command
configures the required access for Argo CD. Review and restrict the
generated permissions according to your security requirements.

------------------------------------------------------------------------

## 11. Create an Argo CD Project

Create the project named:

``` text
multi-cluster-project
```

An Argo CD Project (`AppProject`) groups Applications and provides
policy boundaries. Configure it to allow the intended Git repository,
both destination clusters, the required namespaces and only the
Kubernetes resource kinds the application needs.

**Why?** The Project is a logical grouping and security boundary. It is
not the component that performs synchronization.

------------------------------------------------------------------------

## 12. Create two Argo CD Applications

Create two separate Applications in the `multi-cluster-project`.

  ------------------------------------------------------------------------------------
  Setting                 EKS Application                    KOPS Application
  ----------------------- ---------------------------------- -------------------------
  Name                    `eks-nodejs-todo-app`              `kops-nodejs-todo-app`

  Project                 `multi-cluster-project`            `multi-cluster-project`

  Repository              Same GitHub repository             Same GitHub repository

  Branch                  `main`                             `main`

  Current chart path      `helm`                             `helm`

  Destination             `https://kubernetes.default.svc`   Registered KOPS API
                                                             server

  Namespace               `default`                          `default`

  Sync policy             Automated                          Automated

  Prune                   Enabled                            Enabled
  ------------------------------------------------------------------------------------

Before the Helm migration, the source path was `k8s`. After the
migration, both Applications must use the chart directory `helm`.

Check the Applications:

``` bash
argocd app list
argocd app get eks-nodejs-todo-app
argocd app get kops-nodejs-todo-app
```

**Why two Applications?** Each Argo CD Application has one destination
cluster. We therefore need one Application for EKS and another for KOPS,
even though both use the same Git repository and chart.

**Why automated sync?** Argo CD can apply Git changes without requiring
a manual sync each time.

**Why prune?** When enabled, Argo CD can delete resources that were
previously managed by the Application but have been removed from the
desired Git configuration. Use it carefully.

------------------------------------------------------------------------

## 13. Verify the application in both clusters

Check Deployments and Services:

``` bash
kubectl --context eks-cluster1 get deployments,services -n default
kubectl --context abhi.k8s.local get deployments,services -n default
```

Check pods:

``` bash
kubectl --context eks-cluster1 get pods -n default
kubectl --context abhi.k8s.local get pods -n default
```

Check an unhealthy pod:

``` bash
kubectl --context eks-cluster1 describe pod <POD-NAME> -n default
kubectl --context abhi.k8s.local describe pod <POD-NAME> -n default
```

Check the image configured in each Deployment:

``` bash
kubectl --context eks-cluster1 get deployment \
  gitactions-nodejs-deployment -n default \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
echo

kubectl --context abhi.k8s.local get deployment \
  gitactions-nodejs-deployment -n default \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
echo
```

**Why?** Argo CD showing `Synced` means the desired resources have been
applied. Check `Healthy`, pod readiness and application behavior as
well; synchronization alone does not guarantee that the application is
functioning.

------------------------------------------------------------------------

## 14. Install Helm CLI on the manager EC2

Install Helm 3 CLI:

``` bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

``` bash
helm version
```

The project manager reported Helm `v3.22.2`.

Check releases in each context:

``` bash
helm list -A --kube-context eks-cluster1
helm list -A --kube-context abhi.k8s.local
```

An empty list is not necessarily an error. Argo CD can render and deploy
Helm charts without creating Helm CLI-managed release records in the
same way as a direct `helm install`.

**Why install Helm on the manager only?** The Helm CLI is a client tool.
It is useful for creating, linting and testing charts. Argo CD has
built-in Helm rendering support, so Helm does not need to be installed
on the Kubernetes worker nodes.

------------------------------------------------------------------------

## 15. Helm chart structure

The repository already contains a `helm/` directory. The chart should
have a structure similar to:

``` text
helm/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml
```

-   `Chart.yaml` contains chart metadata such as name and version.
-   `values.yaml` contains configurable values, including the image
    repository and tag.
-   `templates/` contains Kubernetes resource templates.

Example image values:

``` yaml
image:
  repository: <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/nodejs-todo-repo
  tag: "initial-tag"
```

The Deployment template should reference these values rather than
hardcoding an image tag.

Validate the chart from the repository root:

``` bash
helm lint ./helm
helm template nodejs-todo ./helm
```

**Why?** Helm templates allow the same Kubernetes resource definitions
to be configured with values and reused across environments.

------------------------------------------------------------------------

## 16. Update both Argo CD Application paths

Edit both Argo CD Applications and change their source path:

From:

``` yaml
path: k8s
```

To:

``` yaml
path: helm
```

Keep the repository URL and branch as intended:

``` yaml
repoURL: https://github.com/abhijeet-salunke-in/GitActions-nodejs-cicd.git
targetRevision: main
path: helm
```

Keep each Application's destination different:

-   EKS Application → `https://kubernetes.default.svc`
-   KOPS Application → registered KOPS API server URL.

**Why?** Argo CD now reads the Helm chart from Git, renders its
templates and applies the resulting Kubernetes resources to each
destination cluster.

------------------------------------------------------------------------

## 17. GitHub Actions CI/CD pipeline

The pipeline runs when code is pushed to `main`.

Its stages are:

1.  **Code quality and unit testing** --- install Node.js dependencies,
    run ESLint and unit tests.
2.  **Build Docker image** --- build the image using the Git commit SHA
    as its tag and upload it as an artifact for later jobs.
3.  **Trivy image scan** --- download and scan the built image for
    vulnerabilities.
4.  **Push image to AWS ECR** --- authenticate to AWS, log in to ECR,
    tag and push the image.
5.  **Update Helm image tag** --- update `helm/values.yaml` with the new
    Git commit SHA and push the change to `main`.

### Stage 5: Update Helm image tag

This is the Stage 5 used by the project:

``` yaml
  # ==========================================
  # STAGE 5: UPDATE HELM IMAGE TAG
  # ==========================================

  update-helm:
    name: 5 - Update Helm Image Tag
    needs: push-to-ecr
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v4
        with:
          ref: main
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Update Helm Image Tag
        run: |
          sed -i "s/^  tag:.*/  tag: \"${GITHUB_SHA}\"/" helm/values.yaml

          echo "Updated Helm image configuration:"
          grep -A 2 "^image:" helm/values.yaml

      - name: Commit and Push Helm Changes
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"

          git add helm/values.yaml

          if git diff --cached --quiet; then
            echo "No Helm changes to commit."
          else
            git commit -m "Update Node.js Helm image to ${GITHUB_SHA}"
            git push origin HEAD:main
          fi
```

The `sed` command assumes the `tag` line in `helm/values.yaml` starts
with exactly two spaces. Confirm that the image repository is configured
correctly in the chart and that the Deployment template uses the
configured repository and tag.

The GitHub Actions workflow requires:

-   `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` configured as GitHub
    Actions secrets, or an appropriately configured alternative such as
    OIDC.
-   The AWS identity to have permission to push to the intended ECR
    repository.
-   `GITHUB_TOKEN` with permission to write repository contents. The
    workflow declares `permissions: contents: write`.

**Why update Git after pushing the image?** Git stores the desired
deployment version. Argo CD reads the updated Helm values and deploys
that version. This keeps the deployment configuration in Git.

------------------------------------------------------------------------

## 18. End-to-end verification after a code push

After a successful GitHub Actions run:

### Check the Git commit

Confirm that `helm/values.yaml` contains the new image tag and that the
update was pushed to `main`.

### Check Argo CD

``` bash
argocd app get eks-nodejs-todo-app
argocd app get kops-nodejs-todo-app
```

Look for the expected revision, `Synced` status and `Healthy` health
status.

### Check both Deployments

``` bash
kubectl --context eks-cluster1 get deployment \
  gitactions-nodejs-deployment -n default

kubectl --context abhi.k8s.local get deployment \
  gitactions-nodejs-deployment -n default
```

### Check both pod lists

``` bash
kubectl --context eks-cluster1 get pods -n default
kubectl --context abhi.k8s.local get pods -n default
```

### Check the image in both clusters

``` bash
kubectl --context eks-cluster1 get deployment \
  gitactions-nodejs-deployment -n default \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
echo

kubectl --context abhi.k8s.local get deployment \
  gitactions-nodejs-deployment -n default \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
echo
```

Both should report the expected ECR image repository and new tag.

------------------------------------------------------------------------

## 19. ECR image-pull permissions

Both Kubernetes clusters need to pull the private image from ECR.

For EKS, ensure the worker-node IAM role has the required ECR pull
permissions, commonly provided by `AmazonEC2ContainerRegistryReadOnly`
or an equivalent least-privilege policy.

For KOPS, ensure the worker instances' IAM role or another supported
image-pull authentication method has permission to retrieve the image
from ECR in the correct AWS account and region.

The GitHub Actions identity that pushes an image and the Kubernetes
worker identity that pulls an image have different responsibilities:

-   **CI identity:** Push image to ECR.
-   **Worker-node identity:** Pull image from ECR.

If a pod shows `ImagePullBackOff`, inspect its events:

``` bash
kubectl --context eks-cluster1 describe pod <POD-NAME> -n default
kubectl --context abhi.k8s.local describe pod <POD-NAME> -n default
```

Do not assume the image tag is wrong until the pod events have been
checked.

------------------------------------------------------------------------

## 20. Access the application

The Service type determines how the application can be reached:

``` bash
kubectl --context eks-cluster1 get svc -n default
kubectl --context abhi.k8s.local get svc -n default
```

-   `ClusterIP`: reachable inside the cluster.
-   `NodePort`: reachable through a node address and allocated NodePort,
    subject to network and security-group rules.
-   `LoadBalancer`: normally provisions or uses a cloud load balancer
    and provides an address when provisioning completes.

Do not open arbitrary port ranges to the internet. Restrict inbound
access to trusted source IPs and the actual application port. Confirm
the Service type, port, targetPort and AWS security groups before
choosing a browser URL.

------------------------------------------------------------------------

## 21. Key concepts to remember

  -----------------------------------------------------------------------
  Concept                             Meaning in this project
  ----------------------------------- -----------------------------------
  Manager EC2                         Administration machine for both
                                      clusters

  kubeconfig context                  Selects which cluster a local
                                      Kubernetes client uses

  EKS                                 First Kubernetes cluster

  KOPS                                Second, self-managed Kubernetes
                                      cluster

  Argo CD                             GitOps controller installed on EKS

  Argo CD cluster registration        Gives Argo CD a destination and
                                      credentials for KOPS

  AppProject                          Groups Applications and controls
                                      their allowed
                                      sources/destinations/resources

  Argo CD Application                 Connects one Git source to one
                                      destination cluster

  Automated sync                      Applies detected Git changes
                                      automatically

  Prune                               Removes managed resources deleted
                                      from desired Git state

  Helm chart                          Packages Kubernetes templates and
                                      configurable values

  `values.yaml`                       Stores chart configuration such as
                                      image repository and tag

  Amazon ECR                          Stores versioned Docker images

  GitOps                              Git is the source of truth for the
                                      desired deployment configuration
  -----------------------------------------------------------------------

## 22. Production-readiness checklist

-   [ ] Restrict Argo CD dashboard access; avoid exposing it publicly.
-   [ ] Change the initial Argo CD admin password and configure
    appropriate RBAC.
-   [ ] Use least-privilege IAM roles for manager, EKS nodes, KOPS nodes
    and CI.
-   [ ] Prefer GitHub Actions OIDC to long-lived AWS access keys.
-   [ ] Confirm both clusters can securely reach ECR and pull images.
-   [ ] Restrict network access to the KOPS API server.
-   [ ] Review Argo CD remote-cluster RBAC permissions.
-   [ ] Keep secrets out of Git and Helm values files.
-   [ ] Add readiness and liveness probes to the application Deployment.
-   [ ] Configure resource requests and limits.
-   [ ] Monitor both clusters and application health.
-   [ ] Test rollback and recovery procedures.
-   [ ] Review automated pruning before using it with critical
    workloads.

------------------------------------------------------------------------

## Final summary

The project uses one GitHub repository and one CI/CD pipeline to build,
scan and publish a versioned Node.js image to Amazon ECR. GitHub Actions
updates the Helm chart's image tag in Git. Argo CD, installed centrally
on EKS, reads the chart and synchronizes the application to two separate
destinations: EKS and KOPS.

**Core idea:** GitHub Actions builds and publishes the application
artifact; Git stores the desired deployment version; Argo CD reconciles
that desired state into both Kubernetes clusters.
