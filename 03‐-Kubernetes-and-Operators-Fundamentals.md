## Kubernetes Fundamentals

### What is a Kubernetes Cluster?

A Kubernetes cluster is a set of machines (called nodes) that run containerized applications. It provides a highly available environment for deploying, scaling, and managing containerized applications.

### Cluster Components

#### Control Plane Components
- **API Server**: The API server is the front end of the Kubernetes control plane, exposing the Kubernetes API.
- **etcd**: Consistent and highly-available key-value store used as Kubernetes' backing store for all cluster data.
- **Scheduler**: Watches for newly created pods with no assigned node and selects a node for them to run on.
- **Controller Manager**: Runs controller processes that regulate the state of the cluster.

#### Node Components
- **Kubelet**: An agent that runs on each node, ensuring containers are running in a pod.
- **Kube-proxy**: Maintains network rules on nodes, enabling network communication to your pods.
- **Container Runtime**: Software responsible for running containers (e.g., Docker, containerd).
![k8s-arch](https://github.com/user-attachments/assets/2b0a8421-1604-47e1-ad58-9327273dde8e)


### Key Kubernetes Objects

#### 1. Pods
- Smallest deployable units in Kubernetes
- Contains one or more containers
- Shares storage and network resources
- Has a unique IP address

#### 2. Deployments
- Manages a set of identical pods (replicas)
- Defines desired state for pods and ReplicaSets
- Provides declarative updates
- Handles rolling updates and rollbacks

#### 3. Services
- Exposes an application running on a set of pods
- Provides stable network identity
- Types include ClusterIP, NodePort, LoadBalancer

#### 4. ConfigMaps and Secrets
- Store configuration data and sensitive information
- Can be consumed by pods as environment variables, command-line arguments, or files

#### 5. Namespaces
- Virtual clusters within a physical cluster
- Provide scope for names and resource isolation

#### 6. Persistent Volumes
- Storage resources provisioned by an administrator
- Lifecycle independent of any pod

### How Kubernetes Helps Manage Applications

1. **Declarative Configuration**: Define the desired state, let Kubernetes handle implementation
2. **Self-healing**: Automatically replaces and reschedules containers when nodes fail
3. **Horizontal Scaling**: Scale applications up or down with simple commands
4. **Automated Rollouts & Rollbacks**: Change application state gradually; roll back if issues occur
5. **Service Discovery & Load Balancing**: Routes traffic and can load-balance across multiple pods
6. **Storage Orchestration**: Automatically mount storage systems of your choice

## Kubernetes Operators

### What are Kubernetes Operators?

Operators are software extensions to Kubernetes that make use of custom resources to manage applications and their components. They act as application-specific controllers that extend the Kubernetes API to create, configure, and manage instances of complex applications.

### Purpose and Benefits

1. **Domain-Specific Knowledge**: Encapsulate operational knowledge about specific applications
2. **Automation**: Handle complex operational tasks automatically
3. **Standardization**: Provide consistent behavior across environments
4. **Simplification**: Abstract complex operations into simple declarations

### How Operators Extend Kubernetes

1. **Application-Specific Controllers**: Operators implement controllers that watch for changes to custom resources
2. **Custom Resource Definitions (CRDs)**: Define new resource types that Kubernetes can manage
3. **Domain-Specific Logic**: Implement application-specific knowledge and behavior

### Automating Complex Tasks

Operators automate tasks such as:
- Database provisioning, scaling, backups, and failover
- Application upgrades with minimal downtime
- Configuration management across multiple components
- Health monitoring and automatic recovery
- Cross-component orchestration

## 3. Core Operator Concepts

![operator-arch](https://github.com/user-attachments/assets/c0b09dc6-c06d-4cff-9f6f-abfe2447f3c1)

### Custom Resource Definitions (CRDs)

CRDs extend the Kubernetes API by defining new resource types. They allow you to create custom objects that Kubernetes can understand and manage.

**Example CRD in YAML:**
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.example.com
spec:
  group: example.com
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                size:
                  type: string
                version:
                  type: string
                replicas:
                  type: integer
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
    shortNames:
    - db
```

### Controllers

Controllers are the active components of operators that perform the actual work. A controller:

1. **Watches**: Monitors the state of custom resources
2. **Analyzes**: Compares current state with desired state
3. **Acts**: Takes necessary actions to reconcile the states

**Controller Pattern:**
- Each controller manages a specific kind of resource
- Implements domain-specific knowledge about how to manage the application
- Uses Kubernetes API server to watch for changes
- Runs continuously, ensuring the current state matches the desired state

### Reconciliation Loop

The reconciliation loop is the core control loop within a controller:

1. **Observe**: Watch for changes to relevant resources
2. **Analyze**: Compare current state with desired state
3. **Act**: Take actions to reconcile any differences
4. **Repeat**: Continue the process indefinitely

This pattern ensures that the system always converges toward the desired state, even in the face of failures or external changes.

![reconcile-loop](https://github.com/user-attachments/assets/9bc835fc-d269-45b6-a29c-ec6b88f8a8bf)

## What is the Operator SDK?

The Operator SDK is a tool that helps you build Kubernetes Operators quickly and easily. Think of it as a project generator that creates all the boilerplate code you need.

### What does the Operator SDK create for you?

When you use the Operator SDK, it generates a complete project structure with:

1. **Custom Resource Definition (CRD)** - This defines a new type of Kubernetes resource (like `Backup`)
2. **Controller Code** - This watches for your custom resources and takes action
3. **Configuration Files** - RBAC permissions, deployment manifests, etc.
4. **Build Tools** - Makefile with commands to build, test, and deploy
5. **Project Structure** - Organized folders following Kubernetes best practices

### Simple Analogy

Think of the Operator SDK like a house blueprint generator:
- You tell it "I want a house for backups" 
- It gives you the complete blueprints, foundation, and basic structure
- You then customize the rooms (add your backup logic)

### Operator SDK vs Manual Development

| What you need | Manual Way | Operator SDK Way |
|---------------|------------|------------------|
| Project setup | Hours of boilerplate | 2 minutes |
| CRD definition | Write YAML by hand | Auto-generated |
| Controller skeleton | Start from scratch | Ready template |
| Build system | Create your own | Makefile included |
| RBAC permissions | Figure out yourself | Generated for you |


## Hands-on Exercise: Observe Controller Behavior

Let's observe how controllers work in practice:

### Step 1: Create a Deployment

```bash
kubectl create namespace controller-demo
kubectl config set-context --current --namespace=controller-demo

# Create deployment
kubectl create deployment nginx --image=nginx:1.21 --replicas=3
```

### Step 2: Watch Controller Actions

In one terminal, watch events:
```bash
kubectl get events --watch
```

In another terminal, watch pods:
```bash
kubectl get pods --watch
```

### Step 3: Trigger Reconciliation

Delete a pod and watch the ReplicaSet controller recreate it:
```bash
# Get pod name
kubectl get pods

# Delete one pod
kubectl delete pod <pod-name>

# Watch the controller recreate it
```

### Step 4: Scale the Deployment

```bash
# Scale up
kubectl scale deployment nginx --replicas=5

# Scale down  
kubectl scale deployment nginx --replicas=2
```

Observe how the controller creates/deletes pods to match the desired state.

### Step 5: Simulate Node Failure

```bash
# Cordon a node (simulate failure)
kubectl get nodes
kubectl cordon <node-name>

# Watch how pods get rescheduled
kubectl get pods -o wide --watch
```

## Controller Best Practices

### 1. Idempotency

Ensure reconciliation can be run multiple times safely:

```go
// Bad: Always creates a new resource
func (r *MyReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // This will fail on second run
    return r.Create(ctx, newResource)
}

// Good: Check if resource exists first
func (r *MyReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    existing := &v1.Pod{}
    err := r.Get(ctx, types.NamespacedName{Name: "my-pod"}, existing)
    if errors.IsNotFound(err) {
        // Create only if it doesn't exist
        return r.Create(ctx, newResource)
    }
    return ctrl.Result{}, err
}
```

### 2. Error Handling

Handle errors gracefully and provide meaningful status updates:

```go
func (r *MyReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // Fetch resource
    resource := &myv1.MyResource{}
    if err := r.Get(ctx, req.NamespacedName, resource); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    
    // Perform operation
    if err := r.doSomething(ctx, resource); err != nil {
        // Update status with error
        resource.Status.State = "Failed"
        resource.Status.Message = err.Error()
        r.Status().Update(ctx, resource)
        
        // Requeue with backoff
        return ctrl.Result{RequeueAfter: time.Minute * 5}, nil
    }
    
    // Success
    resource.Status.State = "Ready"
    resource.Status.Message = "Operation completed successfully"
    r.Status().Update(ctx, resource)
    
    return ctrl.Result{}, nil
}
```

### 3. Status Management

Always update resource status to reflect current state:

```go
type BackupStatus struct {
    State       string      `json:"state"`
    Message     string      `json:"message,omitempty"`
    LastBackup  metav1.Time `json:"lastBackup,omitempty"`
    NextBackup  metav1.Time `json:"nextBackup,omitempty"`
}
```
