# Karpenter Installation Explained Step by Step

---

## Step 0: Understand the Architecture

Before installing anything, it's important to understand the flow.


Developer Deploys Application
│
▼
Kubernetes Scheduler
│
▼
Pods become Pending
│
▼
Karpenter Controller
│
▼
AWS EC2 Fleet API
│
▼
Launches EC2 Instance
│
▼
Node Joins Kubernetes Cluster
│
▼
Pending Pods Become Running


Think of Karpenter as a **Node Provisioning Engine**.

Kubernetes itself cannot create servers. It only schedules pods onto existing nodes.

When Kubernetes runs out of capacity, Karpenter steps in and says:

> "I see pending pods. I'll create a new EC2 instance."

---

## Step 1: Create the EKS Cluster

Suppose your cluster is called:


production-cluster


At this point, the cluster typically has:

- 2 Managed Nodes

Check nodes:

```bash
kubectl get nodes

Example output:

ip-10-0-1-20
ip-10-0-2-10
Why are managed nodes needed?

Because Karpenter itself must run somewhere.

Initially:

Managed Node
├── CoreDNS
├── kube-proxy
├── VPC CNI
├── Metrics Server
└── Karpenter

Once Karpenter starts, it can create application nodes.

Step 2: Enable IAM OIDC Provider
What is OIDC?

Pods need a way to access AWS securely.

Flow:

Pod
  ↓
Service Account
  ↓
OIDC Token
  ↓
IAM Role
  ↓
AWS Access Granted

This is called IAM Roles for Service Accounts (IRSA).

Without OIDC:

Pod → AWS → Access Denied

With OIDC:

Pod → IAM Role → AWS → EC2 Created

Enable OIDC:

eksctl utils associate-iam-oidc-provider \
  --cluster production-cluster \
  --approve
Step 3: Create the IAM Role for Karpenter

Karpenter needs permissions to manage EC2.

Required permissions include:

ec2:RunInstances
ec2:TerminateInstances
ec2:DescribeInstances
pricing:GetProducts
iam:PassRole
eks:DescribeCluster

Think of IAM role as:

Identity card for Karpenter

Step 4: Install Karpenter CRDs

Before installation:

kubectl get nodepool

Error:

Unknown Resource

After installing CRDs, Kubernetes understands:

NodePool
EC2NodeClass
NodeClaim

Verify:

kubectl api-resources
Step 5: Install Karpenter Controller

Install controller pod:

kubectl get pods

Example:

karpenter-6db5f879f8   Running

It continuously watches the cluster:

Pending Pods → Provision Node
Step 6: Create an EC2NodeClass

This defines how EC2 instances are created.

Includes:

AMI
Subnets
Security Groups
IAM Role
Disk

Example:

spec:
  role: KarpenterNodeRole
  amiSelectorTerms:
  subnetSelectorTerms:
  securityGroupSelectorTerms:
Step 7: Create a NodePool

Defines when and what nodes to create.

Example policies:

CPU architecture: amd64
Capacity: Spot / On-Demand
Max CPU: 500
Expire after: 720h

Logic:

Pending Pods → Check rules → Select instance → Launch
Step 8: Deploy an Application

Example:

100 pods
Each needs 1 CPU

Cluster capacity:

Only 2 CPUs available

Result:

2 Running
98 Pending
Step 9: Karpenter Detects Pending Pods

Karpenter observes:

98 Pending Pods → Need more CPUs

It evaluates AWS instance types and selects optimal ones.

Step 10: EC2 Instance Starts

AWS workflow:

Launch EC2 → Boot → Install kubelet → Join cluster

New node appears:

kubectl get nodes
Step 11: Scheduler Places Pods

Before:

100 Pods → 98 Pending

After:

100 Pods → Running
Step 12: Scale Down

When workload is removed:

kubectl delete deployment demo

Flow:

Node Empty → Consolidation → Terminate EC2 → Save Cost
Full Flow Summary
User Deploys App
        │
        ▼
Pods Created
        │
        ▼
Scheduler
        │
        ▼
Enough Capacity?
     ┌────┴────┐
     │         │
    Yes        No
     │         │
     ▼         ▼
  Running   Pending Pods
               │
               ▼
         Karpenter Watches
               │
               ▼
        Creates EC2 Instance
               │
               ▼
        Node Joins Cluster
               │
               ▼
      Scheduler Retries
               │
               ▼
        Pods Become Running
Conclusion

Karpenter automates node provisioning by reacting to pending pods in Kubernetes and dynamically creating EC2 instances in AWS, ensuring efficient scaling and cost optimization.
