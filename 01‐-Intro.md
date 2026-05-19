## Cluster Backup Operator 

In this hands-on workshop, we will learn how to build infrastructure management tools using Kubernetes Operators written in Go. 

Kubernetes Operators extend Kubernetes functionality by automating complex, domain-specific tasks and managing custom resources at scale. 

**Objective:** Create a Kubernetes Operator in Go to automate the backup and restore of a Kubernetes cluster stored in MinIO S3.

#### Features:
- Custom Resource Definitions (CRDs) for Backup and Restore requests.
- Automated backup of Kubernetes resources (Deployments, ConfigMaps, Secrets, etc.).
- Uploading backup data to MinIO S3 buckets.
- Restore functionality to recover from a backup stored in MinIO.
- Logging and status updates for better observability.

#### Prerequisites:
- **Git** (version control)
- **GitHub account** (optional)
- **Go** (https://go.dev/doc/install)
- **Favorite IDE** (e.g., VS Code)
- **Kind** for local Kubernetes cluster setup (https://kind.sigs.k8s.io/)
- **Docker** (https://docs.docker.com/desktop/)
- **Operator SDK** (https://sdk.operatorframework.io/)

---

### **Agenda** *(3 hours total)*

#### **Part 1: Setting Up the Development Environment** *(~25 min)*
- **Install Prerequisites:**  Download and install Go, Kind, Docker, Helm, and the Operator SDK. We'll walk through verifying each installation.
- **Create a Local Kubernetes Cluster:** Use Kind to set up a local Kubernetes cluster for development and testing. 
- **Deploy MinIO:** Set up MinIO as our S3-compatible object storage solution for the workshop.

#### **Part 2: Kubernetes and Operators** *(~30 min)*

- **Kubernetes Fundamentals:**
    - What a cluster is and its components (nodes, pods, deployments)
    - How Kubernetes helps you manage applications 
    - Important Kubernetes object types you should know 
- **What are Kubernetes Operators?** 
    - Their purpose and how they extend Kubernetes' functionality
    - How they automate complex tasks for your applications

#### **Part 3: Understanding the Operator Framework** *(~30 min)*
- **Operator Anatomy:** Explore the essential components that make up a Kubernetes Operator.
- **Operator SDK Introduction:**  Get started with the Operator SDK, a powerful toolkit for streamlining Operator development. 
- **Writing Your First Operator:** We'll write a simple Operator in Go to illustrate the basic structure and functionality.
- **Creating Custom Resource Definitions (CRDs):** Define custom resources to extend Kubernetes' API for our backup and restore operations.  

#### **Part 4: Building the Backup & Restore Operator** *(~75 min)*
- **Designing the Operator:**  Define the structure of your Custom Resources (CRs) for backup and restore requests.
- **Implementing the Reconciliation Loop:**
    - Watch for new backup and restore requests made by users. 
    - Implement the logic to automate backups of Kubernetes resources to MinIO S3. 
- **Error Handling and Debugging:**  Learn best practices for error handling, logging, and debugging your Operator code. 
- **Deployment and Testing:** Deploy your Operator to the local Kubernetes cluster and run tests to ensure it's working correctly. 

#### **Part 5: Wrap-up & Q&A** *(~20 min)*
- **Open Q&A:** 
- **Next Steps and Resources:**  Discover additional resources and learning materials to continue your Operator development journey.


### Diagrams

```mermaid
  flowchart LR
      user([User])

      subgraph cluster["Kubernetes Cluster"]
          operator["Cluster Backup<br/>Operator"]
          resources["Cluster Resources<br/>(Deployments, Secrets…)"]
      end

      minio[("MinIO S3")]

      user -->|"Backup / Restore<br/>request"| operator
      operator -->|"reads"| resources
      operator -->|"Backup: save"| minio
      minio -->|"Restore: load"| operator
      operator -->|"recreates"| resources
```

### 📖 Additional Resources

- [Kubernetes Operator Documentation](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Operator SDK Documentation](https://sdk.operatorframework.io/)
- [Go Client for Kubernetes](https://github.com/kubernetes/client-go)
- [Kubebuilder Book](https://book.kubebuilder.io/)

### 🤝 Getting Help

During the workshop:
1. **Raise your hand** for immediate assistance
2. **Use checkpoint branches** to catch up if you fall behind

### 📝 Workshop Feedback

After completing the workshop, please provide feedback to help us improve future sessions.