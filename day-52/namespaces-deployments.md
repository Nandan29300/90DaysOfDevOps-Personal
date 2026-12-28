# Day 52 – Kubernetes Namespaces and Deployments ☸️

> #90DaysOfDevOps | TrainWithShubham

## Learning objectives

Understand namespaces, Deployments, ReplicaSets, self-healing, scaling, rolling updates and rollbacks through practical experiments.

## Before starting

Start your existing EC2 instance and check your kind cluster. Run these commands from your Day 52 directory:

```bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

If the cluster is unreachable, check `sudo systemctl status docker`, `kind get clusters` and `docker ps -a` before creating anything new. Do not recreate a working cluster.
## Task 1 – Explore default namespaces

**Challenge question / task:**

> Kubernetes comes with built-in namespaces. List them and check what is running inside `kube-system`.

### What is a namespace?

A namespace is a logical scope for Kubernetes resources inside a cluster. Think of a company building with separate rooms for development, testing and production. All rooms belong to the same building, but their resources can be organized separately.

```mermaid
flowchart TD
    C[Kubernetes cluster] --> D[dev namespace]
    C --> S[staging namespace]
    C --> P[production namespace]
    D --> A[Development Pods]
    S --> B[Testing Pods]
    P --> E[Production Pods]
```

Namespaces help organize teams and environments and allow resources in different namespaces to have the same name. They provide logical separation, not automatic network or security isolation.

### Built-in namespaces

| Namespace | Purpose |
|---|---|
| `default` | Fallback namespace when none is configured or specified |
| `kube-system` | Kubernetes system components and add-ons |
| `kube-public` | Conventionally publicly readable cluster information |
| `kube-node-lease` | Lease objects used for node heartbeats |

```bash
kubectl get namespaces
kubectl get pods -n kube-system
kubectl get pods -n kube-system --field-selector=status.phase=Running --no-headers | wc -l
```

The final command counts Pods in the Running phase, which is not necessarily the same as counting Ready Pods. System Pods can include API server, scheduler, etcd, CoreDNS, kube-proxy and networking components depending on cluster setup. Do not delete them.

**Verify:** How many Pods are running in `kube-system`?

**My observation:** 12 Pods were running for 1 control plane & 2 worker nodes, because The number of Pods in kube-system depends on your cluster configuration, node count and installed system add-ons.

Every additional worker node typically adds two Pods to kube-system:
1. 1 kube-proxy Pod
2. 1 kindnet Pod

- So for 1 Control plane and 0 worker nodes = there will be **8 pods** running in the kube-system namespace.
- For 1 Control plane and 1 worker nodes = there will **10 pods** running in the kube-system namespace.

<img width="1918" height="513" alt="Screenshot from 2026-12-28 23-30-25" src="https://github.com/user-attachments/assets/83458c19-561c-4c74-8987-c565e5cbaba4" />

## Task 2 – Create and use custom namespaces

**Challenge question / task:**

> Create two namespaces — one for a development environment and one for staging. Verify they exist. Create a production namespace from a manifest. Run a Pod in each of the dev and staging namespaces, then list Pods across all namespaces.

### Imperative approach

```bash
kubectl create namespace dev
kubectl create namespace staging
kubectl get namespaces
```

### Declarative approach

You can also create a namespace from a manifest.

Create `namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

```bash
kubectl apply -f namespace.yaml
kubectl get namespaces
```

<!-- ![Custom namespaces](images/task2-custom-namespaces.png) -->

Now run a Pod in a specific namespace and list Pods across all namespaces:

```bash
kubectl run nginx-dev --image=nginx:latest -n dev
kubectl run nginx-staging --image=nginx:latest -n staging
kubectl get pods -n dev
kubectl get pods -n staging
kubectl get pods
kubectl get pods -A
```

`-n` selects one namespace; `-A` means all namespaces. Without either, kubectl uses the current context's configured namespace, falling back to default.

**Verify:** Does `kubectl get pods` show these Pods? What about `kubectl get pods -A`?

**Answer:** Not if the current namespace is default. `kubectl get pods -A` lists them across namespaces, along with other Pods visible to your credentials.

**My observation:** 
- When I run **kubectl get pods**,it does not show any pods as there are no pods in the default namespace.
- When I run **kubectl get pods -A**, it shows the default k8s system pods along with newly created nginx-dev & nginx-staging.

<img width="1811" height="994" alt="Screenshot from 2026-12-28 23-47-13" src="https://github.com/user-attachments/assets/f5407739-06c9-4ede-93ce-a0df07c7ec68" />


<img width="1811" height="994" alt="Screenshot from 2026-12-28 23-47-20" src="https://github.com/user-attachments/assets/902c62d9-d1d4-41ad-a807-0a8ad47848b2" />


## Task 3 – Create your first Deployment

**Challenge question / task:**

> Create a file `nginx-deployment.yaml` with three Nginx replicas in the `dev` namespace. Apply it and check the resulting Deployment and Pods.

### Why Deployments?

A standalone Pod is not replaced automatically if deleted. A Deployment is a workload resource that declaratively manages application replicas and updates, normally for stateless applications.

### What is a ReplicaSet?

A ReplicaSet maintains a desired number of matching Pods. A Deployment manages ReplicaSets to support application updates and revision history. The ReplicaSet controller creates or deletes Pods as needed.

```mermaid
flowchart TD
    D[Deployment: 3 replicas] --> R[ReplicaSet]
    R --> P1[Pod 1]
    R --> P2[Pod 2]
    R --> P3[Pod 3]
    P1 --> C1[Nginx container]
    P2 --> C2[Nginx container]
    P3 --> C3[Nginx container]
```

Create `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: dev
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.24
          ports:
            - containerPort: 80
```

### Manifest explained

| Field | Meaning |
|---|---|
| `apiVersion: apps/v1` | API group and version for Deployment |
| `kind: Deployment` | Resource type |
| `metadata.name` | Deployment name |
| `metadata.namespace` | Namespace containing the Deployment |
| `metadata.labels` | Labels on the Deployment itself |
| `spec.replicas` | Desired number of Pods, not a guarantee that all are always Ready |
| `spec.selector.matchLabels` | Selects Pods using matching labels |
| `spec.template` | Blueprint for Pods |
| `template.metadata.labels` | Labels attached to each generated Pod; must satisfy selector |
| `template.spec.containers` | Container configuration inside each Pod |
| `image` | Container image and version |
| `containerPort` | Declares intended container port; does not expose it externally |

Labels are key-value tags, such as `app: nginx`. Selectors find resources using these tags. The Deployment selector must match the Pod template labels and is immutable after creation in apps/v1. Avoid overlapping selectors among controllers.

```bash
kubectl apply -f nginx-deployment.yaml
kubectl rollout status deployment/nginx-deployment -n dev
kubectl get deployments -n dev
kubectl get replicasets -n dev
kubectl get pods -n dev
kubectl get pods -n dev -l app=nginx
kubectl get deployments -A
kubectl get pods -A
```

Expected: 3 Deployment-managed Pods plus the standalone nginx-dev Pod in dev. The standalone Pod has a different label from the Deployment selector. The staging standalone Pod remains separate.

**Verify:** What do the READY, UP-TO-DATE, and AVAILABLE columns mean in the Deployment output?

| Column | Meaning |
|---|---|
| READY | Ready replicas / desired replicas. (How many Pods are ready out of the requested number of Pods.) |
| UP-TO-DATE | Replicas using the desired Pod template. (How many Pods are using the latest requested configuration.) |
| AVAILABLE | Replicas Ready for at least `minReadySeconds`. (	How many Pods have remained ready for the required minimum duration.) |
| AGE | Time since Deployment creation. (How long ago the Deployment was created.) |

- By default, **minReadySeconds**: **0**.
Since you haven't specified it in your YAML, a Ready Pod is immediately considered Available.

<img width="1885" height="960" alt="3" src="https://github.com/user-attachments/assets/7a9c4b3b-f2e6-4f5c-8d9a-c56b202f1af1" />


## Task 4 – Self-healing

**Challenge question / task:**

> Delete one of the Deployment’s Pods and watch it come back. Immediately check the Pods again and compare the replacement Pod name.

```bash
kubectl get pods -n dev -l app=nginx
kubectl delete pod <actual-deployment-pod-name> -n dev --wait=false
kubectl get pods -n dev -l app=nginx -w
```

- **--wait=false:** Sends the deletion request and immediately returns control to your terminal while deletion continues in the background.

Replace the placeholder with a real Pod name. Press Ctrl+C to exit the watch after the replacement becomes Ready.

```mermaid
flowchart LR
    A[Desired: 3 Pods] --> B[Delete one Pod]
    B --> C[Only 2 active Pods]
    C --> D[ReplicaSet creates replacement]
    D --> E[Desired count restored]
```

**Verify:** Is the replacement Pod’s name the same as the one you deleted, or different?

**Answer:** The replacement has a different name and UID, usually the same ReplicaSet prefix. Record the old and new names: 
- Old name: **nginx-deployment-585c5579f6-g4lcv**
- New name: **nginx-deployment-585c5579f6-xmk6q**

| Scenario | Standalone Pod | Deployment-managed Pod |
|---|---|---|
| Container crashes | Kubelet may restart container according to restartPolicy | Same |
| Pod deleted | No workload controller replaces it | ReplicaSet creates replacement |
| Node failure | No automatic replacement by a workload controller | Replacement can be scheduled after failure detection/eviction, subject to capacity |
| Scaling | Create additional Pods manually | Change desired replicas |

Self-healing does not guarantee instant recovery or preserve local container data. A Pod replacement is not the same as a container restart.


<img width="1913" height="386" alt="image" src="https://github.com/user-attachments/assets/4adf6ae5-7035-4e6b-a5c0-cb97b0f73e99" />

<img width="1882" height="454" alt="image" src="https://github.com/user-attachments/assets/9ade3761-7bc9-492a-898c-9308eef0116a" />


## Task 5 – Scaling

**Challenge question / task:**

> Change the number of replicas: scale up to 5, scale down to 2, and then scale by editing the manifest to `replicas: 4` and applying it again.

Scaling a Deployment means increasing or decreasing its desired number of Pod replicas.

### Imperative scaling

```bash
kubectl scale deployment nginx-deployment --replicas=5 -n dev
kubectl rollout status deployment/nginx-deployment -n dev
kubectl get pods -n dev -l app=nginx
```

<!-- ![Scale up](images/task5-scale-up.png) -->

```bash
kubectl scale deployment nginx-deployment --replicas=2 -n dev
kubectl rollout status deployment/nginx-deployment -n dev
kubectl get pods -n dev -l app=nginx
```

<!-- ![Scale down](images/task5-scale-down.png) -->

**Verify:** When you scaled down from 5 to 2, what happened to the extra Pods?

**Answer:** Scaling from 5 to 2 causes the ReplicaSet controller to terminate 3 managed Pods. The **standalone nginx-dev Pod** is not counted. Termination may take time.

### Declarative scaling

Edit `nginx-deployment.yaml` and change `replicas: 3` to `replicas: 4`.

```bash
kubectl apply -f nginx-deployment.yaml
kubectl rollout status deployment/nginx-deployment -n dev
kubectl get deployments -n dev
kubectl get pods -n dev -l app=nginx
```

<img width="1805" height="743" alt="image" src="https://github.com/user-attachments/assets/1f4934b2-0c89-4504-8e2b-6d4fda9b7b35" />

Imperative commands change live state without editing the local YAML. Declarative configuration records desired state in a manifest and is useful for version control. Reapplying a changed replica field can override manual scaling. 

## Task 6 – Rolling updates and rollbacks

**Challenge question / task:**

> Update the Nginx image version to trigger a rolling update. Watch the rollout in real time, check the rollout history, then roll back to the previous version and verify the image.

A rollout is the process of applying a new Pod template revision. Changing the image triggers a new revision; scaling alone does not.

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.25 -n dev
kubectl rollout status deployment/nginx-deployment -n dev
kubectl get replicasets -n dev
kubectl get pods -n dev -l app=nginx
kubectl rollout history deployment/nginx-deployment -n dev
```

To observe live changes, run `kubectl get pods -n dev -l app=nginx -w` in a second terminal before updating.

```mermaid
flowchart TD
    A[4 old Pods: nginx 1.24] --> B[New ReplicaSet created]
    B --> C[Old and new Pods coexist]
    C --> D[New Pods become available]
    D --> E[Old ReplicaSet scaled down]
    E --> F[4 new Pods: nginx 1.25]
```

<!-- ![Rolling update](images/task6-rolling-update.png) -->

A rolling update gradually replaces old Pods with new ones. It helps maintain availability, but zero downtime is not guaranteed by this lab.

### Rollback

A rollback restores an earlier Pod template revision. Old ReplicaSets are normally retained scaled down, subject to revisionHistoryLimit (default 10).

```bash
kubectl rollout undo deployment/nginx-deployment -n dev
kubectl rollout status deployment/nginx-deployment -n dev
kubectl describe deployment nginx-deployment -n dev | grep Image
kubectl get deployment nginx-deployment -n dev -o jsonpath='{.spec.template.spec.containers[0].image}'
echo
kubectl rollout history deployment/nginx-deployment -n dev
```
### What Does Rollback Restore?

Rollback restores the Deployment's previous **Pod template (`spec.template`)**, not the entire Deployment configuration.

| Configuration                   | Restored? |
|---------------------------------|-----------|
| Container image                 | Yes       |
| Environment variables           | Yes       |
| Container ports                 | Yes       |
| Resource requests and limits    | Yes       |
| Readiness and liveness probes   | Yes       |
| Desired replica count           | No        |
| Entire Deployment configuration | No        |
| Local YAML file                 | No        |
| Application and database data   | No        |

> Rollback restores the previous Pod template, not the entire Deployment or its application data.


**Verify:** What image version is running after the rollback?

**Answer:** Expected image after rollback: `nginx:1.24`. Actual image in the running cluster is 1.24, and image in the YAML file still points to 1.25. Rollback restores the Pod template, not necessarily every Deployment field; the replica count should remain 4 in this exercise. 

```The original deleted Pods are not brought back. Fresh Pods are created using the previous Pod template.```

<img width="1899" height="978" alt="Screenshot from 2026-12-29 01-07-23" src="https://github.com/user-attachments/assets/98356992-85c8-4e87-9977-87caede8a171" />

<img width="1888" height="581" alt="6 1" src="https://github.com/user-attachments/assets/d740bb09-1050-4b08-b354-5b57edb4264b" />


### Important Points to Remember

| Concept | Description |
|---------|-------------|
| Rollback Scope | Rollback affects only the targeted Deployment, not every Deployment in the cluster. |
| Rolling Update | Moves the application to a new Pod template. |
| Rollback | Restores a previous Pod template. |
| Rollout Trigger | Changing the Pod template (`spec.template`) triggers a new rollout. |
| Scaling | Increasing or decreasing replicas alone does not create a new revision. |
| Revision History | Old ReplicaSets are retained to support rollback, subject to `revisionHistoryLimit` (default: 10). |
| Local YAML File | Rollback does not modify the local YAML file. It must be updated manually if needed. |
| Application Data | Rollback does not restore application data or database contents. |


### Points:
1. Rollouts & Rollbacks can change anything inside spec.template, including container names, images, environment variables, labels, ports and resource limits.
2. **revisionHistoryLimit: 10** means default Kubernetes retains up to 10 old ReplicaSets for future rollbacks by default. These old ReplicaSets generally have zero running Pods. They retain the previous Pod configurations without running unnecessary containers.
3. **Revision**	Represents a version of the Pod template.
4. **Local YAML** - Not automatically updated by rollout or rollback commands.
5. **Application data** - Not restored by rollback.
6. Rollback restores the previous Pod template, not the previous state of the entire application.
7. Rollout: Triggered by changes to **spec.template**.
8. Rollback: Restores a previous **spec.template** and associated **revision annotations**.

```
metadata used to track revision details, such as:
- deployment.kubernetes.io/revision — Revision number.
- kubernetes.io/change-cause — Description of what changed.

Kubernetes manages the revision number automatically.

A revision is a numbered version of the Deployment's Pod template.

Action	                           Revision	   New rollout?
Initial Deployment	                  1	          Yes
Change image	                      2	          Yes
Scale from 4 to 6 replicas	          2	          No
Change rollout strategy	              2	          No
Change revisionHistoryLimit           2 	      No
Rollback to previous template	      3	          Yes
```

```
Term	            What is it?
Rollout	              Process
Update	          Operation to change the Pod template
RollingUpdate	      Strategy
Recreate	          Strategy
Rollback	      Operation to restore a previous Pod template
Revision	          Version number
```

<img width="814" height="691" alt="image" src="https://github.com/user-attachments/assets/cc8f17fa-fc8d-4bb4-8486-d6c6ca57cb68" />

## Task 7 – Clean up

**Challenge question / task:**

> Delete the Deployment, standalone Pods and custom namespaces created during this challenge. Verify that all your lab resources are gone.

Capture the required screenshots before deleting resources:

```bash
kubectl get deployments -A
kubectl get pods -A
```

Only delete namespaces if you created them for this lab and have confirmed they contain no unrelated resources. Namespace deletion removes namespaced resources within it.

```bash
kubectl delete deployment nginx-deployment -n dev
kubectl delete pod nginx-dev -n dev
kubectl delete pod nginx-staging -n staging
kubectl delete namespace dev staging production
kubectl get namespaces
kubectl get pods -A
```

**Verify:** Are all your resources gone?

**Answer:** Expected: Day 52 resources removed; system namespaces and system Pods remain. Actual result: [record output]. Local YAML files are unaffected by kubectl delete and can be reapplied after recreating required namespaces.

<img width="1813" height="990" alt="image" src="https://github.com/user-attachments/assets/5cb3fd4f-96b8-4f11-8847-ff4bc2ec6bc2" />

## References

- [Kubernetes Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

Happy Learning! ☸️
