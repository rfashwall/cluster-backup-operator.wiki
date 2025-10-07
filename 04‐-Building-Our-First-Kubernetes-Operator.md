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
├── api/v1/                      # Custom Resource Definitions
│   └── backup_types.go          # Defines what a "Backup" looks like
├── internal/controller/         # The brain of our operator
│   └── backup_controller.go     # Logic for handling Backup resources
└── config/                      # Kubernetes configuration files
    ├── crd/                     # Custom Resource Definition manifests
    ├── rbac/                    # Permissions our operator needs
    └── samples/                 # Example Backup resources
```
## Step 2: Create an API and Controller

Next, we'll define our custom resource (API) and create a controller for it.

```bash
# Create a simple API and controller
operator-sdk create api --group devopsdayszh --version v1alpha1 --kind Backup --resource --controller
```

This creates:
- `api/v1alpha1/backup_types.go`: Where CRD schema is defined
- `controllers/backup_controller.go`: Includes implementation of the controller logic

## Step 3: Define  Custom Resource

Edit `api/v1alpha1/backup_types.go` to define what  custom resource looks like:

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

After defining  API, you need to generate code and CRD manifests:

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

Edit `controllers/backup_controller.go` to implement  controller logic:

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

//+kubebuilder:rbac:groups=backups.devopsdayszh.operators.com,resources=backups,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=backups.devopsdayszh.operators.com,resources=backups/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=backups.devopsdayszh.operators.com,resources=backups/finalizers,verbs=update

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

First, install the Custom Resource Definition in  cluster:

```bash
make install
```

Then run the operator locally:

```bash
make run
```

This starts  operator and connects it to  Kubernetes cluster. The operator will run in the foreground and show logs.

## Step 7: Create a Backup Custom Resource

Open a new terminal and create a sample CR. First, create a file named `config/samples/backups_v1alpha1_backup.yaml`:

```yaml
apiVersion: devopsdayszh.operators.com/v1alpha1
kind: Backup
metadata:
  name: hello-operator
spec:
  message: "Hello CloudNativeDenmark, this is my first Kubernetes Operator!"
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

# Breaking it Down


## Package and Import Declarations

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
```

This section establishes the foundational structure of our operator:
- Declares the `controller` package
- Imports necessary libraries

## Controller Structure Definition

```go
// BackupReconciler reconciles a Backup object
type BackupReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}
```

Here we define the main controller structure:
- `BackupReconciler` is the core controller type that implements the reconciliation logic
- It embeds `client.Client` to interact with the Kubernetes API
- It includes a `Scheme` field to help with object serialization/deserialization

## RBAC Annotations

```go
//+kubebuilder:rbac:groups=backups.devopsdayszh.operators.com,resources=backups,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=backups.devopsdayszh.operators.com,resources=backups/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=backups.devopsdayszh.operators.com,resources=backups/finalizers,verbs=update

```

These annotations are used by kubebuilder to generate RBAC (Role-Based Access Control) configurations:
- They specify what permissions our operator needs to function
- Defines access to backup resources, their status subresource, and finalizers
- These annotations are processed during code generation to create proper RBAC manifests

## Reconciliation Function (First Part)

```go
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
```

This section begins the reconciliation function:
- Creates a logger from the context
- Logs the start of reconciliation
- Handles errors

## Reconciliation Logic (Second Part)

```go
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
```

This section implements the core business logic:
- Logs the message 
- If not processed:
  - Updates the status to mark it as processed
  - Handles any errors during status update
  - Logs successful status updates

## Controller Registration

```go
// SetupWithManager sets up the controller with the Manager
func (r *BackupReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Backup{}).
		Complete(r)
}
```

The final section registers the controller with the controller manager:
- Creates a new controller that's managed by the provided manager
- Specifies that it watches `Backup` resources
- Completes the controller setup with our reconciler instance
