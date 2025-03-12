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
