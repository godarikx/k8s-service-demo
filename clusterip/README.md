# ClusterIP Service Demo

This subproject demonstrates the **ClusterIP** service type in Kubernetes.

![ClusterIP Service](image.png)

## What is ClusterIP?

ClusterIP is the default service type in Kubernetes. The service is only accessible inside the cluster via an internal IP address. It's the most common service type for internal communication between pods.

## Installation

```bash
helm install clusterip-demo ./clusterip
```

## Verification

```bash
# Check pods
kubectl get pods -l app.kubernetes.io/name=clusterip-service

# Check service
kubectl get svc clusterip-demo-clusterip-service

# Get service IP address
kubectl get svc clusterip-demo-clusterip-service -o jsonpath='{.spec.clusterIP}'
```

## Testing

### Method 1: Create a temporary test pod

```bash
kubectl run test-pod --image=curlimages/curl -it --rm --restart=Never -- sh
```

Inside the pod, execute:
```bash
curl http://clusterip-demo-clusterip-service.default.svc.cluster.local
# or use short name (if in the same namespace)
curl http://clusterip-demo-clusterip-service
```

### Method 2: Use port-forward for local machine access

```bash
kubectl port-forward svc/clusterip-demo-clusterip-service 8080:80
```

Then in browser or curl:
```bash
curl http://localhost:8080
```

## Uninstallation

```bash
helm uninstall clusterip-demo
```
