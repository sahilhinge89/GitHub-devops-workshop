# Kubernetes Core – Quick Reference

A beginner-friendly reference for Kubernetes core resources, YAML manifests, daily commands, and troubleshooting.

## 1. Kubernetes Resource Flow

```text
Cluster
  └── Namespace
       ├── Deployment
       │    └── ReplicaSet
       │         └── Pods
       └── Service → Selects Pods using labels
```

## 2. YAML Basic Structure

Every resource generally contains:

| Field | Purpose |
|---|---|
| apiVersion | API version |
| kind | Resource type |
| metadata | Name, namespace, labels |
| spec | Desired configuration |

## 3. Cluster

**What:** Collection of control-plane and worker nodes.

**Why:** Runs and manages containerized applications.

Create using Kind:

```bash
kind create cluster --name dev-cluster
```

Daily commands:

```bash
kubectl cluster-info
kubectl get nodes
kubectl describe nodes
kubectl config current-context
kubectl config get-contexts
```

## 4. Namespace

**What:** Logical separation of resources.

**Why:** Organize dev, testing and production environments.

`namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

Commands:

```bash
kubectl apply -f namespace.yaml
kubectl get ns
kubectl describe ns dev
kubectl get all -n dev
kubectl delete ns dev
```

## 5. Pod

**What:** Smallest deployable Kubernetes unit.

**Why:** Runs application containers.

`pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: dev
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Commands:

```bash
kubectl apply -f pod.yaml
kubectl get pods -n dev -o wide
kubectl describe pod nginx-pod -n dev
kubectl logs nginx-pod -n dev
kubectl exec -it nginx-pod -n dev -- sh
kubectl delete pod nginx-pod -n dev
```

## 6. ReplicaSet

**What:** Maintains the desired number of Pods.

**Why:** Provides self-healing and replica management.

`replicaset.yaml`

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-rs
  template:
    metadata:
      labels:
        app: nginx-rs
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

Commands:

```bash
kubectl apply -f replicaset.yaml
kubectl get rs -n dev
kubectl describe rs nginx-rs -n dev
kubectl scale rs nginx-rs --replicas=3 -n dev
```

## 7. Deployment

**What:** Manages application releases and ReplicaSets.

**Why:** Scaling, rolling updates and rollback.

`deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: dev
spec:
  replicas: 2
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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Commands:

```bash
kubectl apply -f deployment.yaml
kubectl get deployments -n dev
kubectl describe deployment nginx -n dev
kubectl scale deployment nginx --replicas=3 -n dev
kubectl rollout status deployment/nginx -n dev
kubectl rollout history deployment/nginx -n dev
kubectl set image deployment/nginx nginx=nginx:1.28 -n dev
kubectl rollout undo deployment/nginx -n dev
```

## 8. Service

**What:** Provides a stable network endpoint for Pods.

**Why:** Enables communication between applications.

`service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: dev
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

Service types:

- ClusterIP – Internal access.
- NodePort – Access through node IP and port.
- LoadBalancer – External load balancer.

Commands:

```bash
kubectl apply -f service.yaml
kubectl get svc -n dev
kubectl describe svc nginx-service -n dev
kubectl get endpoints nginx-service -n dev
kubectl port-forward svc/nginx-service 8080:80 -n dev
```

## 9. Important Troubleshooting Commands

```bash
# View resources
kubectl get all -n dev

# View Pods
kubectl get pods -A -o wide

# Resource details
kubectl describe pod POD_NAME -n dev

# Application logs
kubectl logs POD_NAME -n dev

# Previous container logs
kubectl logs POD_NAME -n dev --previous

# Recent events
kubectl get events -n dev --sort-by=.metadata.creationTimestamp

# Resource usage
kubectl top nodes
kubectl top pods -n dev

# Validate YAML
kubectl apply --dry-run=client -f file.yaml

# Understand YAML fields
kubectl explain deployment.spec
```

## 10. Common Pod Errors

| Error | What to check |
|---|---|
| Pending | Node resources, scheduling, PVC |
| ImagePullBackOff | Image name, tag, registry credentials |
| CrashLoopBackOff | Application logs |
| OOMKilled | Container memory limit |
| ErrImagePull | Image and registry access |

## 11. Real-World Deployment Workflow

```bash
# 1. Create namespace
kubectl apply -f namespace.yaml

# 2. Deploy application
kubectl apply -f deployment.yaml

# 3. Check Pods and ReplicaSets
kubectl get pods,rs -n dev

# 4. Create Service
kubectl apply -f service.yaml

# 5. Verify resources
kubectl get all -n dev

# 6. Access application
kubectl port-forward svc/nginx-service 8080:80 -n dev
```

Open: http://localhost:8080

**Remember:**

- Deployment manages ReplicaSets.
- ReplicaSet manages Pods.
- Service selects Pods using labels.
- Namespace organizes resources.
- Cluster runs everything.

For real-world stateless applications, prefer Deployments over manually creating Pods or ReplicaSets.