# Banking Platform on Kubernetes
## Deploying, Debugging, and Securing a Real Multi-Tier Application

This project demonstrates a complete Kubernetes deployment of a small banking platform built to simulate a production-style environment.

The platform includes:

- **Banking API** running as a Deployment with multiple replicas
- **Banking Dashboard** for the web interface
- **PostgreSQL** running as a StatefulSet with persistent storage
- **Ingress** for external routing
- **NetworkPolicies** to restrict traffic between components
- **ServiceAccount** for workload identity

This project was not only about applying YAML manifests. It was also a hands-on troubleshooting experience that involved debugging real Kubernetes deployment issues, fixing storage and scheduling conflicts, and validating secure communication between services.

---

## 📌 Project Goal

The goal of this project was to deploy a complete banking application on Kubernetes while understanding how real infrastructure issues appear and how to solve them step by step.

This included:

- deploying both stateless and stateful workloads
- connecting the application layer to the database layer
- exposing services using Ingress
- applying traffic isolation with NetworkPolicies
- troubleshooting scheduling, storage, and configuration issues

---

## 🏗️ Architecture

The platform is composed of three main layers:

### 1. Database Layer
- PostgreSQL deployed as a **StatefulSet**
- Headless Service for stable DNS
- Persistent storage attached using PVCs

### 2. Application Layer
- Banking API deployed as a **Deployment**
- 2 replicas for availability
- Connected internally to PostgreSQL
- Health checks enabled using startup, readiness, and liveness probes

### 3. Presentation Layer
- Banking Dashboard deployed as a **Deployment**
- Exposed through Kubernetes Ingress
- Communicates internally with the API

---

## ⚙️ Kubernetes Components Used

- Namespace
- ConfigMap
- Secret
- Deployment
- StatefulSet
- Headless Service
- ClusterIP Services
- Ingress
- ServiceAccount
- NetworkPolicy
- PersistentVolumeClaim
- Startup / Readiness / Liveness Probes

---

## 📂 Project Structure

```bash
.
├── k8s/
│   ├── 01-configmap.yaml
│   ├── 02-secret.yaml
│   ├── 03-postgres-statefulset.yaml
│   ├── 04-api-deployment.yaml
│   ├── 05-dashboard-deployment.yaml
│   ├── 06-services.yaml
│   ├── 07-ingress.yaml
│   ├── 08-hpa-vpa.yaml
│   ├── 09-rbac.yaml
│   └── 10-networkpolicy.yaml
└── screenshots/
    ├── 01-pods-running.png
    ├── 02-statefulset-ready.png
    ├── 03-deployments-status.png
    ├── 04-services.png
    ├── 05-ingress.png
    ├── 06-network-policies.png
    ├── 07-api-health-check.png
    └── 08-curl.png
```

> Place all project screenshots inside a folder named **`screenshots`** next to the `k8s` folder.

---

## ✅ What Was Successfully Deployed

### PostgreSQL StatefulSet
- `postgres-db-0` running
- `postgres-db-1` running
- persistent storage attached successfully

### Banking API Deployment
- 2 API pods running successfully
- probes configured and working
- connected to PostgreSQL

### Banking Dashboard Deployment
- dashboard pod running successfully
- internal communication with the API configured

### Network Policies
- default deny model applied
- only required communication paths were allowed

---

## 🐞 Real Issues Faced During Deployment

This project involved several real Kubernetes issues that had to be investigated and fixed.

### 1. ServiceAccount Not Found

The API Deployment failed to create pods because the referenced ServiceAccount did not exist.

#### Error
```bash
Error creating: pods "..." is forbidden: error looking up service account banking/banking-api-sa: serviceaccount "banking-api-sa" not found
```

#### Fix
```bash
kubectl create serviceaccount banking-api-sa -n banking
```

This allowed the ReplicaSet to start creating API pods successfully.

---

### 2. App & DB Configuration Drift

At one stage, the API was configured to point directly to a specific PostgreSQL pod instead of using the database service abstraction.

#### Problematic configuration
```yaml
DB_HOST: postgres-db-0.postgres-db.banking.svc.cluster.local
```

This introduced **app & db configuration drift** because the application became tightly coupled to one specific database pod.

#### Better approach
```yaml
DB_HOST: postgres-db
```

Using the service name is more stable, cleaner, and better aligned with Kubernetes service discovery.

---

### 3. PVC / PV Old and New Mount Conflict

One of the main database issues came from old PVC/PV bindings after changing scheduling rules.

#### Symptoms
- PostgreSQL pod remained in `Pending`
- scheduler errors related to PVC binding and PV node affinity

#### Example errors
```bash
pod has unbound immediate PersistentVolumeClaims
```

```bash
node(s) didn't match PersistentVolume's node affinity
```

#### Root cause
The old PVC was already bound before the final node affinity and taint strategy was aligned. That created a mismatch between:

- where the volume was mounted
- and where the PostgreSQL pod was allowed to run

This caused a **PVC and PV old/new mount conflict**.

#### Fix
```bash
kubectl delete statefulset postgres-db -n banking
kubectl delete pvc --all -n banking
kubectl apply -f 03-postgres-statefulset.yaml
```

After recreating the StatefulSet and PVCs with the corrected scheduling setup, PostgreSQL started successfully.

---

### 4. Node Affinity and Scheduling Issue

The PostgreSQL StatefulSet included node affinity rules that required nodes labeled with:

```yaml
type=high-memory
```

It also used tolerations for dedicated database nodes.

#### Problem
No nodes initially matched the required labels and taints strategy.

#### Fix
```bash
kubectl label node minikube-m02 type=high-memory
kubectl label node minikube-m03 type=high-memory

kubectl taint node minikube-m02 database-only=true:NoSchedule
kubectl taint node minikube-m03 database-only=true:NoSchedule
```

After that, PostgreSQL scheduling worked correctly.

---

### 5. NetworkPolicy Traffic Validation

After applying the network policies, internal traffic behavior changed as expected.

#### Observed behavior
- API became reachable from the allowed test pod
- Dashboard traffic was blocked from unauthorized pods
- communication became restricted according to the defined rules

This confirmed that the default deny model and the allow-rules were functioning correctly.

---

## 🔐 Security Implemented

The following NetworkPolicies were applied:

- `default-deny-all`
- `allow-dns-egress`
- `allow-ingress-to-dashboard`
- `allow-ingress-to-api`
- `allow-dashboard-to-api`
- `allow-api-to-postgres`
- `allow-dashboard-egress-to-api`
- `allow-api-egress-to-postgres`
- `allow-test-to-api`
- `allow-test-egress-to-api`

This created a controlled communication model where only the required traffic paths were allowed.

---

## 🧪 Validation and Testing

### Check running pods
```bash
kubectl get pods -n banking
```

### Check PostgreSQL StatefulSet
```bash
kubectl get statefulset -n banking
```

### Check deployments
```bash
kubectl get deployment -n banking
```

### Check services
```bash
kubectl get svc -n banking
```

### Check ingress
```bash
kubectl get ingress -n banking
kubectl describe ingress banking-ingress -n banking
```

### Check network policies
```bash
kubectl get netpol -n banking
```

### Test API health endpoint
Using port-forward:
```bash
kubectl port-forward svc/banking-api-service 3000:3000 -n banking
curl http://localhost:3000/health
```

Or from a test pod:
```bash
kubectl run test --rm -it --image=busybox --restart=Never -n banking --labels="role=test" -- sh
wget -qO- http://banking-api-service:3000/health
```

---

# 📸 Screenshots

Below are the key outputs and validations from the Kubernetes deployment:

---

## 📦 1. Running Pods
Shows all application and database pods running successfully inside the `banking` namespace.

![Pods](screenshots/01-pods-running.png)

---

## 🗄️ 2. PostgreSQL StatefulSet
Confirms that the PostgreSQL StatefulSet is fully running with all replicas ready.

![StatefulSet](screenshots/02-statefulset-ready.png)

---

## ⚙️ 3. Deployments Status
Displays the status of the API and Dashboard deployments with all replicas available.

![Deployments](screenshots/03-deployments-status.png)

---

## 🌐 4. Services
Shows all internal ClusterIP services used for communication between components.

![Services](screenshots/04-services.png)

---

## 🚪 5. Ingress Configuration
Illustrates how external traffic is routed:
- `/` → Dashboard
- `/api` → Banking API

![Ingress](screenshots/05-ingress.png)

---

## 🔐 6. Network Policies
Displays all applied NetworkPolicies enforcing secure communication between components.

![Network Policies](screenshots/06-network-policies.png)

---

## ❤️ 7. API Health Check
Verifies that the Banking API is running and responding correctly.

![API Health](screenshots/07-api-health-check.png)

---

## 🧪 8. Internal API Test (curl / wget)
Demonstrates successful internal communication within the cluster using a test pod.

![Internal Test](screenshots/08-curl.png)


## 🚀 Key Takeaways

This project helped reinforce important Kubernetes concepts:

- deploying stateful and stateless workloads together
- debugging storage and scheduling problems
- understanding PVC/PV binding behavior with StatefulSets
- identifying and fixing app & db configuration drift
- solving old/new persistent mount conflicts
- using labels, taints, tolerations, and affinity correctly
- validating secure communication paths with NetworkPolicies
- troubleshooting real deployment failures instead of only applying manifests

---

## ✅ Final Result

By the end of this project, the banking platform was running successfully with:

- **2 API pods**
- **1 dashboard pod**
- **2 PostgreSQL pods**
- **persistent storage**
- **internal service communication**
- **traffic isolation with NetworkPolicies**

This made the project a strong hands-on exercise in Kubernetes deployment, debugging, and workload security.

---

## 👩‍💻 Author

**Rana Elmazeny**
