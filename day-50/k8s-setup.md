# Day 50 – Kubernetes Architecture and Cluster Setup

## Objective

Understand why Kubernetes is needed, learn its architecture, create a local Kubernetes cluster using kind, and explore it using `kubectl`.

---

## Task 1: Recall the Kubernetes Story

### 1. Why was Kubernetes created? What problem does it solve that Docker alone cannot?

Docker makes it easy to package and run applications inside containers. However, when hundreds of containers need to run across multiple servers, manually managing their deployment, networking, scaling and recovery becomes difficult. Kubernetes was created to automate these operations and maintain the desired state of containerized applications. It is an open-source container orchestration platform.

Kubernetes helps with:

- Scheduling workloads across multiple nodes.
- Restarting failed containers and replacing failed controller-managed Pods.
- Scaling applications manually or automatically when autoscaling is configured.
- Service discovery, load balancing and rolling updates.

**In simple words:** Docker helps build and run containers, while Kubernetes orchestrates containerized applications across a cluster. Kubernetes can use containerd or CRI-O as its container runtime; Docker Engine is not required.

### 2. Who created Kubernetes and what was it inspired by?

Kubernetes was originally developed by Google and introduced as an open-source project in 2014. It was inspired by Google's experience running large-scale workloads using internal systems such as Borg. Google donated Kubernetes to the Cloud Native Computing Foundation (CNCF) in 2015, and it is now developed by an open-source community.

### 3. What does Kubernetes mean?

Kubernetes comes from a Greek word meaning helmsman or pilot — someone who steers a ship. Similarly, Kubernetes manages and coordinates containerized workloads.

It is abbreviated as **K8s** because there are eight letters between K and s.

---

## Task 2: Kubernetes Architecture

A Kubernetes cluster consists of a control plane and one or more nodes. The control plane manages the cluster, while nodes run application workloads. A local single-node cluster can perform both roles on the same node.

### Architecture diagram

```text
                       User / DevOps Engineer
                                |
                             kubectl
                                |
                                v
+----------------------------------------------------------------+
|                         CONTROL PLANE                          |
|                                                                |
|   +----------------+     +----------------+     +----------+   |
|   | kube-scheduler |<--->| kube-apiserver |<--->|   etcd   |   |
|   +----------------+     +----------------+     +----------+   |
|                                  ^                             |
|                                  |                             |
|                                  v                             |
|                     +-------------------------+                |
|                     | kube-controller-manager |                |
|                     +-------------------------+                |
|                                                                |
+----------------------------------|-----------------------------+
                                   |
                            Kubernetes API
                                   |
               +-------------------+-------------------+
               |                                       |
               v                                       v
+-------------------------------+     +-------------------------------+
|         WORKER NODE 1         |     |         WORKER NODE 2         |
|                               |     |                               |
|  +---------+  +------------+  |     |  +---------+  +------------+  |
|  | kubelet |  | kube-proxy |  |     |  | kubelet |  | kube-proxy |  |
|  +---------+  +------------+  |     |  +---------+  +------------+  |
|       |              |        |     |       |              |        |
|       v              v        |     |       v              v        |
|  +-----------+  Service       |     |  +-----------+  Service       |
|  | Container |  Networking    |     |  | Container |  Networking    |
|  | Runtime   |  Rules         |     |  | Runtime   |  Rules         |
|  +-----------+                |     |  +-----------+                |
|       |                       |     |       |                       |
|       v                       |     |       v                       |
|  +-------------------------+  |     |  +-------------------------+  |
|  |          Pods           |  |     |  |          Pods           |  |
|  |  +-------+   +-------+  |  |     |  |  +-------+   +-------+  |  |
|  |  | Pod 1 |   | Pod 2 |  |  |     |  |  | Pod 3 |   | Pod 4 |  |  |
|  |  +-------+   +-------+  |  |     |  |  +-------+   +-------+  |  |
|  +-------------------------+  |     |  +-------------------------+  |
|              ^                |     |              ^                |
|              |                |     |              |                |
|         CNI Plugin            |     |         CNI Plugin            |
|       (Pod Networking)        |     |       (Pod Networking)        |
+-------------------------------+     +-------------------------------+
```

The above one is a conceptual multi-node architecture. The default kind cluster created in Task 4 has only one node, which also runs workloads.

<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/43eb0130-78a9-4f53-b604-2fd9ac8cffa5" />



### Control plane components

| Component | Responsibility |
| --- | --- |
| kube-apiserver | Entry point for Kubernetes API requests. Validates requests and exposes cluster state to other components. |
| etcd | Distributed key-value database that stores Kubernetes API objects and cluster state. |
| kube-scheduler | Selects a suitable node for an unscheduled Pod based on resources, constraints and scheduling policies. |
| kube-controller-manager | Runs controllers that continuously reconcile actual state with desired state. |

### Node components

| Component | Responsibility |
| --- | --- |
| kubelet | Node agent that watches assigned Pod specifications and ensures their containers are running as requested. |
| kube-proxy | Implements Service networking rules so traffic can reach the appropriate backend Pods. Some networking implementations replace it. |
| Container runtime | Pulls container images and runs containers through the Container Runtime Interface (CRI), for example containerd or CRI-O. |
| CNI plugin | Configures Pod networking and enables connectivity between Pods according to the network implementation. |

### What happens when I run `kubectl apply -f pod.yaml`?

1. `kubectl` reads the YAML manifest and sends an API request using the current kubeconfig context.
2. The API server authenticates the client, checks authorization, and performs admission processing and validation.
3. The accepted Pod object is persisted in etcd through the API server.
4. The scheduler watches the API for unscheduled Pods, selects a suitable node, and records the binding through the API server.
5. The kubelet on the selected node observes the assigned Pod and asks the container runtime to create its sandbox and start its containers.
6. The runtime pulls the required images when needed, and Pod networking is configured using the CNI plugin.
7. The kubelet reports Pod and container status back to the API server. The Pod can reach `Running` once its containers have been created and at least one is running or starting/restarting.
8. If a matching Service exists, EndpointSlice controllers and the Service networking implementation help route traffic to eligible backend Pods.

The controller manager continuously reconciles relevant resources. For a standalone Pod, it does not create a replacement merely because the Pod disappears. For a Deployment, controllers create and maintain the required replicas.

### What happens if the API server goes down?

- If no healthy API server remains, `kubectl` cannot reliably read or modify cluster resources.
- Existing running containers and previously configured networking can continue working, although normal cluster operations may degrade.
- Scheduling, deployments and controller reconciliation cannot proceed normally until API access is restored.
- In a highly available cluster, another healthy API server can continue serving requests.

### What happens if a worker node goes down?

- Workloads on the failed node may become unavailable.
- The control plane detects missing node heartbeats and can mark the node `NotReady` or `Unknown`.
- After applicable toleration and eviction delays, controllers such as ReplicaSets can create replacement Pods on healthy nodes if capacity and scheduling constraints permit.
- A standalone Pod is not automatically recreated on another node. Kubernetes creates replacement Pods rather than moving existing Pods between nodes.
- In a single-node cluster, there is no alternative node for workloads to be scheduled on.

---

## Task 3: Install kubectl

`kubectl` is the command-line client used to communicate with the Kubernetes API server.

### Installation on Linux (amd64)

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```

### Verify installation

```bash
kubectl version --client
```

This displays the installed client version without requiring a running cluster. Keep kubectl within one minor version of the cluster API server.

<!-- Add screenshot after executing the command. -->
![kubectl client version](images/kubectl-version.png)

---

## Task 4: Set Up a Local Kubernetes Cluster

### Tool selected: kind (Kubernetes IN Docker)

I chose kind for this exercise because it uses Docker containers as Kubernetes nodes. It is lightweight, easy to recreate, and useful for local development, Kubernetes practice and CI testing without provisioning separate virtual machines or cloud servers.

### Step 1: Check Docker

```bash
docker --version
docker info
```

Docker must be installed and its daemon accessible before creating the cluster.

### Step 2: Install kind (Linux amd64)

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind version
```

### Step 3: Create the cluster

```bash
kind create cluster --name devops-cluster --wait 120s
```

kind creates a Docker container that acts as a Kubernetes node and configures kubectl to connect to the cluster.

![Cluster creation](images/create-cluster.png)

### Step 4: Verify the cluster

```bash
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
```

Expected result: a node named `devops-cluster-control-plane` with status `Ready` and role `control-plane`. The Kubernetes version and API endpoint depend on the installed versions and local environment.

![Cluster nodes showing Ready](images/cluster-nodes.png)

---

## Task 5: Explore the Cluster

### 1. View cluster information

```bash
kubectl cluster-info
```

Displays the control plane endpoint and information about cluster services such as CoreDNS when available.

### 2. List nodes

```bash
kubectl get nodes
kubectl get nodes -o wide
```

Displays node names, readiness, roles, age and Kubernetes version. The wide output adds details such as IP addresses and container runtime.

### 3. Describe a node

```bash
kubectl describe node devops-cluster-control-plane
```

Displays node conditions, capacity, allocatable resources, labels, assigned Pods and events. This is useful when troubleshooting node or scheduling problems.

![Node details](images/node-details.png)

### 4. List namespaces

```bash
kubectl get namespaces
```

Namespaces logically organize resources within a cluster.

| Namespace | Purpose |
| --- | --- |
| default | Default namespace for namespaced resources when none is specified. |
| kube-system | Core Kubernetes system resources. |
| kube-public | Publicly readable cluster information, where configured. |
| kube-node-lease | Lease objects used for node heartbeats. |
| local-path-storage | May be present in kind for local dynamic storage provisioning. |

![Cluster namespaces](images/namespaces.png)

### 5. List Pods across all namespaces

```bash
kubectl get pods -A
```

`-A` is shorthand for `--all-namespaces`.

![All cluster pods](images/all-pods.png)

### 6. Explore kube-system Pods

```bash
kubectl get pods -n kube-system
```

![Kubernetes system pods](images/kube-system-pods.png)

### Mapping running system Pods to the architecture

| Pod name or prefix | Purpose | Architecture mapping |
| --- | --- | --- |
| etcd-devops-cluster-control-plane | Stores cluster state. | Control plane database |
| kube-apiserver-devops-cluster-control-plane | Handles Kubernetes API requests. | Control plane API server |
| kube-scheduler-devops-cluster-control-plane | Selects nodes for unscheduled Pods. | Control plane scheduler |
| kube-controller-manager-devops-cluster-control-plane | Runs reconciliation controllers. | Control plane controller manager |
| kube-proxy | Implements Service networking rules. | Node networking |
| kindnet | Configures Pod networking in a default kind cluster. | CNI / node networking |
| coredns | Resolves Kubernetes Service names and other DNS queries. | Cluster DNS add-on |

The exact Pod names, counts and networking add-ons can vary by version and configuration. The kubelet and container runtime run as node-level processes rather than ordinary Pods listed in `kube-system`. In kind, these processes run inside the Docker-based node container.

If present, `local-path-provisioner` in the `local-path-storage` namespace provides dynamic local persistent storage.

### Understanding Pod output

| Column | Meaning |
| --- | --- |
| READY | Number of ready containers out of the total regular containers, e.g. `1/1`. |
| STATUS | Displayed Pod status or reason, such as `Running`, `Pending` or `CrashLoopBackOff`. Running alone does not guarantee readiness. |
| RESTARTS | Reported container restart count. Zero does not prove that an application has never had a problem. |
| AGE | Time elapsed since the Pod object was created. |

Expected result: the core system Pods become Running and ready after initialization. Verify the actual status in the terminal before recording the result.

---

## Task 6: Practice Cluster Lifecycle

### Step 1: Delete the cluster

```bash
kind delete cluster --name devops-cluster
kind get clusters
```

Deleting the cluster removes its nodes and cluster resources. This is suitable for a disposable learning cluster, not a cluster containing important workloads or data.

### Step 2: Recreate the cluster

```bash
kind create cluster --name devops-cluster --wait 120s
kubectl get nodes
```

Expected result: a newly created control plane node with status `Ready`.

![Cluster deletion and recreation](images/cluster-lifecycle.png)

### Step 3: Explore Kubernetes contexts

```bash
# Display the active context
kubectl config current-context

# List available contexts
kubectl config get-contexts

# Display merged kubeconfig information
kubectl config view
```

The expected context for this cluster is `kind-devops-cluster`.

![Kubernetes contexts](images/kubeconfig-contexts.png)

### What is a kubeconfig?

A kubeconfig is a configuration file used by kubectl and other Kubernetes clients to determine which cluster to connect to and how to authenticate.

It contains:

- **Clusters:** API server addresses and certificate information.
- **Users:** Authentication configuration or credential references.
- **Contexts:** A combination of a cluster, user and optional default namespace.
- **Current context:** The context used by default for commands.

Default location on Linux:

```text
~/.kube/config
```

The `KUBECONFIG` environment variable or `--kubeconfig` flag can specify alternative files. A context is not necessarily a separate cluster; multiple contexts can refer to the same cluster with different users or namespaces.

**Security:** Never commit your kubeconfig, tokens, private keys or unredacted credentials to GitHub.

---

## Troubleshooting Commands

```bash
# Check Docker daemon accessibility
docker info

# Check available kind clusters
kind get clusters

# Check the active Kubernetes context
kubectl config current-context

# Select the intended cluster context
kubectl config use-context kind-devops-cluster

# Check node and Pod status
kubectl get nodes -o wide
kubectl get pods -A
```

---

## Key Takeaways

- Kubernetes is a container orchestration platform that maintains desired state.
- The control plane manages the cluster, and node components execute workloads.
- The API server is the central interface for Kubernetes API operations.
- kind provides a convenient local Kubernetes environment using Docker.
- kubectl and kubeconfig are essential for interacting with Kubernetes clusters.
- Controller-managed Pods can be replaced after failures, subject to available resources and cluster conditions.

## Official Documentation for Verification

- [What is Kubernetes?](https://kubernetes.io/docs/concepts/overview/)
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Install kubectl on Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/)
- [Organizing Cluster Access Using kubeconfig Files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)

---

**#90DaysOfDevOps | Day 50 | Kubernetes**
