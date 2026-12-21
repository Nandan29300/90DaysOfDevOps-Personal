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

```mermaid
flowchart TB
    U[User / DevOps Engineer] --> K[kubectl]

    subgraph CP["Control Plane"]
        API[kube-apiserver]
        ETCD[(etcd)]
        SCH[kube-scheduler]
        CM[kube-controller-manager]

        API <--> ETCD
        SCH <--> API
        CM <--> API
    end

    K --> API

    subgraph W1["Worker Node 1"]
        KL1[kubelet]
        KP1[kube-proxy]
        CR1[Container Runtime]
        CNI1[CNI Plugin]
        P1[Pods / Containers]
        N1[Service Networking Rules]

        KL1 --> CR1
        CR1 --> P1
        CR1 --> CNI1
        CNI1 -->|Pod Networking| P1
        KP1 --> N1
    end

    subgraph W2["Worker Node 2"]
        KL2[kubelet]
        KP2[kube-proxy]
        CR2[Container Runtime]
        CNI2[CNI Plugin]
        P2[Pods / Containers]
        N2[Service Networking Rules]

        KL2 --> CR2
        CR2 --> P2
        CR2 --> CNI2
        CNI2 -->|Pod Networking| P2
        KP2 --> N2
    end

    API <--> KL1
    API <--> KP1
    API <--> KL2
    API <--> KP2
```


The above one is a conceptual multi-node architecture. The default kind cluster created in Task 4 has only one node, which also runs workloads.


<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/d546c483-25ae-4d6f-9321-aee2bb5e2566" />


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

1. `kubectl` reads the YAML file and sends a request to the API server.
2. The API server validates the request and stores the Pod information in etcd.
3. The scheduler selects a suitable node for the Pod and records the assignment through the API server.
4. The kubelet on the selected node receives the Pod information from the API server.
5. The kubelet instructs the container runtime to pull the required image if needed and create the Pod's containers.
6. The CNI plugin sets up networking for the Pod before the application containers start.
7. The kubelet reports the Pod's status back to the API server.

**Simple flow:**

`kubectl → API Server → Scheduler (node selection) → API Server → kubelet → Container Runtime → Running Pod`

### What happens if the API server goes down?

- We cannot manage the cluster using `kubectl` if no API server is available.
- Existing running Pods can continue working.
- New Pods cannot be scheduled, and cluster changes cannot happen normally.
- Once the API server is restored, normal cluster operations can resume.

### What happens if a worker node goes down?

- Pods running on that node may become unavailable.
- The control plane detects the node failure.
- Kubernetes can create replacement Pods on other healthy nodes if they are managed by a Deployment or similar controller.
- Standalone Pods (Pod created directly without a Deployment or any other controller managing it) are not automatically recreated on other nodes.
- If there is only one node in the cluster, there is no alternative node to run the Pods.

### Standalone Pod vs Deployment-managed Pod

| Scenario | Standalone Pod | Deployment-managed Pod |
|---|---|---|
| Container crashes | Can restart automatically | Can restart automatically |
| Pod gets deleted | Not recreated | Automatically recreated |
| Worker node fails | No replacement Pod | Replacement Pod on a healthy node |
| Automatic scaling | Not supported | Supported with autoscaler (HPA) |

---

## Task 3: Install kubectl

`kubectl` is the command-line client used to communicate with the Kubernetes API server to manage the Kubernetes cluster.

### Installation on Linux (amd64)

### kubectl Version Compatibility

- `kubectl` should be within one minor version (±1) of the Kubernetes API server version.
- For example, if the API server version is `v1.35`:
  - `v1.34`, `v1.35`, and `v1.36` are supported.
  - `v1.33` and `v1.37` are not officially supported.
- Using the same minor version as the API server is recommended.
- This is known as the **Kubernetes Version Skew Policy**.


```bash
uname -m

cd ~
rm -f kubectl kubectl.sha256

type -a kubectl

VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
echo "$VERSION"

# Download kubectl
curl -fLO "https://dl.k8s.io/release/${VERSION}/bin/linux/amd64/kubectl"

curl -fLO "https://dl.k8s.io/release/${VERSION}/bin/linux/amd64/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# Install kubectl
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# refresh the shell's command cache
hash -r

# verify installation
which kubectl

# check the client version
kubectl version --client

# for detailed information
kubectl version --client --output=yaml

# clean up downloaded files
rm -f kubectl kubectl.sha256

```

### kubectl Configuration

- By default, `kubectl` uses the configuration file located at `~/.kube/config`.
- This file is called **kubeconfig** and contains cluster details, user credentials, and contexts.
- It helps `kubectl` connect to the correct Kubernetes cluster.

**Verify cluster connectivity:**

```bash
kubectl cluster-info
```

This command displays the Kubernetes control plane and cluster service endpoints, helping verify that `kubectl` can communicate with the cluster.

**Check versions:**

- `kubectl version --client` — Shows the installed kubectl version.
- `kubectl version` — Shows both the kubectl (client) and Kubernetes API server (server) versions when connected to a cluster.


<img width="1102" height="188" alt="Screenshot from 2026-12-21 22-21-30" src="https://github.com/user-attachments/assets/efc3e646-af67-42b4-9723-2f8d8ba46f60" />

---

## Task 4: Set Up a Local Kubernetes Cluster

### Tool selected: kind (Kubernetes IN Docker)

I chose kind for this exercise because it uses Docker containers as Kubernetes nodes. It is lightweight, easy to recreate, and useful for local development, Kubernetes practice and CI testing without provisioning separate virtual machines or cloud servers.

### Step 1: Check Docker

```bash

# Install docker
sudo apt update
sudo apt install -y docker.io

sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker

docker --version
docker run hello-world
```

Docker must be installed and its daemon accessible before creating the cluster.

### Step 2: Install kind (Linux amd64)

```bash

# Install kind
curl -fLo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64

# give executable permissions
chmod +x ./kind

# move the binary
sudo mv ./kind /usr/local/bin/kind

# verify installation
kind version
```

### Step 3: Create the cluster

```bash
kind create cluster --name devops-cluster --wait 120s
```

kind creates a Docker container that acts as a Kubernetes node and configures kubectl to connect to the cluster. And waits upto 2min (120secs) for cluster to be ready.

<img width="1147" height="339" alt="image" src="https://github.com/user-attachments/assets/b739786e-4f94-4560-a34b-e659f766e096" />


### Step 4: Verify the cluster

```bash
kubectl cluster-info   (shows k8s control-plane API server endpoint and CoreDNS service endpoint)
kubectl get nodes
kubectl get nodes -o wide
```

Expected result: a node named `devops-cluster-control-plane` with status `Ready` and role `control-plane`. The Kubernetes version and API endpoint depend on the installed versions and local environment.
* By default, **KIND** creates **1** node only, which is the **control-plane node**.
* **-o wide** in the kubectl get nodes: gives the detailed information about the nodes such as IP address, OS image, kernel version and container runtime.

<img width="1797" height="372" alt="image" src="https://github.com/user-attachments/assets/d43ffc09-61e6-4ad6-b519-924be653fe61" />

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

<img width="1872" height="991" alt="image" src="https://github.com/user-attachments/assets/72531dcf-7064-48ad-a681-d1a1d547f438" />


<img width="1872" height="991" alt="image" src="https://github.com/user-attachments/assets/d8928e84-9cea-44a4-8a5a-fdc5aa6fe461" />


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

<img width="1118" height="224" alt="image" src="https://github.com/user-attachments/assets/2a618e83-3f77-426d-b089-c91f8897bd4f" />


### 5. List Pods across all namespaces

```bash
kubectl get pods -A
```

`-A` is shorthand for `--all-namespaces`.

<img width="1178" height="298" alt="image" src="https://github.com/user-attachments/assets/ff0f8fae-c933-4b74-aa60-6e86bacc30b8" />


### 6. Explore kube-system Pods

```bash
kubectl get pods -n kube-system
```

<img width="1178" height="298" alt="image" src="https://github.com/user-attachments/assets/070943a7-c6e3-4be6-83cb-1f6143a8d862" />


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

Expected result: the core system Pods become Running and ready after initialization.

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

<img width="1425" height="606" alt="image" src="https://github.com/user-attachments/assets/94e5ee29-6074-45d4-af1b-5324d7289e44" />


### Step 3: Explore Kubernetes contexts

```bash
# Display the active context / Check which cluster kubectl is connected to
kubectl config current-context

# List available contexts / List all available contexts (clusters)
kubectl config get-contexts

# Display merged kubeconfig information / See the full kubeconfig
kubectl config view
```

The expected context for this cluster is `kind-devops-cluster`.

<img width="1425" height="462" alt="image" src="https://github.com/user-attachments/assets/52da6d57-7dd5-45f4-ac5d-61763f518c9c" />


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
