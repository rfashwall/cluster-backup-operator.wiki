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

## Step 2: Create an API and Controller

Next, we'll define our custom resource (API) and create a controller for it.

```bash
# Create a simple API and controller
operator-sdk create api --group devopsdayszh --version v1alpha1 --kind Message --resource --controller
```

This creates:
- `api/v1alpha1/message_types.go`: Where you'll define  CRD schema
- `controllers/message_controller.go`: Where you'll implement the controller logic
- Additional scaffold files in `api/` and `controllers/` directories

## Step 3: Define  Custom Resource

Edit `api/v1alpha1/message_types.go` to define what  custom resource looks like:

```go
package v1alpha1

import (
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

// MessageSpec defines the desired state of Message
type MessageSpec struct {
    // Text to be logged by the operator
    // +kubebuilder:validation:MinLength=1
    Text string `json:"text"`
}

// MessageStatus defines the observed state of Message
type MessageStatus struct {
    // Indicates if the message was processed
    Processed bool `json:"processed"`
}

//+kubebuilder:object:root=true
//+kubebuilder:subresource:status
//+kubebuilder:printcolumn:name="Message",type="string",JSONPath=".spec.text"
//+kubebuilder:printcolumn:name="Processed",type="boolean",JSONPath=".status.processed"

// Message is the Schema for the messages API
type Message struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   MessageSpec   `json:"spec,omitempty"`
    Status MessageStatus `json:"status,omitempty"`
}

//+kubebuilder:object:root=true

// MessageList contains a list of Message
type MessageList struct {
    metav1.TypeMeta `json:",inline"`
    metav1.ListMeta `json:"metadata,omitempty"`
    Items           []Message `json:"items"`
}

func init() {
    SchemeBuilder.Register(&Message{}, &MessageList{})
}
```

This defines:
- A `MessageSpec` with a `text` field that users will set
- A `MessageStatus` with a `processed` field that our controller will update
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

Edit `controllers/message_controller.go` to implement  controller logic:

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

// MessageReconciler reconciles a Message object
type MessageReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}

//+kubebuilder:rbac:groups=messages.example.com,resources=messages,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=messages.example.com,resources=messages/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=messages.example.com,resources=messages/finalizers,verbs=update

// Reconcile handles the message resource
func (r *MessageReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	logger := log.FromContext(ctx)
	logger.Info("Starting reconciliation", "request", req.NamespacedName)

	// Fetch the Message instance
	message := &v1alpha1.Message{}
	err := r.Get(ctx, req.NamespacedName, message)
	if err != nil {
		if errors.IsNotFound(err) {
			// Request object not found, could have been deleted
			logger.Info("Message resource not found. Ignoring since object must be deleted")
			return ctrl.Result{}, nil
		}
		// Error reading the object - requeue the request
		logger.Error(err, "Failed to get Message")
		return ctrl.Result{}, err
	}

	// Log the message text - this is our main "action"
	logger.Info("*** OPERATOR MESSAGE ***", "text", message.Spec.Text, "name", message.Name)

	// Update status to show we processed it (if not already processed)
	if !message.Status.Processed {
		logger.Info("Updating message status", "name", message.Name)
		message.Status.Processed = true
		err = r.Status().Update(ctx, message)
		if err != nil {
			logger.Error(err, "Failed to update Message status")
			return ctrl.Result{}, err
		}
		logger.Info("Successfully updated message status to processed")
	}

	return ctrl.Result{}, nil
}

// SetupWithManager sets up the controller with the Manager
func (r *MessageReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Message{}).
		Complete(r)
}

```

The controller:
1. Watches for Message custom resources
2. When it detects a new or updated Message, it logs the message text
3. Updates the status to indicate the message was processed

## Step 6: Install the CRD and Run the Operator Locally

First, install the Custom Resource Definition in  cluster:

```bash
# Install the CRDs into the cluster
make install
```

Then run the operator locally:

```bash
# Run the operator locally (without building an image)
make run
```

This starts  operator and connects it to  Kubernetes cluster. The operator will run in the foreground and show logs.

## Step 7: Create a Message Custom Resource

Open a new terminal and create a sample CR. First, create a file named `config/samples/messages_v1alpha1_message.yaml`:

```yaml
apiVersion: devopsdayszh.operators.com/v1alpha1
kind: Message
metadata:
  name: hello-operator
spec:
  text: "Hello DevOpsDays, this is my first Kubernetes Operator!"
```

Apply it to  cluster:

```bash
kubectl apply -f config/samples/messages_v1alpha1_message.yaml
```

## Step 8: Observe the Operator in Action

Check the terminal where  operator is running. You should see log lines showing:
1. The reconciliation starting
2.  message being logged
3. The status being updated

You can also check the status of  custom resource:

```bash
# See all messages
kubectl get messages

# Get detailed info about  message
kubectl describe message hello-operator
```

The output should show that the message has been processed:

```
Status:
  Processed:  true
```

## Step 9: Try Modifying the Message

Update  message by editing the spec:

```bash
kubectl edit message hello-operator
```

Change the text field to something new and save. The operator will detect the change and log the new message.


## Clean Up

When you're done experimenting:

```bash
# Stop the locally running operator (Ctrl+C in the operator terminal)

# Delete the custom resources
kubectl delete messages --all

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
- Imports necessary libraries:
  - Standard Go packages (context)
  - Kubernetes API libraries for error handling and runtime functionality
  - Controller-runtime packages for building operators
  - Our custom Message API defined in `messagesv1alpha1`

## Controller Structure Definition

```go
// MessageReconciler reconciles a Message object
type MessageReconciler struct {
	client.Client
	Scheme *runtime.Scheme
}
```

Here we define the main controller structure:
- `MessageReconciler` is the core controller type that implements the reconciliation logic
- It embeds `client.Client` to interact with the Kubernetes API
- It includes a `Scheme` field to help with object serialization/deserialization

## RBAC Annotations

```go
//+kubebuilder:rbac:groups=messages.example.com,resources=messages,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=messages.example.com,resources=messages/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=messages.example.com,resources=messages/finalizers,verbs=update

```

These annotations are used by kubebuilder to generate RBAC (Role-Based Access Control) configurations:
- They specify what permissions our operator needs to function
- Defines access to message resources, their status subresource, and finalizers
- These annotations are processed during code generation to create proper RBAC manifests

## Reconciliation Function (First Part)

```go
// Reconcile handles the message resource
func (r *MessageReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	logger := log.FromContext(ctx)
	logger.Info("Starting reconciliation", "request", req.NamespacedName)

	// Fetch the Message instance
	message := &v1alpha1.Message{}
	err := r.Get(ctx, req.NamespacedName, message)
	if err != nil {
		if errors.IsNotFound(err) {
			// Request object not found, could have been deleted
			logger.Info("Message resource not found. Ignoring since object must be deleted")
			return ctrl.Result{}, nil
		}
		// Error reading the object - requeue the request
		logger.Error(err, "Failed to get Message")
		return ctrl.Result{}, err
	}
```

This section begins the reconciliation function:
- Creates a logger from the context
- Logs the start of reconciliation
- Attempts to fetch the Message resource that triggered the reconciliation
- Handles errors

## Reconciliation Logic (Second Part)

```go
	// Log the message text - this is our main "action"
	logger.Info("*** OPERATOR MESSAGE ***", "text", message.Spec.Text, "name", message.Name)

	// Update status to show we processed it (if not already processed)
	if !message.Status.Processed {
		logger.Info("Updating message status", "name", message.Name)
		message.Status.Processed = true
		err = r.Status().Update(ctx, message)
		if err != nil {
			logger.Error(err, "Failed to update Message status")
			return ctrl.Result{}, err
		}
		logger.Info("Successfully updated message status to processed")
	}

	return ctrl.Result{}, nil
}
```

This section implements the core business logic:
- Logs the message content (the primary function of this simple operator)
- Checks if the message has been processed before
- If not processed:
  - Updates the status to mark it as processed
  - Handles any errors during status update
  - Logs successful status updates

## Controller Registration

```go
// SetupWithManager sets up the controller with the Manager
func (r *MessageReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Message{}).
		Complete(r)
}
```

The final section registers the controller with the controller manager:
- Creates a new controller that's managed by the provided manager
- Specifies that it watches `Message` resources
- Completes the controller setup with our reconciler instance
