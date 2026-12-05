# Argo CD App of Apps — Hands-on Lab

A practical, beginner-friendly implementation of the **Argo CD App of Apps pattern** using Minikube, Kubernetes, GitHub, and Argo CD.

This project demonstrates how to use one parent Argo CD Application to manage multiple child Applications, with each child Application managing its own Kubernetes resources.

---

## 1. Project Overview

### Objective

Build an Argo CD App of Apps implementation with:

- One parent Application: `apps-staging`
- Two child Applications:
  - `my-app-foo`
  - `second-app-bar`
- Two Kubernetes namespaces:
  - `foo`
  - `bar`
- One Nginx Deployment in each namespace.

The parent Application monitors a GitHub directory containing child Application YAML files.

Each child Application monitors a different directory containing Kubernetes manifests.

### Technologies

- Windows PowerShell
- Kubernetes
- Minikube
- kubectl
- Argo CD
- Git
- GitHub
- YAML

### GitHub Repository

https://github.com/Rizwan-Ksa/argocd-app-of-apps-la

---

## 2. Architecture

The architecture looks like this:

```text
                         GitHub Repository
                                |
                                |
                     environments/staging/
                                |
                 +--------------+--------------+
                 |                             |
                apps/                       my-app/
                 |                             |
          +------+-------+                Namespace foo
          |              |                     |
      my-app.yaml   second-app.yaml        Nginx Deployment
          |
          |                             second-app/
          |                                  |
          |                             Namespace bar
          |                                  |
          |                             Nginx Deployment
          |
          |
       Argo CD
          |
          |
    Parent Application
      apps-staging
          |
          |
    +-----+----------------+
    |                      |
    |                      |
Child Application     Child Application
  my-app-foo           second-app-bar
    |                      |
    |                      |
Namespace foo          Namespace bar
    |                      |
Nginx Deployment       Nginx Deployment
```

### Application responsibilities

| Application | Git path | Responsibility |
|---|---|---|
| apps-staging | environments/staging/apps | Manages child Applications |
| my-app-foo | environments/staging/my-app | Manages namespace foo and Nginx |
| second-app-bar | environments/staging/second-app | Manages namespace bar and Nginx |

Important distinction:

All three Argo CD Application resources live in the `argocd` namespace.

The Kubernetes workloads are deployed into their respective namespaces, `foo` and `bar`.

---

## 3. Prerequisites

Make sure the following tools are installed:

- Git
- kubectl
- Minikube
- Docker
- Visual Studio Code

Verify installations:

```powershell
git --version
kubectl version --client
minikube version
docker --version
code --version
```

### Check Minikube

```powershell
minikube profile list
```

Check the active Kubernetes context:

```powershell
kubectl config current-context
```

Expected context:

```text
argocd
```

Check cluster connectivity:

```powershell
kubectl get nodes
```

---

## 4. Verify Argo CD Installation

Check the Argo CD namespace:

```powershell
kubectl get namespace argocd
```

Check Argo CD pods:

```powershell
kubectl get pods -n argocd
```

Check Argo CD services:

```powershell
kubectl get services -n argocd
```

Verify Argo CD Applications:

```powershell
kubectl get applications -n argocd
```

### Access Argo CD UI

Start port forwarding:

```powershell
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Keep this terminal open.

Open the browser:

```text
https://localhost:8080
```

A browser certificate warning can occur in a local development environment.

---

## 5. Create the Local Project Structure

Create the project directory:

```powershell
New-Item -ItemType Directory -Force C:\Data\devops\argocd\argocd-app-of-apps-lab
```

Move into the project directory:

```powershell
cd C:\Data\devops\argocd\argocd-app-of-apps-lab
```

Create the required directories:

```powershell
New-Item -ItemType Directory -Force .\environments\staging\apps
New-Item -ItemType Directory -Force .\environments\staging\my-app
New-Item -ItemType Directory -Force .\environments\staging\second-app
```

The final directory structure:

```text
argocd-app-of-apps-lab/
│
├── apps-staging.yaml
│
└── environments/
    └── staging/
        │
        ├── apps/
        │   ├── my-app.yaml
        │   └── second-app.yaml
        │
        ├── my-app/
        │   ├── 0-namespace.yaml
        │   └── 1-deployment.yaml
        │
        └── second-app/
            ├── 0-namespace.yaml
            └── 1-deployment.yaml
```

Note: Git does not track empty directories. The `apps` directory appeared in GitHub after the child Application YAML files were created.

---

## 6. Create the First Application's Kubernetes Manifests

The first application will deploy Nginx into namespace `foo`.

### 6.1 Create namespace manifest

Create the file:

```powershell
New-Item -ItemType File -Force .\environments\staging\my-app\0-namespace.yaml
```

Open it:

```powershell
code .\environments\staging\my-app\0-namespace.yaml
```

Add:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: foo
```

### 6.2 Create Deployment manifest

Create the file:

```powershell
New-Item -ItemType File -Force .\environments\staging\my-app\1-deployment.yaml
```

Open it:

```powershell
code .\environments\staging\my-app\1-deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: foo
  labels:
    app: nginx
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
          image: nginx:stable-alpine
          ports:
            - containerPort: 80
```

**Important:** We initially encountered `ImagePullBackOff` with the original example image. We replaced it with the official public image `nginx:stable-alpine`, which worked successfully.

---

## 7. Create the Second Application's Kubernetes Manifests

The second application will deploy Nginx into namespace `bar`.

### 7.1 Create namespace manifest

```powershell
New-Item -ItemType File -Force .\environments\staging\second-app\0-namespace.yaml
```

Open:

```powershell
code .\environments\staging\second-app\0-namespace.yaml
```

Add:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bar
```

### 7.2 Create Deployment manifest

```powershell
New-Item -ItemType File -Force .\environments\staging\second-app\1-deployment.yaml
```

Open:

```powershell
code .\environments\staging\second-app\1-deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: bar
  labels:
    app: nginx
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
          image: nginx:stable-alpine
          ports:
            - containerPort: 80
```

---

## 8. Initially Apply Kubernetes Manifests Manually

Before configuring Argo CD, we tested that both Kubernetes workloads could run.

Apply the first application's namespace:

```powershell
kubectl apply -f .\environments\staging\my-app\0-namespace.yaml
```

Apply its Deployment:

```powershell
kubectl apply -f .\environments\staging\my-app\1-deployment.yaml
```

Apply the second application's namespace:

```powershell
kubectl apply -f .\environments\staging\second-app\0-namespace.yaml
```

Apply its Deployment:

```powershell
kubectl apply -f .\environments\staging\second-app\1-deployment.yaml
```

### Verify namespaces

```powershell
kubectl get namespaces
```

### Verify Deployments

```powershell
kubectl get deployments -n foo
kubectl get deployments -n bar
```

### Verify Pods

```powershell
kubectl get pods -n foo
kubectl get pods -n bar
```

Expected workload:

```text
NAMESPACE   NAME     READY
foo         nginx    1/1
bar         nginx    1/1
```

Both Deployments use the same name, `nginx`, but they are separate resources because they belong to different namespaces.

---

## 9. Create the GitHub Repository

A new GitHub repository was created:

```text
https://github.com/Rizwan-Ksa/argocd-app-of-apps-la
```

Initialize Git from the project root:

```powershell
git init
```

Set the main branch:

```powershell
git branch -M main
```

Check Git status:

```powershell
git status
```

Add the Kubernetes manifests:

```powershell
git add .\environments
```

Create the initial commit:

```powershell
git commit -m "Add staging Kubernetes manifests"
```

If Git asks for your identity, configure it:

```powershell
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
```

Add the GitHub remote:

```powershell
git remote add origin https://github.com/Rizwan-Ksa/argocd-app-of-apps-la.git
```

Verify the remote:

```powershell
git remote -v
```

Push the initial manifests:

```powershell
git push -u origin main
```

---

## 10. Create the First Child Argo CD Application

The first child Application will monitor:

```text
environments/staging/my-app
```

Create the file:

```powershell
New-Item -ItemType File -Force .\environments\staging\apps\my-app.yaml
```

Open:

```powershell
code .\environments\staging\apps\my-app.yaml
```

Add:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: my-app-foo
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io

spec:
  project: default

  source:
    repoURL: https://github.com/Rizwan-Ksa/argocd-app-of-apps-la.git
    targetRevision: HEAD
    path: environments/staging/my-app

  destination:
    server: https://kubernetes.default.svc

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - Validate=true
      - CreateNamespace=false
      - PrunePropagationPolicy=foreground
      - PruneLast=true
```

### Important fields

| Field | Purpose |
|---|---|
| `kind: Application` | Defines an Argo CD Application |
| `metadata.name` | Application name |
| `metadata.namespace` | Namespace containing the Application resource |
| `project` | Argo CD AppProject |
| `repoURL` | GitHub repository |
| `targetRevision` | Git revision to monitor |
| `path` | Directory containing Kubernetes manifests |
| `destination.server` | Target Kubernetes cluster |
| `prune` | Remove resources removed from Git |
| `selfHeal` | Reconcile manual cluster changes |
| `allowEmpty` | Prevent automatic acceptance of an empty resource set |
| `CreateNamespace=false` | Do not automatically create the destination namespace using this sync option |

The namespace is explicitly defined in the Git folder through `0-namespace.yaml`.

---

## 11. Create the Second Child Argo CD Application

Create:

```powershell
New-Item -ItemType File -Force .\environments\staging\apps\second-app.yaml
```

Open:

```powershell
code .\environments\staging\apps\second-app.yaml
```

Add:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: second-app-bar
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io

spec:
  project: default

  source:
    repoURL: https://github.com/Rizwan-Ksa/argocd-app-of-apps-la.git
    targetRevision: HEAD
    path: environments/staging/second-app

  destination:
    server: https://kubernetes.default.svc

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - Validate=true
      - CreateNamespace=false
      - PrunePropagationPolicy=foreground
      - PruneLast=true
```

The important differences are:

```yaml
metadata:
  name: second-app-bar
```

And:

```yaml
path: environments/staging/second-app
```

---

## 12. Push Child Application Definitions to GitHub

Stage the child Application YAML files:

```powershell
git add .\environments\staging\apps\
```

Check:

```powershell
git status
```

Commit:

```powershell
git commit -m "Add staging child Argo CD applications"
```

Push:

```powershell
git push
```

Verify that GitHub contains:

```text
environments/
└── staging/
    ├── apps/
    │   ├── my-app.yaml
    │   └── second-app.yaml
    ├── my-app/
    │   ├── 0-namespace.yaml
    │   └── 1-deployment.yaml
    └── second-app/
        ├── 0-namespace.yaml
        └── 1-deployment.yaml
```

---

## 13. Create the Parent Application

This is the most important part of the App of Apps pattern.

The parent Application monitors:

```text
environments/staging/apps
```

This directory contains the two child Application definitions.

Create the parent manifest in the project root:

```powershell
New-Item -ItemType File -Force .\apps-staging.yaml
```

Open:

```powershell
code .\apps-staging.yaml
```

Add:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: apps-staging
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io

spec:
  project: default

  source:
    repoURL: https://github.com/Rizwan-Ksa/argocd-app-of-apps-la.git
    targetRevision: HEAD
    path: environments/staging/apps

  destination:
    server: https://kubernetes.default.svc

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - Validate=true
      - CreateNamespace=false
      - PrunePropagationPolicy=foreground
      - PruneLast=true
```

### Why is the parent path different?

The parent uses:

```yaml
path: environments/staging/apps
```

The child Applications use:

```yaml
path: environments/staging/my-app
```

And:

```yaml
path: environments/staging/second-app
```

This creates the hierarchy:

```text
Parent Application
       |
       |
environments/staging/apps
       |
       |
   Child YAML files
       |
       |
  +----+----+
  |         |
 my-app   second-app
  |         |
  |         |
 foo       bar
```

---

## 14. Apply the Parent Application

Only the parent Application is created manually.

Run:

```powershell
kubectl apply -f .\apps-staging.yaml
```

Expected output:

```text
application.argoproj.io/apps-staging created
```

Do not manually apply the two child Application YAML files.

The parent Application will discover and create them.

---

## 15. Verify Argo CD Applications

Run:

```powershell
kubectl get applications -n argocd
```

Expected Application names:

```text
apps-staging
my-app-foo
second-app-bar
```

Application statuses should eventually settle to:

```text
SYNC STATUS: Synced
HEALTH STATUS: Healthy
```

Status transitions can take some time.

### Inspect the parent Application

```powershell
kubectl describe application apps-staging -n argocd
```

### Inspect the first child

```powershell
kubectl describe application my-app-foo -n argocd
```

### Inspect the second child

```powershell
kubectl describe application second-app-bar -n argocd
```

---

## 16. Verify Kubernetes Workloads

Check namespaces:

```powershell
kubectl get namespaces
```

Check Deployments:

```powershell
kubectl get deployments -n foo
kubectl get deployments -n bar
```

Check Pods:

```powershell
kubectl get pods -n foo
kubectl get pods -n bar
```

Check all resources in the first namespace:

```powershell
kubectl get all -n foo
```

Check all resources in the second namespace:

```powershell
kubectl get all -n bar
```

---

## 17. Explore Argo CD UI

Start port forwarding if it is not already running:

```powershell
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

Find the parent Application:

```text
apps-staging
```

Its resource tree should contain:

```text
apps-staging
│
├── my-app-foo
│
└── second-app-bar
```

Open `my-app-foo`:

```text
my-app-foo
│
├── Namespace: foo
│
└── Deployment: nginx
    └── ReplicaSet
        └── Pod
```

Open `second-app-bar`:

```text
second-app-bar
│
├── Namespace: bar
│
└── Deployment: nginx
    └── ReplicaSet
        └── Pod
```

---

## 18. GitOps Mental Model

The complete reconciliation flow:

```text
Developer changes YAML
          |
          v
       GitHub
          |
          v
   Parent Application
          |
          v
 Reads staging/apps/
          |
          v
 Discovers child Application YAMLs
          |
          v
   Child Applications
          |
          v
 Reads their own Git directories
          |
          v
    Kubernetes API
          |
          v
 Deployments / Namespaces
          |
          v
       ReplicaSets
          |
          v
         Pods
```

### Important concepts

**Git is the desired state**

GitHub stores the manifests that describe what should exist.

**Argo CD continuously reconciles**

Argo CD compares the desired state in Git with the live state in Kubernetes.

**Automated sync**

With automated sync enabled, Argo CD applies detected changes without requiring manual synchronization.

**Self-heal**

If someone manually changes a managed resource in Kubernetes, Argo CD can correct it to match Git.

**Prune**

If a managed resource is removed from Git, Argo CD can remove it from Kubernetes.

**Parent and child Applications**

The parent manages child Application resources. The children manage the actual application workloads.

---

## 19. Cleanup — Delete the Lab Safely

The cleanup process uses cascading deletion.

Important: This deletes the lab's child Applications and the resources they manage, including namespaces `foo` and `bar`.

It does not uninstall Argo CD or delete Minikube.

### Step 1 — Verify Kubernetes context

```powershell
kubectl config current-context
```

Expected:

```text
argocd
```

### Step 2 — Delete the parent Application

```powershell
kubectl delete application apps-staging -n argocd
```

The parent has the finalizer:

```yaml
finalizers:
  - resources-finalizer.argocd.argoproj.io
```

This enables cascading deletion of its managed child Applications.

Each child also has a resource finalizer, allowing its managed Kubernetes resources to be deleted.

### Step 3 — Verify Application cleanup

```powershell
kubectl get applications -n argocd
```

The following three lab Applications should be gone:

```text
apps-staging
my-app-foo
second-app-bar
```

### Step 4 — Verify namespaces

```powershell
kubectl get namespace foo
kubectl get namespace bar
```

Expected: Kubernetes reports that the namespaces are not found.

### Step 5 — Verify Deployments

```powershell
kubectl get deployments -n foo
kubectl get deployments -n bar
```

### Step 6 — Verify Pods

```powershell
kubectl get pods -n foo
kubectl get pods -n bar
```

### Step 7 — Remove local project files (optional)

First move to the parent directory:

```powershell
cd C:\Data\devops\argocd
```

Check the exact directory name:

```powershell
Get-ChildItem
```

If the lab folder is named `argocd-app-of-apps-lab`, remove it:

```powershell
Remove-Item -Recurse -Force .\argocd-app-of-apps-lab
```

This removes the local files only.

### Step 8 — GitHub repository

The GitHub repository can be kept for future experiments:

https://github.com/Rizwan-Ksa/argocd-app-of-apps-la

Deleting the local folder does not delete the GitHub repository.

---

## 20. Troubleshooting Notes

### ImagePullBackOff

Check Pods:

```powershell
kubectl get pods -n foo
kubectl describe pod POD_NAME -n foo
```

The original example image could not be pulled successfully in our environment.

We replaced it with:

```yaml
image: nginx:stable-alpine
```

### Check Argo CD Application status

```powershell
kubectl get applications -n argocd
```

Inspect events and conditions:

```powershell
kubectl describe application apps-staging -n argocd
```

### Check Argo CD pods

```powershell
kubectl get pods -n argocd
```

### Check Git remote

```powershell
git remote -v
```

### Check Git status

```powershell
git status
```

### Check current Kubernetes context

```powershell
kubectl config current-context
```

---

## 21. Important Commands — Quick Reference

| Purpose | Command |
|---|---|
| Current context | `kubectl config current-context` |
| Cluster nodes | `kubectl get nodes` |
| Argo CD pods | `kubectl get pods -n argocd` |
| Applications | `kubectl get applications -n argocd` |
| Apply parent | `kubectl apply -f .\apps-staging.yaml` |
| Delete parent | `kubectl delete application apps-staging -n argocd` |
| Get namespaces | `kubectl get namespaces` |
| Get Deployments | `kubectl get deployments -n foo` |
| Get Pods | `kubectl get pods -n foo` |
| Port forwarding | `kubectl port-forward svc/argocd-server -n argocd 8080:443` |
| Git status | `git status` |
| Git commit | `git commit -m "message"` |
| Git push | `git push` |
| Git remote | `git remote -v` |

---

## 22. What We Learned

By completing this practical implementation, we learned:

1. How Kubernetes Namespaces isolate resources.
2. How Deployments manage ReplicaSets and Pods.
3. How Argo CD Applications connect Git repositories to Kubernetes.
4. How to configure Git repositories and source paths.
5. How child Applications can be managed by a parent Application.
6. How the App of Apps pattern creates an Application hierarchy.
7. How automated sync, self-heal, and prune work.
8. How GitOps reconciliation connects GitHub changes to Kubernetes.
9. How Argo CD finalizers enable cascading deletion.
10. How to inspect and troubleshoot Argo CD resources.

**Final mental model:**

The parent Application manages the child Applications. Each child Application manages its own Kubernetes resources. GitHub remains the source of truth for the desired state.

---

**End of Lab — Argo CD App of Apps**
