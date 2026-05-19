Our backup controller allows users to:
- Define which Kubernetes resources to back up
- Store backups in a MinIO object storage bucket
- Track backup status (in progress, completed, or failed)

The implementation consists of two main components:
1. A Custom Resource Definition (CRD) for `Backup` resources
2. A controller that processes these resources and performs the actual backup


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

### Checkout checkpoint
```bash
git checkout 01-implement-backup-controller
```

## 1. Defining the Backup API

First, let's look at our CRD defined in `backup_types.go`:

```go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

type Status string

const (
	BackupStatusCompleted  Status = "Completed"
	BackupStatusFailed     Status = "Failed"
	BackupStatusInProgress Status = "InProgress"
)

// Resource defines a Kubernetes resource with its name, group and version
type Resource struct {
	// Name is the name of the Kubernetes resource
	Name string `json:"name"`
	// Group is the API group the resource belongs to.
	// For resources in the core API group (e.g., "pods", "services"), leave this empty.
	Group string `json:"group,omitempty"`
	// Version is the API version of the resource.
	Version string `json:"version,omitempty"`
}

// BackupSpec defines the desired state of Backup
type BackupSpec struct {
	// Resources is a list of Kubernetes resources to include in the backup
	Resources []Resource `json:"resources"`
	// StorageBucket is the name of the MinIO bucket to store backups.
	StorageBucket string `json:"storageBucket"`
}

// BackupStatus defines the observed state of Backup
type BackupStatus struct {
	// BackupFileName is the name of the backup file in MinIO.
	BackupFileName string `json:"backupFileName,omitempty"`
	// CompletionTime is the time at which the backup was completed.
	CompletionTime *metav1.Time `json:"completionTime,omitempty"`
	// +kubebuilder:validation:Enum=Completed;Failed;InProgress
	// Status of the backup.  Can be "Completed", "Failed", or "InProgress".
	Status Status `json:"status,omitempty"`
	// Error message if the backup failed.
	Error string `json:"error,omitempty"`
	// StartTime is the time at which the backup was started.
	StartTime *metav1.Time `json:"startTime,omitempty"`
}

//+kubebuilder:object:root=true
//+kubebuilder:subresource:status
//+kubebuilder:printcolumn:name="Status",type="string",JSONPath=".status.status"
//+kubebuilder:printcolumn:name="Age",type="date",JSONPath=".metadata.creationTimestamp"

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

### Status Type

We define a simple status enum for tracking backup progress:

### Resource Definition

The `Resource` type identifies which Kubernetes resources to include in the backup:

Each resource is identified by:
- `Name`: The resource type name (e.g., "Pod", "Deployment")
- `Group`: The API group (empty for core resources)
- `Version`: The API version

### Backup Specification

The `BackupSpec` defines what we want to back up:

This allows users to:
- List which resources to include in the backup
- Specify which MinIO bucket to store the backup in

### Backup Status

The `BackupStatus` tracks the backup operation:

This includes:
- The backup filename in MinIO
- Start and completion timestamps
- Current status (in progress, completed, failed)
- Error information if applicable

### Custom Resource Definition

Finally, we define the complete `Backup` CRD:

The `kubebuilder` annotations define:
- That this is a root CRD object
- That status is a separate subresource
- Custom columns for `kubectl get backup` output

We also define a `BackupList` type for listing backups and register both types with the scheme builder.


## 2. Implementing the Controller

Now let's implement the Backup controller in `backup_controller.go`:

### Controller Structure

The controller embeds the Kubernetes client and the runtime scheme:

```go
type BackupReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}
```

### RBAC Permissions

The controller needs appropriate permissions, defined via annotations:

```go
//+kubebuilder:rbac:groups=operators.com,resources=backups,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=operators.com,resources=backups/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=operators.com,resources=backups/finalizers,verbs=update

// For accessing resources to back up
//+kubebuilder:rbac:groups="",resources=*,verbs=get;list
//+kubebuilder:rbac:groups=apps,resources=*,verbs=get;list
//+kubebuilder:rbac:groups=batch,resources=*,verbs=get;list
```

For simplicity, we request broad permissions. In production, you would limit these to only what's necessary.

### Reconcile Function

The core logic is in the `Reconcile` function, which processes each `Backup` resource:

```go
func (r *BackupReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    logger := log.FromContext(ctx)
    logger.Info("Starting reconciliation", "request", req.NamespacedName)
    
    // Fetch the Backup instance
    backup := &v1alpha1.Backup{}
    err := r.Get(ctx, req.NamespacedName, backup)
    // Error handling...
```

### Processing Logic

Next, the controller checks if the backup is already complete:

```go
// Check if the status is already completed or failed
if backup.Status.Status == v1alpha1.BackupStatusCompleted || backup.Status.Status == v1alpha1.BackupStatusFailed {
    logger.Info("Backup already completed or failed, skipping", "status", backup.Status.Status)
    return ctrl.Result{}, nil
}
```

### MinIO Client Setup

The controller initializes a MinIO client for storing backups:

```go
// Initialize MinIO client
minioClient, err := minio.New("localhost:9000", &minio.Options{
    Creds:  credentials.NewStaticV4("minioadmin", "minioadmin123", ""),
    Secure: false,
})
// Error handling and status update...
```

In a production environment, you would (we will see how at the end):
1. Store these credentials in a Kubernetes Secret
2. Configure the MinIO endpoint via environment variables or config maps

> **Workshop credentials:** Use `minioadmin` / `minioadmin123` — these match the MinIO instance started in the setup step.

### Backup Status Updates

The controller updates the status to "InProgress" when starting:

```go
// Set status to InProgress and update StartTime
if backup.Status.Status != v1alpha1.BackupStatusInProgress {
    backup.Status.Status = v1alpha1.BackupStatusInProgress
    now := metav1.Now()
    backup.Status.StartTime = &now
    if err := r.Status().Update(ctx, backup); err != nil {
        logger.Error(err, "unable to update Backup status")
        return ctrl.Result{}, err
    }
}
```

### Resource Collection

Now the controller collects and processes each requested resource:

```go
// BACKUP LOGIC
allItems := make([]unstructured.Unstructured, 0)
for _, resource := range backup.Spec.Resources {
    // Get resources of the specified type
    resourceList := &unstructured.UnstructuredList{}
    resourceList.SetGroupVersionKind(schema.GroupVersionKind{
        Group:   resource.Group,
        Version: resource.Version,
        Kind:    resource.Name + "List",
    })

    err := r.List(ctx, resourceList, client.InNamespace(backup.Namespace))
    // Error handling...

    // Process each resource
    for _, item := range resourceList.Items {
        // Remove unnecessary data
        unstructured.RemoveNestedField(item.Object, "metadata", "creationTimestamp")
        unstructured.RemoveNestedField(item.Object, "metadata", "generation")
        unstructured.RemoveNestedField(item.Object, "metadata", "resourceVersion")
        unstructured.RemoveNestedField(item.Object, "metadata", "uid")
        unstructured.RemoveNestedField(item.Object, "status")
        allItems = append(allItems, item)
    }
}
```

This code:
1. Iterates through each requested resource type
2. Lists all resources of that type in the namespace
3. Cleans up metadata and status fields
4. Collects all resources into a single array

### Saving to MinIO

Finally, the controller serializes the data and uploads it to MinIO:

```go
data, err := json.Marshal(allItems)
// Error handling...

objectName := fmt.Sprintf("%s.json", backup.Name)
_, err = minioClient.PutObject(ctx, backup.Spec.StorageBucket, objectName, 
    bytes.NewReader(data), int64(len(data)), minio.PutObjectOptions{
        ContentType: "application/json",
})
// Error handling...

// Update status to Completed
backup.Status.Status = v1alpha1.BackupStatusCompleted
now := metav1.Now()
backup.Status.CompletionTime = &now
backup.Status.BackupFileName = objectName
backup.Status.Error = "" 

if err := r.Status().Update(ctx, backup); err != nil {
    logger.Error(err, "unable to update Backup status")
    return ctrl.Result{}, err
}
```

This marks the backup as completed and records the filename for future reference.

## Testing the Full Backup Process

### Create test resources

1. Create a Namespace

```bash
kubectl create namespace nginx
```

2. Create a Secret

```bash
kubectl create secret generic my-nginx-secret \
  --from-literal=username=myuser \
  --from-literal=password=MySuperSecretPassword \
  --namespace=nginx
```

3. Create an Nginx Deployment

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: nginx
spec:
  replicas: 1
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
        image: nginx:1.23.4 # Using a specific version tag
        ports:
        - containerPort: 80
        env:
        - name: USERNAME
          valueFrom:
            secretKeyRef:
              name: my-nginx-secret
              key: username
        - name: PASSWORD
          valueFrom:
            secretKeyRef:
              name: my-nginx-secret
              key: password
EOF
```

4. Create a Service

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: nginx
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
EOF
```
### Test the complete backup process

0. Update Dependencies
   ```sh
   go mod tidy
   ```

1. Install manifests:
   ```sh
   make manifests && make install
   ```

2. **Open a new terminal**, then run the controller (it blocks the terminal with logs):
   ```sh
   make run
   ```

3. Create a backup:
```sh
kubectl apply -f - <<EOF
    apiVersion: operators.com/v1alpha1
    kind: Backup
    metadata:
        name: backup-sample
        namespace: nginx
    spec:
        resources:
        - name: Secret
          group: ""
          version: v1
        - name: Service
          group: ""
          version: v1
        - name: Deployment
          group: apps
          version: v1
        storageBucket: workshop-backups
EOF
```

4. Monitor the backup status:
   ```sh
   kubectl get backups
   kubectl describe backup backup-sample
   ```

We should see:
- Status change from "InProgress" to "Completed"
- The `backupFileName` set in the status
- The backup file appear in your MinIO bucket

## Controller Full Code

```go
package controller

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"

	"github.com/minio/minio-go/v7"
	"github.com/minio/minio-go/v7/pkg/credentials"
	"k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log"

	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime/schema"

	v1alpha1 "github.com/rfashwall/cluster-backup-operator/api/v1alpha1"
)

// BackupReconciler reconciles a Backup object
type BackupReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}

//+kubebuilder:rbac:groups=operators.com,resources=backups,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=operators.com,resources=backups/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=operators.com,resources=backups/finalizers,verbs=update

// For simplicity, we're adding RBAC permissions to list and get all resources.
// In a production setting, you'd want to be more specific about what your Operator needs to access.
//+kubebuilder:rbac:groups="",resources=*,verbs=get;list
//+kubebuilder:rbac:groups=apps,resources=*,verbs=get;list
//+kubebuilder:rbac:groups=batch,resources=*,verbs=get;list
// ...add other API groups as needed...

func (r *BackupReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	logger := log.FromContext(ctx)
	logger.Info("Starting reconciliation", "request", req.NamespacedName)
	// Fetch the Backup instance
	backup := &v1alpha1.Backup{}
	err := r.Get(ctx, req.NamespacedName, backup)
	if err != nil {
		if errors.IsNotFound(err) {
			return ctrl.Result{}, nil
		}
		return ctrl.Result{}, err
	}

	// Check if the status is already completed or failed.  If so, don't do anything.
	if backup.Status.Status == v1alpha1.BackupStatusCompleted || backup.Status.Status == v1alpha1.BackupStatusFailed {
		logger.Info("Backup already completed or failed, skipping", "status", backup.Status.Status)
		return ctrl.Result{}, nil
	}

	// Initialize MinIO client (replace with your actual credentials and endpoint)
	minioClient, err := minio.New("localhost:9000", &minio.Options{
		Creds:  credentials.NewStaticV4("minioadmin", "minioadmin123", ""),
		Secure: false,
	})
	if err != nil {
		// Update status to Failed and set the error message.
		backup.Status.Status = v1alpha1.BackupStatusFailed
		backup.Status.Error = fmt.Sprintf("error initializing MinIO client: %v", err)
		if err := r.Status().Update(ctx, backup); err != nil {
			logger.Error(err, "unable to update Backup status")
		}
		return ctrl.Result{}, fmt.Errorf("error initializing MinIO client: %w", err) // Return the error for potential retry
	}

	// Set status to InProgress and update StartTime
	if backup.Status.Status != v1alpha1.BackupStatusInProgress {
		backup.Status.Status = v1alpha1.BackupStatusInProgress
		now := metav1.Now()
		backup.Status.StartTime = &now
		if err := r.Status().Update(ctx, backup); err != nil {
			logger.Error(err, "unable to update Backup status")
			return ctrl.Result{}, err // Return original error, but try updating status.
		}
	}

	// BACKUP LOGIC
	allItems := make([]unstructured.Unstructured, 0)
	for _, resource := range backup.Spec.Resources {
		// Get resources of the specified type
		resourceList := &unstructured.UnstructuredList{}
		resourceList.SetGroupVersionKind(schema.GroupVersionKind{
			Group:   resource.Group,
			Version: resource.Version,
			Kind:    resource.Name + "List",
		})

		err := r.List(ctx, resourceList, client.InNamespace(backup.Namespace))
		if err != nil {
			// Update status to Failed and set the error message.
			backup.Status.Status = v1alpha1.BackupStatusFailed
			backup.Status.Error = fmt.Sprintf("failed to list %s: %v", resource.Name, err)
			if err := r.Status().Update(ctx, backup); err != nil {
				logger.Error(err, "unable to update Backup status")
			}
			return ctrl.Result{}, fmt.Errorf("failed to list %s: %w", resource.Name, err)
		}

		// Serialize each resource to JSON and append to the list
		for _, item := range resourceList.Items {
			// Remove unnecessary data.
			unstructured.RemoveNestedField(item.Object, "metadata", "creationTimestamp")
			unstructured.RemoveNestedField(item.Object, "metadata", "generation")
			unstructured.RemoveNestedField(item.Object, "metadata", "resourceVersion")
			unstructured.RemoveNestedField(item.Object, "metadata", "uid")
			unstructured.RemoveNestedField(item.Object, "status")
			allItems = append(allItems, item)
		}
	}

	data, err := json.Marshal(allItems)
	if err != nil {
		// Update status to Failed and set the error message.
		backup.Status.Status = v1alpha1.BackupStatusFailed
		backup.Status.Error = fmt.Sprintf("failed to marshal resources to JSON: %v", err)
		if err := r.Status().Update(ctx, backup); err != nil {
			logger.Error(err, "unable to update Backup status")
		}
		return ctrl.Result{}, fmt.Errorf("failed to marshal resources to JSON: %w", err)
	}

	objectName := fmt.Sprintf("%s.json", backup.Name)
	_, err = minioClient.PutObject(ctx, backup.Spec.StorageBucket, objectName, bytes.NewReader(data), int64(len(data)), minio.PutObjectOptions{
		ContentType: "application/json",
	})

	if err != nil {
		// Update status to Failed and set the error message.
		backup.Status.Status = v1alpha1.BackupStatusFailed
		backup.Status.Error = fmt.Sprintf("failed to upload to MinIO: %v", err)

		if updateErr := r.Status().Update(ctx, backup); updateErr != nil {
			logger.Error(updateErr, "unable to update Backup status after MinIO upload failure")
		}
		return ctrl.Result{}, fmt.Errorf("failed to upload to MinIO: %w", err)
	}

	// Update status to Completed, set CompletionTime and BackupFileName.
	backup.Status.Status = v1alpha1.BackupStatusCompleted
	now := metav1.Now()
	backup.Status.CompletionTime = &now
	backup.Status.BackupFileName = objectName
	backup.Status.Error = ""

	if err := r.Status().Update(ctx, backup); err != nil {
		logger.Error(err, "unable to update Backup status")
		return ctrl.Result{}, err
	}

	logger.Info("Backup completed successfully", "backup", backup.Name, "file", objectName)
	return ctrl.Result{}, nil
}

// SetupWithManager sets up the controller with the Manager.
func (r *BackupReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Backup{}).
		Complete(r)
}
```