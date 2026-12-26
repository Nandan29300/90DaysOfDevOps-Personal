# Day 51 – Kubernetes Manifests and Your First Pods

## Task
Yesterday you set up a cluster. Today you actually deploy something. You will learn the structure of a Kubernetes manifest file and use it to create Pods — the smallest deployable unit in Kubernetes. By the end of today, you should be able to write a Pod definition from scratch without looking at docs.

## Expected Output
- At least 3 Pod manifests written by hand
- A markdown file: `day-51-pods.md`
- Screenshot of `kubectl get pods` showing your running pods

## Prerequisites

Run these commands from the `2026/day-51/` directory:

```bash
kubectl cluster-info
kubectl get nodes
kubectl config current-context
```

Ensure your cluster is reachable and a node is Ready. Installing kubectl alone does not create a cluster.

> The outputs and answers below describe expected results. Run the commands yourself and insert your actual screenshots before submitting. The examples use `latest` as requested by the challenge; in production, prefer pinned image versions or digests.

## The Anatomy of a Kubernetes Manifest

A manifest is a YAML file that describes a Kubernetes resource. A Pod manifest normally has these four top-level fields:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: my-app
spec:
  containers:
    - name: my-container
      image: nginx:latest
      ports:
        - containerPort: 80
```

| Field | Meaning | Example |
|---|---|---|
| `apiVersion` | API group and version used for the resource | `v1` (core group), `apps/v1` (Deployment) |
| `kind` | Type of resource to create | `Pod` |
| `metadata` | Identity and information about the resource | Name, labels, namespace |
| `spec` | Desired state: what Kubernetes should run | Containers, images, ports |

- A Pod is the smallest deployable unit in Kubernetes. It can contain one or more containers that share its network and can share volumes.
- `metadata.name` identifies the Pod within its namespace. A generated name is also possible using `generateName` when creating resources.
- `containerPort: 80` documents the intended container port; it does not expose the Pod outside the cluster or start a server.
- `status` describes the observed state and is maintained by Kubernetes. Not every Kubernetes resource has a `spec` (for example, ConfigMap).

---

## Challenge Tasks

### Task 1: Create Your First Pod (Nginx)

Create a file called `nginx-pod.yaml` inside `manifests/`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

Apply it:

```bash
kubectl apply -f manifests/nginx-pod.yaml
kubectl get pods
kubectl get pods -o wide
kubectl wait --for=condition=Ready pod/nginx-pod --timeout=120s
```

`get pods` shows status, readiness, restarts and age. `-o wide` also shows the Pod IP and node.

```bash
# Detailed info about the pod
kubectl describe pod nginx-pod
# Read the logs
kubectl logs nginx-pod
# Get a shell inside the container
kubectl exec -it nginx-pod -- /bin/bash
# Inside the container, run:
curl localhost:80
exit
```

- `describe`: details and events, useful for debugging scheduling and image pull failures.
- `logs`: container stdout/stderr, such as Nginx startup and access logs.
- `exec`: runs a command inside an existing container. `-i` keeps stdin open and `-t` allocates a terminal. Use `/bin/sh` if Bash is unavailable.
- `localhost` inside the Pod refers to its own shared network, not the EC2 host.

**Verify:** Can you see the Nginx welcome page when you curl from inside the pod?

**Answer:** Expected: Yes. The response contains HTML with `Welcome to nginx!`. If curl is unavailable, use `kubectl port-forward pod/nginx-pod 8080:80` in another terminal and run `curl localhost:8080` from the machine running kubectl (this is an alternative check, not an inside-Pod curl).

<!-- Insert actual screenshot: ![Nginx curl](images/nginx-curl.png) -->

---

### Task 2: Create a Custom Pod (BusyBox)

Write a new manifest `busybox-pod.yaml` from scratch (do not copy-paste the nginx one):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox-pod
  labels:
    app: busybox
    environment: dev
spec:
  containers:
    - name: busybox
      image: busybox:latest
      command: ["sh", "-c", "echo Hello from BusyBox && sleep 3600"]
```

```bash
kubectl apply -f manifests/busybox-pod.yaml
kubectl get pods
kubectl wait --for=condition=Ready pod/busybox-pod --timeout=120s
kubectl logs busybox-pod
```

BusyBox provides small Linux utilities. Unlike Nginx, it does not automatically run a long-lived web server.

- `sh -c` runs the supplied shell command.
- `echo` prints a message to stdout.
- `&&` runs the next command only if the previous one succeeds.
- `sleep 3600` keeps the container running for one hour.

The default Pod restart policy is `Always`. If the container exits, the kubelet restarts it, even after a successful exit. Repeated quick exits can cause `CrashLoopBackOff`. After the one-hour sleep ends, this container will also restart under the default policy.

**Verify:** Can you see "Hello from BusyBox" in the logs?

**Answer:** Expected: Yes.

```text
Hello from BusyBox
```

<!-- Insert actual screenshot: ![BusyBox logs](images/busybox-pod.png) -->

---

### Task 3: Imperative vs Declarative

```bash
# Create a pod without a YAML file
kubectl run redis-pod --image=redis:latest
kubectl get pods
# Inspect the live object
kubectl get pod redis-pod -o yaml
# Generate YAML without creating a Pod
kubectl run test-pod --image=nginx --dry-run=client -o yaml
# Save the generated YAML
mkdir -p examples
kubectl run test-pod --image=nginx --dry-run=client -o yaml > examples/test-pod.yaml
```

**Verify:** Save the dry-run output to a file and compare its structure with your nginx-pod.yaml. What fields are the same? What is different?

**Answer:** Both files describe a Pod using `apiVersion: v1`, `kind: Pod`, `metadata` and `spec.containers`. Both use Nginx, but their names and labels differ.

| Field | Hand-written nginx-pod.yaml | Generated test-pod.yaml |
|---|---|---|
| apiVersion | v1 | v1 |
| kind | Pod | Pod |
| metadata.name | nginx-pod | test-pod |
| metadata.labels | app: nginx | run: test-pod |
| Container name | nginx | test-pod |
| Image | nginx:latest | nginx (implicit latest tag) |
| containerPort | 80 | Not specified |
| restartPolicy | Omitted (defaults to Always) | Always |
| dnsPolicy | Omitted (defaults to ClusterFirst) | ClusterFirst |

The client-generated dry-run output **(kubectl generates it locally)** YAML may also contain `creationTimestamp: null`, `resources: {}` and `status: {}`. Exact output depends on the kubectl version. It does not contain real server-assigned UID, resourceVersion, node assignment or running status.

In contrast, `kubectl get pod redis-pod -o yaml` retrieves a live object that can include UID, creation timestamp, resourceVersion, defaulted fields, node name, Pod IP and status. These are not the same as client dry-run output.

| Imperative | Declarative |
|---|---|
| Tell Kubernetes what action to perform | Describe the desired state |
| `kubectl run redis-pod --image=redis:latest` | `kubectl apply -f manifests/nginx-pod.yaml` |
| Useful for quick experiments | Useful for repeatable, version-controlled deployments |
| No local manifest required | Manifest can be committed to Git |

`apply` can create or update a resource, subject to Kubernetes rules (many Pod spec fields are immutable).

<!-- Insert actual screenshot: ![Dry run](images/nginx-dry.png) -->

---

### Task 4: Validate Before Applying

Both client and server - validating manifests without actually creating or updating resources.
```bash
kubectl apply -f manifests/nginx-pod.yaml --dry-run=client
kubectl apply -f manifests/nginx-pod.yaml --dry-run=server
```

- Client dry-run: Quick, basic validation. Prepares the request without submitting a resource-changing request. It may still contact the API server for discovery, validation or reading existing resources.
- Server dry-run: More thorough validation against the actual cluster. Sends a request to the API server, which performs validation, defaulting and applicable admission checks without persisting the change.

Now intentionally break your YAML (remove the `image` field or add an invalid field) and run dry-run again. See what error you get.

Use a separate file, `examples/invalid-pod.yaml`, so the working Nginx manifest is not damaged:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: invalid-pod
spec:
  containers:
    - name: nginx
```

```bash
kubectl apply -f examples/invalid-pod.yaml --dry-run=client
kubectl apply -f examples/invalid-pod.yaml --dry-run=server
```

**Verify:** What error does Kubernetes give when the image field is missing?

**Answer:** Expected server-side error (wording may vary):

```text
The Pod "invalid-pod" is invalid: spec.containers[0].image: Required value
```

Client dry-run may not catch every server-side validation rule. A new Pod name ensures this tests creation rather than an update to an existing Pod. Neither dry-run checks whether an image can actually be pulled and run.

---

### Task 5: Pod Labels and Filtering

```bash
kubectl get pods --show-labels                 # shows all the labels
kubectl get pods -l app=nginx                  # get pods whose label is set to **app=nginx**
kubectl get pods -l environment=dev            # get pods whose label is set to **environment=dev**
kubectl label pod nginx-pod environment=production  # add the label to the nginx pod by setting environment to production
kubectl get pods --show-labels                 # shows all the labels
kubectl label pod nginx-pod environment-       # remove the label from the nginx-pod
```

Labels are key-value pairs used to organize and select resources. Custom labels do not automatically change how an application runs. Services and controllers can use selectors to find matching Pods.

Write a manifest for a third pod with at least 3 labels (app, environment, team). Apply it and practice filtering.

**Answer:** `manifests/httpd-pod.yaml` runs Apache HTTP Server:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
  labels:
    app: httpd
    environment: dev
    team: devops
spec:
  containers:
    - name: httpd
      image: httpd:latest
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f manifests/httpd-pod.yaml
kubectl wait --for=condition=Ready pod/httpd-pod --timeout=120s
kubectl get pods --show-labels
kubectl get pods -l environment=dev
kubectl get pods -l team=devops
kubectl get pods -l 'environment=dev,team=devops'
```

Expected: the environment filter matches BusyBox and HTTPD; the team filter and combined filter match HTTPD only. Comma-separated selectors mean AND.

<!-- Insert actual screenshot: ![Labels](images/labels.png) -->

### Capture the required screenshot before cleanup

```bash
kubectl wait --for=condition=Ready pod/redis-pod --timeout=120s
kubectl get pods
kubectl get pods -o wide
```

Expected: nginx-pod, busybox-pod, redis-pod and httpd-pod show Running and 1/1 Ready, assuming successful scheduling and image pulls. Save your actual screenshot as `images/running-pods.png` and uncomment the following line.

<!-- ![Running Pods](images/running-pods.png) -->

---

### Task 6: Clean Up

```bash
# Delete by name
kubectl delete pod nginx-pod busybox-pod redis-pod
# Delete the third hand-written Pod using its manifest
kubectl delete -f manifests/httpd-pod.yaml
# Verify everything is gone
kubectl get pods
```

Alternatively, delete the three hand-written Pods with `kubectl delete -f manifests/` and Redis by name. Choose one cleanup method; deleting an already deleted Pod normally returns NotFound. Other unrelated Pods may still be present.

**What happens when you delete a standalone Pod?**

**Answer:** A standalone Pod is not automatically recreated after deletion because no workload controller owns it. You can create it again manually by applying its manifest. The kubelet can restart containers inside an existing Pod, but it does not recreate an ordinary deleted standalone Pod. A Deployment uses a ReplicaSet to maintain the desired number of Pods and can create replacements when Pods disappear.

<!-- Insert actual screenshot: ![Cleanup](images/cleanup.png) -->

---

After completing the tasks:

> Wrote my first Kubernetes Pod manifests from scratch today. Created pods, got a shell inside them, and learned the difference between imperative and declarative approaches.

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham
