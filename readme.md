# 🚀 Java Application Deployment using Docker, Kubernetes & Argo CD

## 📁 Project Structure

```text
Java_app/
│
├── pom.xml
├── Dockerfile
│
└── src/
    └── main/
        └── java/
            └── com/
                └── example/
                    └── demo/
                        ├── DemoApplication.java
                        └── HomeController.java
```

## 🏗️ Deployment Architecture

```mermaid
flowchart TD
    A["☕ Java Spring Boot Application"] --> B["📦 Maven Build"]
    B --> C["📄 Executable JAR"]
    C --> D["🐳 Dockerfile"]
    D --> E["🐳 Docker Image"]
    E --> F["☸️ Kubernetes Deployment"]
    F --> G["🚀 Kubernetes Pods"]
    G --> H["🌐 Kubernetes Service"]
    H --> I["🖥️ Minikube"]

    J["⛵ Helm"] -.-> F
    K["🔄 Argo CD"] --> F

    style A fill:#f89820,color:#fff,stroke:#d97706
    style B fill:#c0392b,color:#fff,stroke:#922b21
    style C fill:#2980b9,color:#fff,stroke:#1f618d
    style E fill:#2496ed,color:#fff,stroke:#1565c0
    style F fill:#326ce5,color:#fff,stroke:#1d4ed8
    style G fill:#16a085,color:#fff,stroke:#117864
    style H fill:#8e44ad,color:#fff,stroke:#6c3483
    style I fill:#2c3e50,color:#fff,stroke:#1a252f
    style J fill:#0f9d58,color:#fff,stroke:#0b8043
    style K fill:#ef5350,color:#fff,stroke:#c62828
```

## 🔄 Full CI/CD & GitOps Workflow (GitHub Actions + Argo CD + Minikube)

```mermaid
flowchart LR
    A["👨‍💻 Developer\ngit push to main"] --> B["⚙️ GitHub Actions (CI)\n1. Maven Build & Test\n2. Docker Build & Push\n3. Update Helm values.yaml"]
    B --> C["🐳 Docker Hub\nyashisrani05/java-main-app:&lt;run_id&gt;"]
    B --> D["📦 GitHub (Helm Chart)\nhelm/java-main-app/values.yaml"]
    D --> E["🔄 Argo CD (inside Minikube)\nDetects Git change & Auto-Syncs"]
    C --> F["☸️ Minikube Cluster\nPulls new image & rolls out Pod"]
    E --> F
    F --> G["🌐 App Live\nminikube service java-main-app --url"]
```

### How It Works

1. **CI (GitHub Actions — `.github/workflows/cicd.yaml`)**:
   - **Build & Test (`build`)**: Checks out the repo, sets up Java 17, and runs `mvn clean verify`.
   - **Build & Push (`push`)**: Builds the Docker image from `Dockerfile` and pushes `yashisrani05/java-main-app:<github.run_id>` to Docker Hub.
   - **Update Helm Tag (`update-newtag-in-helm-chart`)**: Updates `image.tag` in `helm/java-main-app/values.yaml` with `<github.run_id>` and pushes the commit back to `main` (`paths-ignore` prevents an infinite CI loop).
2. **CD (Argo CD on Minikube)**:
   - Argo CD runs inside Minikube and continuously watches `helm/java-main-app` in this repository.
   - When `values.yaml` changes in Git, Argo CD detects the **OutOfSync** state and auto-syncs the Helm chart (`deployment.yaml` + `service.yaml`) to Minikube.
   - Minikube pulls the new image tag from Docker Hub and rolls out the updated Pod.

### Required GitHub Repository Secrets

Configure these under **Settings → Secrets and variables → Actions**:
- `DOCKER_USERNAME`: Docker Hub username
- `DOCKER_PASSWORD`: Docker Hub password or access token
- `TOKEN`: GitHub Personal Access Token (with repo write access to push `values.yaml` updates)

---

## ☕ Build Java Application using Maven

```bash
mvn clean package
```

## 🐳 Build Docker Image

```bash
docker build -t java-app:latest .
```

## ☸️ Start Minikube

```bash
minikube start
```

## 📦 Deploy Application on Kubernetes

```bash
kubectl apply -f k8s/
```

## 🔍 Verify Kubernetes Deployment

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

## 🌐 Access Java Application

```bash
minikube service java-app --url
```

## Create helm chart

```bash
helm create java-main-app
```

## ⛵ Install Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## 🔄 Create Argo CD Namespace

```bash
kubectl create namespace argocd
```

## 🚀 Install Argo CD

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 🔍 Check Argo CD Pods

```bash
kubectl get pods -n argocd
```

## 🌐 Access Argo CD Dashboard

```bash
kubectl port-forward --address=0.0.0.0 svc/argocd-server -n argocd 9090:443
```

## 🔑 Get Argo CD Admin Password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
echo
```

## 🔗 Connect This Repo in Argo CD

1. Open `https://localhost:9090` and log in with username `admin` and the password above.
2. Click **+ NEW APP** and fill in:
   - **Application Name**: `java-main-app`
   - **Project**: `default`
   - **Sync Policy**: `Automatic` (enable **Self Heal**)
   - **Repository URL**: `<your-github-repo-url>`
   - **Revision**: `main`
   - **Path**: `helm/java-main-app`
   - **Cluster URL**: `https://kubernetes.default.svc`
   - **Namespace**: `default`
3. Click **Create**. Argo CD will deploy the Helm chart to Minikube.
4. Access the running app:
   ```bash
   minikube service java-main-app --url
   ```

## 🎯 Live Demo Steps

1. Update `src/main/java/com/example/demo/HomeController.java` and `git push` to `main`.
2. Watch **GitHub Actions** run `build` → `push` → `update-newtag-in-helm-chart`.
3. Verify the new `<run_id>` image tag appears in **Docker Hub** and in `helm/java-main-app/values.yaml`.
4. Open **Argo CD** (`https://localhost:9090`), click **Refresh** (or wait for auto-poll), and watch it sync the new Pod in Minikube.
5. Refresh the app URL from `minikube service java-main-app --url` to see the live change.

## 🧹 Cleanup Kubernetes Resources

```bash
kubectl delete -f k8s/
```