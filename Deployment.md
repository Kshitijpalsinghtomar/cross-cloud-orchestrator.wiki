---

## 🚢 Deployment (Page: `Deployment`)

We support two primary deployment strategies: **Docker Compose** for local development/testing, and **Kubernetes** for production resilience.

### Option A: Docker Compose (Local)
Best for quick start, demos, and development.

1.  **Build Images**:
    ```bash
    npm run docker:build
    ```
2.  **Start Stack**:
    ```bash
    npm run docker:up
    ```
3.  **Access Services**:
    *   Dashboard: `http://localhost:5173`
    *   API: `http://localhost:3000`
    *   Analytics: `http://localhost:8999`
    *   Monitor: `http://localhost:8080`

### Option B: Kubernetes (Production)
We provide standard manifests for a scalable deployment.

#### Prerequisites
*   A running K8s cluster (Minikube, EKS, GKE, AKS).
*   `kubectl` configured.
*   Nginx Ingress Controller installed.

#### Deployment Steps

1.  **Create Namespace**
    ```bash
    kubectl apply -f k8s/00-namespace.yaml
    ```

2.  **Deploy Services**
    Apply the manifests in order to ensure dependencies come up correctly.
    ```bash
    # Core Services
    kubectl apply -f k8s/10-api.yaml
    kubectl apply -f k8s/20-dashboard.yaml
    
    # Polyglot Microservices
    kubectl apply -f k8s/30-analytics.yaml
    kubectl apply -f k8s/40-monitor.yaml
    kubectl apply -f k8s/50-health.yaml
    kubectl apply -f k8s/60-notify.yaml
    ```

3.  **Configure Ingress**
    This exposes the Dashboard and API on your cluster's IP (or localhost).
    ```bash
    kubectl apply -f k8s/99-ingress.yaml
    ```

4.  **Verify Status**
    ```bash
    kubectl get pods -n cc-orch
    ```

#### Accessing the System
Since we configured a "Catch-All" ingress, you can access the system using your cluster's IP address or localhost.

*   **Minikube**: Run `minikube tunnel` and visit `http://localhost`.
*   **Docker Desktop**: Visit `http://localhost`.
*   **Cloud**: Visit the LoadBalancer IP provided by your cloud provider.