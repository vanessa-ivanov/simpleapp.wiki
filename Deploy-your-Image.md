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
that works for cmd or powershell  
### Creating new repository
1. Created new public repository and named it simpleapp-cd
2. Create directory named SimpleApp
3. Create deployment.yaml, ingress.yaml, kustomization.yaml, service.yaml inside the SimpleApp directory
#### deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: simpleapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: simpleapp
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
      containers:
      - name: simpleapp
        image: ghcr.io/vanessa-ivanov/simpleApp:latest
        ports:
            -containerPort: 8080
        resources:
          requests:
            memory: 300Mi
            cpu: 200m
          limits:
            memory: 600Mi
            cpu: 500m
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 60
          timeoutSeconds: 10
```  
In the deployment.yaml you specify how to deploy and manage a containerized application. It includes configuration details such as the container image, number of replicas, resource limits, environment variables, and other deployment-specific settings necessary for orchestrating the application on a Kubernetes cluster.
#### ingress.yaml
```
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: simpleapp-ingress
  namespace: cdc-simpleapp-dev
spec:
  endpointSelector:
    matchLabels:
      app.kubernetes.io/name: simpleapp
  ingress:
    - fromEntities:
        - ingress
```  
This ingress.yaml file defines a CiliumNetworkPolicy resource using the cilium.io/v2 API version. It specifies a network policy named simpleapp-ingress in the cdc-simpleapp-dev namespace. The policy allows inbound traffic (ingress) to endpoints (fromEndpoints) labeled with app.kubernetes.io/name: simpleapp, enabling communication only among endpoints within the same Kubernetes application (simpleapp).
#### httproute.yaml
```
apiVersion: gateway.networking.k8s.io/v1beta1
kind: HTTPRoute
metadata:
  name: simpleapp
  namespace: cdc-simpleapp-dev
spec:
  parentRefs:
  - name: gateway-cdc-dev-01
    namespace: gateway
  hostnames:
  - simpleapp.dev.at.cloud.inside
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: simpleapp
      port: 8080
```  
The httproute.yaml file is used in Kubernetes to define HTTP routing rules for services, specifying how HTTP traffic should be directed based on various conditions such as hostnames and paths. This configuration enables granular control over routing, allowing different requests to be routed to appropriate backends within the cluster.
#### service.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: simpleapp
spec:
  selector:
    app.kubernetes.io/name: simpleapp
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
```  
It defines a Kubernetes Service named simpleapp of v1 API version. It specifies that the service will route traffic to Pods with the label app.kubernetes.io/name: simpleapp. The service exposes port 8080 on the service's own cluster IP (port) and forwards that traffic to port 8080 on the Pods (targetPort), using the TCP protocol.

***
### Deploy your application without ArgoCD
#### apply deployment.yaml
```
kubectl apply -f deployment.yaml -n <your namespace>
kubectl get pods -n <your namespace>
```  
If your deployment.yaml is correct, then your application should have started running on a pod.
  
#### Create curl pod
If you want to test your application inside the cluster you should create a curl pod.
**definition.yaml**  
```
apiVersion: v1
kind: Pod
metadata:
  name: mycurlpod
  labels:
    app: curl
spec:
  containers:
  - name: mycurlcontainer
    image: curlimages/curl
    command: ["sh"]
    stdin: true
    tty: true
    resources:
      requests:
        memory: "128Mi"
        cpu: "50m"
      limits:
        memory: "256Mi"
        cpu: "100m"
```  
**Apply the definition.yaml file and service.yaml**  
```
kubectl apply -f definition.yaml -n <your namespace>
kubectl apply -f service.yaml -n <your namespace>
kubectl get pods -n <your namespace>
```  
Now you should have created a curl pod named mycurlpod.   
**Switch to the shell of the pod**  
```
kubectl exec -it mycurlpod -n <your namespace> -- sh
```
**Inside the shell**  
```
curl simpleapp:8080
```   
or    
```
curl 10.1.1.117:8080/hello
```  
if you receive "Hello World!~ $ " as an answer it is working.  
#### httproute   
**Apply httproute.yaml and ingress.yaml**  
```
kubectl apply -f httproute.yaml -n <your namespace>
kubectl apply -f service.yaml -n <your namespace>
```  
Now you should be able to access your application from the browser

***
### Deploy your application with ArgoCD
#### appsOfApps  
1. Inside your repository create a new directory and name it appsOfApps and in appsOfApps create a directory named dev
2. Inside dev create a new file called ApplicationSetDev.yaml
```
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cdc-simpleapp-dev-apps
  namespace: argocd
spec:
  syncPolicy:
    preserveResourcesOnDeletion: true
  generators:
    - matrix:
        generators:
          - list:
              elements:
                - environment: dev
                  cluster: cdc-dev-02
                  namespace: cdc-simpleapp-dev
          - git:
              repoURL: https://github.com/vanessa-ivanov/simpleapp-cd.git
              revision: main
              directories:
                - path: "apps/base/*"
  template:
    metadata:
      name: '{{path.basename}}-{{environment}}-{{cluster}}'
      labels:
        app.kubernetes.io/component: '{{path.basename}}'
        environment: '{{environment}}'
    spec:
      project: cdc-simpleapp
      source:
        repoURL: https://github.com/vanessa-ivanov/simpleapp-cd.git
        targetRevision: main
        path: 'apps/base/{{path.basename}}'
      destination:
        name: '{{cluster}}'
        namespace: '{{namespace}}'
      syncPolicy:
        automated: {}
```

***
## Find out more
**Kubernetes:** https://kubernetes.io/docs/concepts/overview/  
**ArgoCD:** https://argo-cd.readthedocs.io/en/stable/  






