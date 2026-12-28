# Day 52 – Additional Kubernetes Concepts ☸️

> Bonus learning notes extracted from the original Day 52 documentation. Mandatory challenge tasks, verification questions, screenshots and submission steps are excluded.

### Namespaced vs cluster-scoped resources

| Namespaced | Cluster-scoped |
|---|---|
| Pod | Node |
| Deployment | Namespace |
| ReplicaSet | PersistentVolume |
| Service | ClusterRole |
| ConfigMap, Secret | StorageClass |

```bash
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false
```

For example, a Deployment named `nginx` can exist in both dev and staging, but two Deployments with the same name cannot exist in the same namespace.

---

### Namespace isolation: RBAC, NetworkPolicies and resource quotas

Namespaces provide logical separation, not automatic security isolation. Pods in different namespaces can generally communicate unless network controls restrict them.

| Concept | Purpose | Simple example |
|---|---|---|
| RBAC (Role-Based Access Control) | Controls who can perform Kubernetes API operations | Developers can create Pods in dev but cannot delete Deployments in production. |
| NetworkPolicy | Controls permitted Pod network traffic, with a supporting network plugin | Prevent dev Pods from connecting to production Pods. |
| ResourceQuota | Limits aggregate resource usage within a namespace | Limit dev to 10 Pods and 4 CPU cores of requested capacity. |

For strict production isolation, separate clusters may be preferable. These controls serve different purposes and do not replace one another.

---

### Inspect or change the current namespace

Optional: inspect or change the current namespace:

```bash
kubectl config view --minify -o jsonpath='{..namespace}'
kubectl config set-context --current --namespace=dev
kubectl get pods
kubectl config set-context --current --namespace=default
```

An empty namespace from the first command means default is used. Resetting the context avoids confusion later.

---

### Deployment selectors: immutability and overlap

Labels are key-value tags such as `app: nginx`. Selectors identify matching Pods. A Deployment's selector must match its Pod template labels and cannot be changed after creation in `apps/v1`.

```yaml
selector:
  matchLabels:
    app: nginx
```

For example, changing this selector to `app: apache` on an existing Deployment is not allowed. Create a new Deployment with the new selector if necessary, and plan the migration before removing the old one.

Avoid overlapping selectors between controllers in the same namespace: two Deployments selecting `app: nginx` can create conflicting management behavior. Use distinct labels such as `app: nginx-frontend` and `app: nginx-admin`.

---

### What happens after kubectl apply?

```mermaid
flowchart TD
    U[kubectl apply] --> A[API server]
    A --> E[etcd stores desired state]
    A --> D[Deployment controller observes Deployment]
    D --> R[ReplicaSet controller observes ReplicaSet]
    R --> P[Pod objects created through API server]
    P --> S[Scheduler assigns nodes]
    S --> K[Kubelet starts containers via runtime]
```

Controllers, scheduler and kubelet communicate through the API server; the diagram simplifies the reconciliation flow. The scheduler chooses nodes; it does not start containers itself.

---

### Scaling types

Scaling changes application capacity. Horizontal scaling changes the number of replicas; vertical scaling changes CPU/memory resources per workload instance. Cluster scaling changes node capacity, not directly the Deployment replica count.

### Additional scaling concepts

| Type | Example |
|---|---|
| Manual horizontal | Change 3 replicas to 5 |
| HPA | Automatically adjust replicas based on metrics such as CPU; requires suitable metrics/configuration |
| Vertical scaling / VPA | Adjust CPU or memory requests; VPA is an optional add-on |
| Cluster autoscaling | Add or remove nodes according to capacity needs, with supported infrastructure |

---

### Native Deployment strategies

| Strategy | Behavior | Example |
|---|---|---|
| RollingUpdate (default) | Gradually replaces old Pods | Upgrade an online shopping app while maintaining capacity |
| Recreate | Terminates old Pods before creating new ones during an upgrade | App that cannot safely run old and new versions together; expect downtime |

RollingUpdate configuration example (fragment under Deployment `spec`, not a separate complete manifest):

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

With 4 desired replicas, this allows one extra non-terminating Pod during the rollout and targets no unavailable replicas. The default values are 25% for both fields; surge rounds up and unavailable rounds down. Terminating Pods can temporarily increase actual resource consumption beyond the nominal surge limit.

Recreate alternative (replace the strategy block, do not combine both):

```yaml
strategy:
  type: Recreate
```

### Other deployment patterns

Blue-green: run two separate versions, then switch traffic from blue (old) to green (new), often using a Service selector or routing layer. Canary: send a small portion of traffic to the new version, observe metrics, then gradually increase traffic. These are release patterns, not additional native values for Deployment `strategy.type`.

### Does rolling update guarantee zero downtime?

No. It supports availability, but real zero downtime requires correct readiness probes, sufficient capacity, compatible application versions, graceful termination and traffic routing (typically a Service). 

Example readiness probe (fragment inside the nginx container definition):

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 2
  periodSeconds: 5
```

Readiness determines whether a Pod is ready to receive Service traffic; liveness can trigger container restarts; startup probes protect slow-starting containers from premature liveness/readiness checks.

---

### Advanced rollback and revision history

A Deployment normally retains old ReplicaSets scaled down, subject to `revisionHistoryLimit` (default: 10). This setting controls how many old ReplicaSets are retained for rollback after completed rollouts.

Example fragment under Deployment `spec`:

```yaml
revisionHistoryLimit: 5
```

Inspect a specific revision and roll back to it:

```bash
kubectl rollout history deployment/nginx-deployment -n dev
kubectl rollout history deployment/nginx-deployment -n dev --revision=1
kubectl rollout undo deployment/nginx-deployment -n dev --to-revision=1
```

Use revision 1 only if it still exists. For example, if revision 1 used nginx:1.24 and revision 2 used nginx:1.25, rolling back to revision 1 restores the earlier Pod template.

- Changing the Pod template (such as its image) creates a new revision; scaling alone does not.
- Rollback restores the Pod template, not every Deployment field (for example, the replica count is not rolled back).
- Rollback does not reverse database migrations or other external side effects.
- `kubectl set image` and `kubectl rollout undo` do not edit the local YAML file; keep your manifest aligned with the intended state.

---

## Additional concepts – Kubernetes workload types

| Workload | Purpose | Example |
|---|---|---|
| Pod | Smallest deployable unit | Temporary debugging |
| ReplicaSet | Maintains replica count | Usually managed by Deployment |
| Deployment | Replica management and updates | Web frontend, API |
| StatefulSet | Stable identity and storage association | Database cluster |
| DaemonSet | Pod on each eligible node | Node monitoring agent |
| Job | Run a task to completion | Batch processing |
| CronJob | Create Jobs on a schedule | Nightly report |

## Quick interview revision

- Who creates a replacement Deployment-managed Pod? ReplicaSet controller, through the API server.
- Does a namespace create a separate cluster? No.
- Does a Deployment directly run containers? No; kubelet works with the container runtime.
- Does scaling create a new revision? Not by itself; a Pod template change does.
- Can a Deployment have zero replicas? Yes.
- Is a Service created automatically by this manifest? No.
- Can Pods in different namespaces communicate? Generally yes unless network controls restrict them.
- What is the difference between desired and actual state? Desired state is what you request; actual state is what currently exists. Controllers reconcile the difference.

---

## References

- [Kubernetes Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Workloads](https://kubernetes.io/docs/concepts/workloads/)
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
