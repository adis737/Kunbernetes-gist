# Kunbernetes-gist

kubectl commands: https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands

Imp Topics:
1. ETCD Backup & Restore
2. Cluster Upgrade
3. Working with PV and PVC
4. Network Policies
5. Ingress
6. Jsonpath & Custom columns
7. Monitoring/Logging Pods and nodes
8. VIM & Nano
9. Service Accounts, Role and Role Bindings

Environment killer Coda: https://killercoda.com/killer-shell-cka/scenario/playground

# 📖 CKA Docs Navigation Cheat Map

Use this as a quick guide during the CKA exam to know **where in the Kubernetes docs** to find each task.

---

## 1. Update Deployment Image
- **Docs Path:**
  - [Deployment → Updating a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
  - [kubectl CLI Reference → kubectl set image](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#set)
- **Keyword:** `update deployment image`
- **Example Commands:**
  ```bash
  kubectl create deployment nginx-deploy --image=nginx:1.19 --replicas=3
  kubectl set image deployment/nginx-deploy nginx=nginx:1.21
  kubectl rollout status deployment/nginx-deploy
  kubectl rollout undo deployment/nginx-deploy

---

## 2. Create ConfigMap
- **Docs Path:**
  - [ConfigMap Concepts](https://kubernetes.io/docs/concepts/configuration/configmap/)
- **Keyword:** `configmap`
- **Example Commands:**
  ```bash
  kubectl create configmap app-config --from-literal=APP_MODE=production
  kubectl get configmap app-config -o yaml


---

## 3. Create Secret
- **Docs Path:**
  - [Secrets Concepts](https://kubernetes.io/docs/concepts/configuration/secret/)
- **Keyword:** `secret`
- **Example Commands:**
  ```bash
  kubectl create secret generic db-secret --from-literal=DB_PASS=mydbpass
  kubectl get secret db-secret -o yaml


---

## 4. Expose Pod/Deployment as Service
- **Docs Path:**
  - [Service Concepts](https://kubernetes.io/docs/concepts/services-networking/service/)
  - [kubectl expose Reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#expose)
- **Keyword:** `expose pod service`
- **Example Commands:**
  ```bash
  kubectl run httpd-pod --image=httpd:2.4 --port=80
  kubectl expose pod httpd-pod --name=httpd-svc --port=8080 --target-port=80
  kubectl get svc httpd-svc


---

## 5. Context / Namespace Switching
- **Docs Path:**
  - [Organizing Cluster Access Using kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- **Keyword:** `kubectl config use-context`, `namespace`
- **Example Commands:**
  ```bash
  kubectl create namespace team-a
  kubectl config set-context --current --namespace=team-a
  kubectl config view --minify | grep namespace:

  
---

## 6. Node Scheduling with Labels
- **Docs Path:**
  - [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- **Keyword:** `nodeselector`
- **Example Commands:**
  ```bash
  kubectl label node <NODE_NAME> disk=ssd
  kubectl run node-pod --image=nginx --overrides='
  {
  "apiVersion": "v1",
  "spec": { "nodeSelector": { "disk": "ssd" } }
  }'


---

## 7. Taints and Tolerations
- **Docs Path:**
  - [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- **Keyword:** `taint toleration`
- **Example Commands:**
  ```bash
  kubectl taint nodes <NODE_NAME> env=prod:NoSchedule
  kubectl run toleration-pod --image=nginx --overrides='
  {
    "spec": {
      "tolerations": [{
        "key": "env",
        "operator": "Equal",
        "value": "prod",
        "effect": "NoSchedule"
      }]
    }
  }'


---

## 8. Resource Limits
- **Docs Path:**
  - [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- **Keyword:** `resources limits`
- **Example Commands:**
  ```bash
  kubectl run res-pod --image=nginx --requests='cpu=200m,memory=128Mi' --limits='cpu=500m,memory=256Mi'


---

## 9. NetworkPolicy
- **Docs Path:**
  - [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- **Keyword:** `networkpolicy`
- **Example Manifests:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: team-a
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 6379

```

---

## 10. Persistent Volumes / Claims
- **Docs Path:**
  - [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- **Keyword:** `persistentvolume`, `pvc`
- **Example Manifests:**
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-test
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/tmp/data"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-test
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

---

## 11. Troubleshooting Pods
- **Docs Path:**
  - [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/)
- **Keyword:** `troubleshoot pod`
- **Example Commands:**
  ```bash
  kubectl describe pod broken-pod
  kubectl logs broken-pod
  kubectl exec -it broken-pod -- /bin/sh


---

