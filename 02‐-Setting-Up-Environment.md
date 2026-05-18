We'll be using the following tools:

- **Go:**  Our programming language ([https://go.dev/](https://go.dev/))
- **Kind:**  To create a local Kubernetes cluster ([https://kind.sigs.k8s.io/](https://kind.sigs.k8s.io/))
- **Docker:**  For containerization (often installed alongside Kind) ([https://www.docker.com/](https://www.docker.com/))
- **Operator SDK:**  A toolkit for building Operators ([https://sdk.operatorframework.io/](https://sdk.operatorframework.io/))
- **MinIO:** S3-compatible object storage for our backups ([https://min.io/](https://min.io/)) 


# Using Github Codespace(Recommended)

Sometimes, setup would not work due to OS, or other unknown issues, we have a Plan B for you!

## Fork Repo [https://tinyurl.com/k8s-cbo](https://github.com/rfashwall/cluster-backup-operator)

#### Once you fork repo, create a codespace

[Create Codespace.webm](https://github.com/user-attachments/assets/7b6134c1-318d-41cd-8cc3-afbe94dff42d)

#### Open in VS Code

Install Codespace Plugin and then connect

[Open in VS Code.webm](https://github.com/user-attachments/assets/5342d636-034c-46f5-977d-a823de73eedb)

### Install Tools

Docker, Go, Helm are already installed :slightly_smiling_face: 

#### Install Kind

##### Linux
```bash
# For AMD64 / x86_64
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.31.0/kind-linux-amd64
# For ARM64
[ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.31.0/kind-linux-arm64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

##### Mac

```bash
# For Intel Macs
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.31.0/kind-darwin-amd64
# For M1 / ARM Macs
[ $(uname -m) = arm64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.31.0/kind-darwin-arm64
chmod +x ./kind
mv ./kind /some-dir-in-your-PATH/kind
```

#### Install operator-sdk

```bash
export ARCH=$(case $(uname -m) in x86_64) echo -n amd64 ;; aarch64) echo -n arm64 ;; *) echo -n $(uname -m) ;; esac)
export OS=$(uname | awk '{print tolower($0)}')

export OPERATOR_SDK_DL_URL=https://github.com/operator-framework/operator-sdk/releases/download/v1.39.1
curl -LO ${OPERATOR_SDK_DL_URL}/operator-sdk_${OS}_${ARCH}

gpg --keyserver keyserver.ubuntu.com --recv-keys 052996E2A20B5C7E

curl -LO ${OPERATOR_SDK_DL_URL}/checksums.txt
curl -LO ${OPERATOR_SDK_DL_URL}/checksums.txt.asc
gpg -u "Operator SDK (release) <cncf-operator-sdk@cncf.io>" --verify checksums.txt.asc

grep operator-sdk_${OS}_${ARCH} checksums.txt | sha256sum -c -

chmod +x operator-sdk_${OS}_${ARCH} && sudo mv operator-sdk_${OS}_${ARCH} /usr/local/bin/operator-sdk
```

#### Run Minio in Docker

```bash
mkdir -p ${HOME}/minio/data

docker run \
   -p 9000:9000 \
   -p 9001:9001 \
   --user $(id -u):$(id -g) \
   --name minio \
   -e "MINIO_ROOT_USER=minioadmin" \
   -e "MINIO_ROOT_PASSWORD=minioadmin123" \
   -v ${HOME}/minio/data:/data \
   quay.io/minio/minio server /data --console-address ":9001"
```

> **Codespace users:** After starting MinIO, open the **Ports** panel in VS Code (bottom bar), find port 9001, and click the globe icon to open it in your browser. The port must be set to **Public** visibility for the MinIO console to load.

> **Note:** The credentials above are for the workshop only — never use simple passwords like these in a real environment.

# Local Setup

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

## Step 4: Install Operator SDK 

1. Refer to installation documentation [https://sdk.operatorframework.io/docs/installation/](https://sdk.operatorframework.io/docs/installation/)

2. **Verify:**
   ```bash
   operator-sdk version
   ```

## Step 5: Run MinIO

 - We'll use Docker to set up a MinIO instance.

   ```bash
   mkdir -p ${HOME}/minio/data

   docker run \
   -p 9000:9000 \
   -p 9001:9001 \
   --user $(id -u):$(id -g) \
   --name minio \
   -e "MINIO_ROOT_USER=minioadmin" \
   -e "MINIO_ROOT_PASSWORD=minioadmin123" \
   -v ${HOME}/minio/data:/data \
   quay.io/minio/minio server /data --console-address ":9001"
   ```
 - In a new browser open [http://localhost:9001](http://localhost:9001), login with `minioadmin` / `minioadmin123`, and create a new bucket named `workshop-backups`
      ![minio console](https://github.com/user-attachments/assets/09a44b1b-a1a9-4d54-bee2-32bc60128df3)

> **Note:** These credentials are for the workshop only — never use simple passwords like these in production.

## Step 6: Create a Kind Cluster and Verify kubectl

```bash
kind create cluster --name workshop
```

After creation, verify kubectl is pointed at the new cluster:

```bash
kubectl config use-context kind-workshop
kubectl get nodes
```

You should see one node in `Ready` state before continuing.

