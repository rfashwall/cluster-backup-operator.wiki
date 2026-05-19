The Restore API allows users to create restore operations that:
- Reference a specific backup name
- Specify the MinIO storage bucket containing the backup

### Checkout checkpoint
```bash
git checkout 02-implement-restore-controller-new
```

## What we want to achive

```mermaid
 flowchart TB
      user([User / Operator])

      subgraph k8s["Kubernetes Cluster"]
          api[Kubernetes API Server]

          subgraph crds["Custom Resources (CRDs)"]
              backupCR["Backup CR<br/>spec: resources, storageBucket<br/>status: InProgress / Completed / Failed"]
              restoreCR["Restore CR<br/>spec: backupName, storageBucket<br/>status: InProgress / Completed / Failed"]
          end

          subgraph operator["Cluster Backup Operator"]
              bc["BackupReconciler<br/>(reconcile loop)"]
              rc["RestoreReconciler<br/>(reconcile loop)"]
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

      %% Restore flow
      user -->|A. kubectl apply Restore| api
      api --> restoreCR
      restoreCR -->|watch / triggers| rc
      rc -->|B. Download backup JSON| minio
      rc -->|C. Create / Update resources| api
      api --> res
      rc -->|D. Update status| restoreCR

```

## 1. Creating the Restore API Types

Let's create our Restore Custom Resource Definition:

```bash
operator-sdk create api --version v1alpha1 --kind Restore --resource --controller
```

### Restore API Definition

```go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

const (
	RestoreStatusCompleted  Status = "Completed"
	RestoreStatusFailed     Status = "Failed"
	RestoreStatusInProgress Status = "InProgress"
)

// RestoreSpec defines the desired state of Restore
type RestoreSpec struct {
	BackupName string `json:"backupName"`
	// StorageBucket is the name of the MinIO bucket to store backups.
	StorageBucket string `json:"storageBucket"`
}

// RestoreStatus defines the observed state of Restore
type RestoreStatus struct {
	Status  Status `json:"status"`
	Message string `json:"message,omitempty"`
}

//+kubebuilder:object:root=true
//+kubebuilder:subresource:status
//+kubebuilder:printcolumn:name="Status",type=string,JSONPath=`.status.status`

// Restore is the Schema for the restores API
type Restore struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	Spec   RestoreSpec   `json:"spec,omitempty"`
	Status RestoreStatus `json:"status,omitempty"`
}

//+kubebuilder:object:root=true

// RestoreList contains a list of Restore
type RestoreList struct {
	metav1.TypeMeta `json:",inline"`
	metav1.ListMeta `json:"metadata,omitempty"`
	Items           []Restore `json:"items"`
}

func init() {
	SchemeBuilder.Register(&Restore{}, &RestoreList{})
}

```

## 2. Building the Restore Controller

The controller follows these main steps:
1. Retrieve the Restore custom resource
2. Initialize a MinIO client
3. Set the restore status to "InProgress"
4. Download the backup object from MinIO
5. Apply the resources from the backup to the cluster
6. Set the restore status to "Completed" when done


```go
// Download and apply from MinIO
object, err := minioClient.GetObject(ctx, restore.Spec.StorageBucket, fmt.Sprintf("%s.json", restore.Spec.BackupName), minio.GetObjectOptions{})
if err != nil {
    restore.Status.Status = v1alpha1.RestoreStatusFailed
    restore.Status.Message = "Error getting backup files from MinIO"
    r.Status().Update(ctx, restore)
    return ctrl.Result{}, fmt.Errorf("failed to get object from MinIO: %w", err)
}
defer object.Close()

buf := new(bytes.Buffer)
buf.ReadFrom(object)
fileContent := buf.String()
items := make([]unstructured.Unstructured, 0)
json.Unmarshal([]byte(fileContent), &items)
```

### Implement Resource Restoration

The most complex part of our controller is handling the resource restoration:

```go
for _, obj := range items {
    //Try to create, if already exists then update.
    existing := &unstructured.Unstructured{}
    existing.SetGroupVersionKind(obj.GroupVersionKind())
    err = r.Client.Get(ctx, types.NamespacedName{Name: obj.GetName(), Namespace: obj.GetNamespace()}, existing)

    if err != nil && errors.IsNotFound(err) {
        err = r.Client.Create(ctx, &obj)
        if err != nil {
            restore.Status.Status = v1alpha1.RestoreStatusFailed
            restore.Status.Message = "Error creating resource"
            r.Status().Update(ctx, restore)
            return ctrl.Result{}, fmt.Errorf("failed to create resource: %w", err)
        }
    } else if err == nil {
        obj.SetResourceVersion(existing.GetResourceVersion())
        err = r.Client.Update(ctx, &obj)

        if err != nil {
            restore.Status.Status = v1alpha1.RestoreStatusFailed
            restore.Status.Message = "Error updating resource"
            r.Status().Update(ctx, restore)
            return ctrl.Result{}, fmt.Errorf("failed to update resource: %w", err)
        }
    } else {
        restore.Status.Status = v1alpha1.RestoreStatusFailed
        restore.Status.Message = "Error getting resource"
        r.Status().Update(ctx, restore)
        return ctrl.Result{}, fmt.Errorf("failed to get resource: %w", err)
    }
}
```

For each resource in the backup:
1. We check if it already exists in the cluster
2. If it doesn't exist, we create it
3. If it exists, we update it with the backup version (ensuring we preserve the resource version)
4. If any errors occur, we mark the restore as failed

### Deploy and Test restore Controller

Let's deploy our completed controller:

```bash
# Regenerate manifests and install CRDs
make manifests && make install
```

**Open a new terminal**, then run the operator (it blocks with logs):
```bash
make run
```

### Wipe out the cluster
We will try to mimic a production disaster

1. delete the cluster


```sh
   kind delete cluster --name workshop
```
2. spin up a new one and do our restore.

```sh
   kind delete cluster --name workshop
``` 

### Create a restore

```bash
kubectl create ns nginx 

cat <<EOF | kubectl apply -f -
apiVersion: operators.com/v1alpha1
kind: Restore
metadata:
    name: restore-sample
    namespace: nginx
spec:
    backupName: backup-sample
    storageBucket: workshop-backups
EOF
```

Monitor the restore operation:
```bash
kubectl get restores
kubectl describe restore restore-sample
```

## Controller Full Code

```go
package controller

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"

	minio "github.com/minio/minio-go/v7"
	"github.com/minio/minio-go/v7/pkg/credentials"
	v1alpha1 "github.com/rfashwall/cluster-backup-operator/api/v1alpha1"
	"k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/types"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log"
)

// +kubebuilder:rbac:groups=operators.com,resources=restores,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=operators.com,resources=restores/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=operators.com,resources=restores/finalizers,verbs=update
// +kubebuilder:rbac:groups=operators.com,resources=backups,verbs=get;list;watch  // Need to read Backups!
// +kubebuilder:rbac:groups="",resources=secrets,verbs=get;list;watch // Needed to read secrets!
// +kubebuilder:rbac:groups=*,resources=*,verbs=create;update;patch;delete  // Broad permissions for applying resources
// RestoreReconciler reconciles a Restore object
type RestoreReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}

func (r *RestoreReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	logger := log.FromContext(ctx)
	logger.Info("Starting reconciliation", "request", req.NamespacedName)

	// Fetch the Restore instance
	restore := &v1alpha1.Restore{}
	err := r.Get(ctx, req.NamespacedName, restore)
	if err != nil {
		if errors.IsNotFound(err) {
			return ctrl.Result{}, nil
		}
		return ctrl.Result{}, err
	}

	// Skip if already finished — prevents re-running on every reconciliation
	if restore.Status.Status == v1alpha1.RestoreStatusCompleted || restore.Status.Status == v1alpha1.RestoreStatusFailed {
		logger.Info("Restore already finished, skipping", "status", restore.Status.Status)
		return ctrl.Result{}, nil
	}

	// Initialize MinIO client
	minioClient, err := minio.New("localhost:9000", &minio.Options{
		Creds:  credentials.NewStaticV4("minioadmin", "minioadmin123", ""),
		Secure: false,
	})

	if err != nil {
		restore.Status.Status = v1alpha1.RestoreStatusFailed
		restore.Status.Message = fmt.Sprintf("Failed to connect to MinIO: %v", err)
		r.Status().Update(ctx, restore)
		return ctrl.Result{}, err
	}

	// Set restore to running state
	restore.Status.Status = v1alpha1.RestoreStatusInProgress
	r.Status().Update(ctx, restore)

	// Download and apply from MinIO
	object, err := minioClient.GetObject(ctx, restore.Spec.StorageBucket, fmt.Sprintf("%s.json", restore.Spec.BackupName), minio.GetObjectOptions{})
	if err != nil {
		restore.Status.Status = v1alpha1.RestoreStatusFailed
		restore.Status.Message = "Error getting backup files from MinIO"
		r.Status().Update(ctx, restore)
		return ctrl.Result{}, fmt.Errorf("failed to get object from MinIO: %w", err)
	}
	defer object.Close()

	buf := new(bytes.Buffer)
	if _, err := buf.ReadFrom(object); err != nil {
		restore.Status.Status = v1alpha1.RestoreStatusFailed
		restore.Status.Message = fmt.Sprintf("Error reading backup data: %v", err)
		r.Status().Update(ctx, restore)
		return ctrl.Result{}, fmt.Errorf("failed to read backup object: %w", err)
	}

	items := make([]unstructured.Unstructured, 0)
	if err := json.Unmarshal(buf.Bytes(), &items); err != nil {
		restore.Status.Status = v1alpha1.RestoreStatusFailed
		restore.Status.Message = fmt.Sprintf("Error parsing backup data: %v", err)
		r.Status().Update(ctx, restore)
		return ctrl.Result{}, fmt.Errorf("failed to unmarshal backup: %w", err)
	}

	for _, obj := range items {
		//Try to create, if already exists then update.
		existing := &unstructured.Unstructured{}
		existing.SetGroupVersionKind(obj.GroupVersionKind())
		err = r.Client.Get(ctx, types.NamespacedName{Name: obj.GetName(), Namespace: obj.GetNamespace()}, existing)

		if err != nil && errors.IsNotFound(err) {
			err = r.Client.Create(ctx, &obj)
			if err != nil {
				restore.Status.Status = v1alpha1.RestoreStatusFailed
				restore.Status.Message = "Error creating resource"
				r.Status().Update(ctx, restore)
				return ctrl.Result{}, fmt.Errorf("failed to create resource: %w", err)
			}
		} else if err == nil {
			obj.SetResourceVersion(existing.GetResourceVersion())
			err = r.Client.Update(ctx, &obj)

			if err != nil {
				restore.Status.Status = v1alpha1.RestoreStatusFailed
				restore.Status.Message = "Error updating resource"
				r.Status().Update(ctx, restore)
				return ctrl.Result{}, fmt.Errorf("failed to update resource: %w", err)
			}
		} else {
			restore.Status.Status = v1alpha1.RestoreStatusFailed
			restore.Status.Message = "Error getting resource"
			r.Status().Update(ctx, restore)
			return ctrl.Result{}, fmt.Errorf("failed to get resource: %w", err)
		}
	}

	restore.Status.Status = v1alpha1.RestoreStatusCompleted
	restore.Status.Message = "Restore completed successfully."
	r.Status().Update(ctx, restore)
	return ctrl.Result{}, nil
}

// SetupWithManager sets up the controller with the Manager.
func (r *RestoreReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Restore{}).
		Complete(r)
}

```