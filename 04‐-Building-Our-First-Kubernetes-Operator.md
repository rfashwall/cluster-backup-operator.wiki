## Step 1: Create a New Operator Project

The Operator SDK will scaffold a new Go project with the necessary structure.

1. **Clone Repo**
```bash
# Clone Repo
git clone https://github.com/rfashwall/cluster-backup-operator
```

2. **Initialize Project using Operator SDK**
```
# Initialize a new operator project
operator-sdk init --domain operators.com --repo github.com/rfashwall/cluster-backup-operator
```

This command creates several files and directories:
- `main.go`: Entry point for  operator
- `go.mod` and `go.sum`: Go module dependencies
- `Makefile`: Contains helpful commands for development
- `config/`: Contains Kubernetes manifests

### Understanding the Generated Project Structure

Before we start building, let's understand what the Operator SDK will create for us:

```
cluster-backup-operator/          # Our project root
├── Dockerfile                   # How to build our operator as a container
├── Makefile                     # Commands to build, test, deploy
├── PROJECT                      # Metadata about our project
├── go.mod                       # Go dependencies
├── cmd/main.go                  # The main entry point - starts our operator
├── api/v1alpha1/                # Custom Resource Definitions
│   └── backup_types.go          # Defines what a "Backup" looks like
├── internal/controller/         # The brain of our operator
│   └── backup_controller.go     # Logic for handling Backup resources
└── config/                      # Kubernetes configuration files
    ├── crd/                     # Custom Resource Definition manifests
    ├── rbac/                    # Permissions our operator needs
    └── samples/                 # Example Backup resources
```

### The Big Picture

```mermaid
  flowchart TB
      user([User / Operator])

      subgraph k8s["Kubernetes Cluster"]
          api[Kubernetes API Server]

          subgraph crds["Custom Resources (CRDs)"]
              backupCR["Backup CR<br/>spec: resources, storageBucket<br/>status: InProgress / Completed / Failed"]
          end

          subgraph operator["Cluster Backup Operator"]
              bc["BackupReconciler<br/>(reconcile loop)"]
          end

          res["Cluster Resources<br/>Deployments, Services,<br/>Secrets, ConfigMaps…"]
      end

      minio[("MinIO S3<br/>backup bucket<br/>&lt;backup-name&gt;.json")]

      %% Backup flow
      user -->|1. kubectl apply Backup| api
      api --> backupCR
      backupCR -->|watch / triggers| bc
      bc -->|2. List requested resources| api
      api --> res
      res -->|resource objects| bc
      bc -->|3. Serialize to JSON & upload| minio
      bc -->|4. Update status| backupCR
```

## Step 2: Create an API and Controller

Next, we'll define our custom resource (API) and create a controller for it.

```bash
# Create a simple API and controller
operator-sdk create api cloudnativedays --version v1alpha1 --kind Backup --resource --controller
```

This creates:
- `api/v1alpha1/backup_types.go`: Where CRD schema is defined
- `internal/controller/backup_controller.go`: Includes implementation of the controller logic

## Step 3: Define Custom Resource

Edit `api/v1alpha1/backup_types.go` to define what our custom resource looks like:

```go
package v1alpha1

import (
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

// BackupSpec defines the desired state of Backup
type BackupSpec struct {
    // Message to be logged by the operator
    // +kubebuilder:validation:MinLength=1
    Message string `json:"message"`
}

// BackupStatus defines the observed state of Backup
type BackupStatus struct {
    // Indicates if the backup was processed
    Processed bool `json:"processed"`
}

//+kubebuilder:object:root=true
//+kubebuilder:subresource:status
//+kubebuilder:printcolumn:name="Backup",type="string",JSONPath=".spec.message"
//+kubebuilder:printcolumn:name="Processed",type="boolean",JSONPath=".status.processed"

// Backup is the Schema for the backups API
type Backup struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   BackupSpec   `json:"spec,omitempty"`
    Status BackupStatus `json:"status,omitempty"`
}

//+kubebuilder:object:root=true

// BackupList contains a list of Backup
type BackupList struct {
    metav1.TypeMeta `json:",inline"`
    metav1.ListMeta `json:"metadata,omitempty"`
    Items           []Backup `json:"items"`
}

func init() {
    SchemeBuilder.Register(&Backup{}, &BackupList{})
}
```

This defines:
- A `BackupSpec` with a `message` field that users will set
- A `BackupStatus` with a `processed` field that our controller will update
- Annotations for validation and custom columns when using `kubectl get`

## Step 4: Generate Code and Manifests

After defining the API, you need to generate code and CRD manifests:

```bash
# Generate Go code based on  API definition
make generate

# Generate CRD manifests
make manifests
```

These commands:
- Update generated client code
- Create/update the Custom Resource Definition YAML in `config/crd/bases/`

## Step 5: Implement the Controller Logic

Edit `internal/controller/backup_controller.go` to implement the controller logic:

```go
package controller

import (
	"context"

	"github.com/rfashwall/cluster-backup-operator/api/v1alpha1"
	"k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/apimachinery/pkg/runtime"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log"
)

// BackupReconciler reconciles a Backup object
type BackupReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}

//+kubebuilder:rbac:groups=backups.cloudnativedays.operators.com,resources=backups,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=backups.cloudnativedays.operators.com,resources=backups/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=backups.cloudnativedays.operators.com,resources=backups/finalizers,verbs=update

// Reconcile handles the backup resource
func (r *BackupReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	logger := log.FromContext(ctx)
	logger.Info("Starting reconciliation", "request", req.NamespacedName)

	// Fetch the Backup instance
	backup := &v1alpha1.Backup{}
	err := r.Get(ctx, req.NamespacedName, backup)
	if err != nil {
		if errors.IsNotFound(err) {
			// Request object not found, could have been deleted
			logger.Info("Backup resource not found. Ignoring since object must be deleted")
			return ctrl.Result{}, nil
		}
		// Error reading the object - requeue the request
		logger.Error(err, "Failed to get Backup")
		return ctrl.Result{}, err
	}

	// Log the backup message - this is our main "action"
	logger.Info("*** OPERATOR MESSAGE ***", "message", backup.Spec.Message, "name", backup.Name)

	// Update status to show we processed it (if not already processed)
	if !backup.Status.Processed {
		logger.Info("Updating backup status", "name", backup.Name)
		backup.Status.Processed = true
		err = r.Status().Update(ctx, backup)
		if err != nil {
			logger.Error(err, "Failed to update Backup status")
			return ctrl.Result{}, err
		}
		logger.Info("Successfully updated backup status to processed")
	}

	return ctrl.Result{}, nil
}

// SetupWithManager sets up the controller with the Manager
func (r *BackupReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Backup{}).
		Complete(r)
}

```

The controller:
1. Watches for Backup custom resources
2. When it detects a new or updated Backup, it logs the backup message
3. Updates the status to indicate the backup was processed

## Step 6: Install the CRD and Run the Operator Locally

First, install the Custom Resource Definition in your cluster:

```bash
make install
```

Then run the operator locally. **Open a new terminal** before running this command — it runs in the foreground and shows logs:

```bash
make run
```

This starts the operator and connects it to your Kubernetes cluster.

## Step 7: Create a Backup Custom Resource

Open a new terminal and create a sample CR. First, create a file named `config/samples/v1alpha1_backup.yaml`:

```yaml
apiVersion: operators.com/v1alpha1
kind: Backup
metadata:
  name: hello-operator
spec:
  message: "Hello CloudNativeItaly, this is my first Kubernetes Operator!"
```

Apply it to  cluster:

```bash
kubectl apply -f config/samples/backups_v1alpha1_backup.yaml
```

## Step 8: Observe the Operator in Action

Check the terminal where  operator is running. You should see log lines showing:
1. The reconciliation starting
2.  backup being logged
3. The status being updated

You can also check the status of  custom resource:

```bash
# See all backups
kubectl get backups

# Get detailed info about  backup
kubectl describe backup hello-operator
```

The output should show that the backup has been processed:

```
Status:
  Processed:  true
```

## Step 9: Try Modifying the Backup

Update  backup by editing the spec:

```bash
kubectl edit backup hello-operator
```

Change the message field to something new and save. The operator will detect the change and log the new backup.


## Clean Up

When you're done experimenting:

```bash
# Stop the locally running operator (Ctrl+C in the operator terminal)

# Delete the custom resources
kubectl delete backups --all

# Uninstall the CRDs
make uninstall
```

# Key Concepts in This Controller

| Piece | Purpose |
|---|---|
| `BackupReconciler` struct | Holds the Kubernetes client and scheme; one per controller |
| `//+kubebuilder:rbac:...` annotations | Tell `make manifests` which RBAC rules to generate |
| `r.Get(ctx, req.NamespacedName, backup)` | Fetch the resource that triggered reconciliation |
| `errors.IsNotFound(err)` | Ignore deletes — the CR is already gone, nothing to do |
| `r.Status().Update(ctx, backup)` | Write back to the status subresource (separate from spec) |
| `ctrl.NewControllerManagedBy(mgr).For(...)` | Register this reconciler to watch `Backup` objects |

Controllers must be **idempotent** — the same reconcile call should be safe to run multiple times. The `if !backup.Status.Processed` guard above is a simple example of that pattern.
