
# Flask + MongoDB Deployment on Kubernetes (Minikube)

## Project Overview

This project demonstrates deploying a **Python Flask application** that interacts with a **MongoDB database** on a **Kubernetes cluster using Minikube**.
The setup focuses on **real-world Kubernetes concepts** such as:

* Containerization using Docker
* Persistent storage using PV and PVC
* Secure MongoDB access using authentication
* Internal DNS-based service discovery
* Horizontal Pod Autoscaling (HPA)
* Resource requests and limits for stability

The project was implemented and debugged incrementally, facing and resolving multiple real deployment issues, ensuring a strong understanding of Kubernetes internals rather than a copy-paste setup.

---

## 1. Dockerfile for the Flask Application

### Dockerfile Used

```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Explanation (VERY IMPORTANT)

* **Base Image (`python:3.10-slim`)**
  I chose a slim Python image to reduce image size and startup time. A full Python image would unnecessarily increase size.

* **WORKDIR `/app`**
  Keeps all application files organized and avoids path issues.

* **COPY requirements.txt first**
  This enables Docker layer caching. If application code changes but dependencies don’t, Docker doesn’t reinstall packages.

* **Expose port 5000**
  Flask runs on port 5000, and Kubernetes services later route traffic to this port.

* **CMD instead of RUN**
  `CMD` ensures the Flask app starts when the container starts, which is Kubernetes-friendly.

---

## 2. Building and Pushing the Docker Image

### Step 1: Why `eval $(minikube docker-env)` Was Required

Initially, I faced **`ErrImagePull` and `ImagePullBackOff`** errors.

**Root cause:**
Kubernetes (Minikube) was trying to pull the image from Docker Hub, but the image was built locally on the host machine.

### Solution Applied

```bash
eval $(minikube docker-env)
```

This command switches Docker to **Minikube’s internal Docker daemon**, so Kubernetes can directly access locally built images.

---

### Step 2: Building the Image

```bash
docker build -t flask-mongo-app .
```

* The image is now available **inside Minikube**
* No external registry required for local development

### Alternative Considered

* **Docker Hub / ECR / GCR**
* Rejected because the assignment uses **local Minikube**, and pushing externally adds unnecessary overhead

---

## 3. Kubernetes YAML Files (All Resources)

### 3.1 MongoDB Persistent Storage

#### Why Persistent Volume (PV) and PVC Were Used

MongoDB stores data on disk.
If pods restart and no persistent volume is used, **data loss occurs**.

### Persistent Volume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongo-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/mongo
```

### Persistent Volume Claim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### Why `hostPath`?

* Minikube is a **single-node cluster**
* `hostPath` is acceptable for local development
* In production, this would be replaced by cloud storage (EBS, NFS, etc.)

---

### 3.2 MongoDB StatefulSet (Authentication Enabled)

### Why StatefulSet Instead of Deployment?

* MongoDB requires **stable identity**
* Persistent storage is tied to pod identity
* StatefulSet ensures predictable pod naming and storage attachment

```yaml
env:
- name: MONGO_INITDB_ROOT_USERNAME
  value: admin
- name: MONGO_INITDB_ROOT_PASSWORD
  value: admin123
```

### Authentication Benefits

* Prevents unauthorized database access
* Flask connects using credentials
* Aligns with real-world security practices

---

### 3.3 MongoDB Service (Internal Only)

```yaml
clusterIP: None
```

* Makes MongoDB **headless**
* Only accessible inside the cluster
* Prevents accidental external exposure

---

### 3.4 Flask Deployment

* **2 replicas** as required
* Environment variable for MongoDB URI
* Resource requests and limits applied

```yaml
replicas: 2
```

### Why Environment Variables?

* Keeps secrets/config separate from code
* Easier to update without rebuilding image

---

### 3.5 Flask Service (NodePort)

```yaml
type: NodePort
```

### Why NodePort?

* Simple access from local machine
* Suitable for Minikube
* In production, Ingress or LoadBalancer would be used

---

### 3.6 Horizontal Pod Autoscaler (HPA)

```yaml
averageUtilization: 70
minReplicas: 2
maxReplicas: 5
```

### Why CPU-based Autoscaling?

* Simple and effective metric
* Metrics-server support available in Minikube
* Meets assignment requirement exactly

---

## 4. README: Step-by-Step Deployment Process

```bash
minikube start
minikube addons enable metrics-server

kubectl apply -f mongodb-pv.yaml
kubectl apply -f mongodb-pvc.yaml
kubectl apply -f mongodb-statefulset.yaml
kubectl apply -f mongodb-service.yaml

kubectl apply -f flask-deployment.yaml
kubectl apply -f flask-service.yaml
kubectl apply -f flask-hpa.yaml
```

Access application:

```bash
curl http://<minikube-ip>:<node-port>/
```

---

## 5. DNS Resolution in Kubernetes (DETAILED)

### How DNS Actually Works

Kubernetes runs **CoreDNS**, which automatically creates DNS entries for every Service.

Example:

```text
mongodb-service.default.svc.cluster.local
```

### How Flask Uses It

```text
mongodb://admin:admin123@mongodb-service:27017/
```

* No IP address is hardcoded
* If MongoDB pod restarts, DNS still works
* Enables **loose coupling and scalability**

### Why This Matters

* IP-based communication would break on pod restart
* DNS-based services are the Kubernetes standard

---

## 6. Resource Requests and Limits (DEEP EXPLANATION)

### Requests

* Minimum guaranteed resources
* Used by scheduler to place pods

### Limits

* Hard cap on resource usage
* Prevents one pod from crashing the node

### Values Used

```yaml
requests:
  cpu: "0.2"
  memory: "250Mi"
limits:
  cpu: "0.5"
  memory: "500Mi"
```

### Why These Values?

* Enough for Flask and MongoDB to run smoothly
* Prevents overconsumption
* Required for HPA to function correctly

---

## 7. Design Choices & Alternatives (VERY IMPORTANT)

### Why Minikube?

* Lightweight
* Perfect for local Kubernetes testing
* Easy debugging

### Why Not Docker Compose?

* Does not support autoscaling
* No native DNS/service abstraction
* Kubernetes concepts not covered

### Why Not Ingress?

* Overkill for local assignment
* NodePort is simpler and clearer

---

## 8. Testing Scenarios (COOKIE POINT ⭐)

### 8.1 Database Interaction Testing

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"name":"Shreya"}' http://<minikube-ip>:<node-port>/data
```

✔ Data inserted
✔ Retrieved successfully
✔ Data persisted after pod restart

---

### 8.2 Autoscaling Testing (REAL TESTING)

Inside Flask pod:

```bash
apt update
apt install -y stress
stress --cpu 1 --timeout 60
```

Monitor:

```bash
kubectl get hpa -w
kubectl get pods -w
```

### Result

* CPU crossed 70%
* Pods scaled from 2 → 3
* After load stopped, scaled back down

---

### Problems Faced & How They Were Solved

| Problem                 | Resolution                     |
| ----------------------- | ------------------------------ |
| ErrImagePull            | Built image inside Minikube    |
| HPA showing `<unknown>` | Enabled metrics-server         |
| Service unreachable     | Correct NodePort + Minikube IP |
| MongoDB auth failure    | Fixed URI + credentials        |

---




