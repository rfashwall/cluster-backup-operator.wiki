We'll be using the following tools:

- **Go:**  Our programming language ([https://go.dev/](https://go.dev/))
- **Kind:**  To create a local Kubernetes cluster ([https://kind.sigs.k8s.io/](https://kind.sigs.k8s.io/))
- **Docker:**  For containerization (often installed alongside Kind) ([https://www.docker.com/](https://www.docker.com/))
- **Helm:**  A package manager for Kubernetes ([https://helm.sh/](https://helm.sh/))
- **Operator SDK:**  A toolkit for building Operators ([https://sdk.operatorframework.io/](https://sdk.operatorframework.io/))
- **MinIO:** S3-compatible object storage for our backups ([https://min.io/](https://min.io/)) 

## Step 1: Install Go

1. **Download:** Go to [https://go.dev/doc/install](https://go.dev/doc/install) and download the appropriate installer for your operating system.
2. **Install:** Run the installer.  The default settings usually work well.
3. **Verify:** Open your terminal or command prompt and run:
   ```bash
   go version 
   ```
   You should see the Go version you installed. 

## Step 2: Install Kind

1. **Follow the Kind Installation Instructions:** [https://kind.sigs.k8s.io/docs/user/quick-start/#installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
2. **Verify Installation:**
   ```bash
   kind version
   ```

## Step 3: Install Docker 

* **If You Need Docker:** If Docker isn't installed, go to [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/) and follow the instructions for your operating system.

## Step 4: Install Helm

1.  **Refer to Helm's Documentation:** [https://helm.sh/docs/intro/install/](https://helm.sh/docs/intro/install/)

2. **Verify Installation:**
   ```bash
   helm version
   ```

## Step 5: Install Operator SDK 

1. Refer to installation documentation [https://sdk.operatorframework.io/docs/installation/](https://sdk.operatorframework.io/docs/installation/)

2. **Verify:**
   ```bash
   operator-sdk version
   ```

## Step 6: Install MinIO

 We'll use Helm to set up a MinIO instance in our local Kubernetes cluster.

1. **Create a Kubernetes Cluster:**
   ```bash
   kind create cluster --name k8s-operator-workshop 
   ```
2. **Add the MinIO Helm Repository:**
   ```bash 
   helm repo add minio https://minio.github.io/minio/
   ```
3. **Update Your Helm Repositories:**
   ```bash
   helm repo update
   ```
4. **Install MinIO:**
   ```bash
   helm install minio minio/minio \
      --set resources.requests.memory=512Mi \
      --set replicas=1 \
      --set persistence.enabled=false \
      --set mode=standalone \
      --set rootUser=rootuser,rootPassword=rootpass 
   ```
   This command will install MinIO with the access key "minioadmin" and secret key "minioadmin" (**for development purposes only!**).
5. **Verify MinIO Installation:**
    - You should see the MinIO pods running in your cluster:
        ```bash
        kubectl get pods
        ```
6. **Setup Bucket:**
    - Open a new console and port forward console
        ```
        kubectl port-forward services/minio-console 9001:9001
        ```
    - Open a new console and port forward client
        ```
        kubectl port-forward services/minio 9000:9000
        ```
    - In a new browser open [http://localhost:9001](http://localhost:9001), login and create a new bucket named `devopsdayszh` 
      ![minio console](https://github.com/user-attachments/assets/09a44b1b-a1a9-4d54-bee2-32bc60128df3)

