# Deploy your Image in a Kubernetes cluster using ArgoCD  
## Kubernetes
##### Why use Kubernetes?  
Kubernetes provides framework to run distributed systems resiliently.  
* It takes care of scaling and failover and provides deployment patterns.
* load balancing
* Restarts, replaces or kills container depending on what is needed. If a containers do not work properly Kubernetes does not advertise them to clients until they work again.
* Batch execution; replaces containers that fail
##### Kubernetes Components
When you deploy Kubernetes, you get a cluster  
**cluster:**  
* node(s): worker machine that runs containerized applications
* pods: set of running containers
* control plane: container orchestration layer; deploy and manage lifecycle of containers; manages nodes and pods
##### What are the benefits of container deployment
* agil application creation/ deployment
* Observability
* runs on a laptop the same way it runs on the cloud

***
## ArgoCD
ArgoCD is a declarative, GitOps continuous delivery tool for Kubernetes applications. It automates deployment updates by syncing changes from a Git repository to Kubernetes clusters, ensuring application configurations are consistent and up-to-date.

***
## Let's get started
### setup kubectl
**download:**  
curl.exe -LO "https://dl.k8s.io/release/v1.30.0/bin/windows/amd64/kubectl.exe"  
curl.exe -LO "https://dl.k8s.io/v1.30.0/bin/windows/amd64/kubectl.exe.sha256"  
**in Powershell or cmd:**
```
CertUtil -hashfile kubectl.exe SHA256  
type kubectl.exe.sha256  
$(Get-FileHash -Algorithm SHA256 .\kubectl.exe).Hash -eq $(Get-Content .\kubectl.exe.sha256)  
$env:PATH  
cp .\kubectl.exe C:\Users\$USERS\AppData\Local\Microsoft\WindowsApps\  
$env:KUBECONFIG = "C:\Users\PATH\TO\Kubeconfig\kube-config-clusternameabc.yml"  
ls env:KUBECONFIG  
kubectl get pods  
```
### Create namespace  
check if you can access it:
```
set KUBECONFIG=cdc-simpleapp-dev-nsadmin.kubeconfig
kubectl get pods -n cdc-simpleapp-dev
```
that works for cmd
### Creating new repository
1. Created new public repository and named it simpleapp-cd
2. Create directory named SimpleApp
3. Create deployment.yaml, ingress.yaml, kustomization.yaml, service.yaml inside the SimpleApp directory


