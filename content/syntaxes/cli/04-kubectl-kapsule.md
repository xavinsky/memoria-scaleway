---
title: kubectl sur Kapsule
docs:
  Connect to a Kubernetes Kapsule cluster with kubectl: https://www.scaleway.com/en/docs/kubernetes/setup-lifecycle/connect-cluster-kubectl/
  Use Scaleway Load Balancer annotations: https://www.scaleway.com/en/docs/kubernetes/networking/using-load-balancer-annotations/
  CLI scw k8s: https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/k8s.md
---

```bash
scw k8s cluster list
scw k8s kubeconfig install CLUSTER_ID

kubectl get nodes -o wide
kubectl get pods -A
kubectl describe pod NOM
kubectl logs deploy/api -f --tail=100
kubectl rollout status deploy/api
kubectl rollout undo deploy/api
kubectl top pods
kubectl port-forward svc/api 8080:80
```

## Service exposé par un Load Balancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  annotations:
    service.beta.kubernetes.io/scw-loadbalancer-type: "LB-S"
spec:
  type: LoadBalancer
  selector: {app: api}
  ports:
    - port: 80
      targetPort: 8080
```

L'annotation `service.beta.kubernetes.io/scw-loadbalancer-private` rend le Load Balancer privé.

## Volume persistant

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: donnees
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: sbs-default
  resources:
    requests: {storage: 20Gi}
```

Vérifier les classes disponibles avec `kubectl get storageclass`.
