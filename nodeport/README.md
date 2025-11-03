# NodePort Service Demo

This subproject demonstrates the **NodePort** service type in Kubernetes.

![NodePort Service](image.png)

## What is NodePort?

NodePort is a service type that opens a static port on each cluster node. The service is accessible via the IP address of any cluster node on the assigned port. This allows accessing the service from outside the cluster without using LoadBalancer.

## Installation

```bash
helm install nodeport-demo ./nodeport
```

## Verification

```bash
# Check pods
kubectl get pods -l app.kubernetes.io/name=nodeport-service

# Check service
kubectl get svc nodeport-demo-nodeport-service

# Get NodePort
kubectl get svc nodeport-demo-nodeport-service -o jsonpath='{.spec.ports[0].nodePort}'

# Get node IP addresses
kubectl get nodes -o wide
```

## Testing

### Quick test (recommended)

```bash
# Test from inside cluster
kubectl run test-curl --image=curlimages/curl -it --rm --restart=Never -- curl http://nodeport-demo-nodeport-service
```

### Method 1: Access via any cluster node IP

1. Get the node IP address:
```bash
# For minikube
minikube ip

# Or
kubectl get nodes -o wide
```

2. NodePort is already configured (30080), verify:
```bash
kubectl get svc nodeport-demo-nodeport-service -o jsonpath='{.spec.ports[0].nodePort}'
```

3. Access the service via node IP and NodePort:
```bash
NODE_IP=$(minikube ip)
curl http://$NODE_IP:30080

# Or directly
curl http://192.168.49.2:30080
```

### Method 2: Use minikube service

Minikube provides a convenient access method:
```bash
minikube service nodeport-demo-nodeport-service
# Opens browser or shows URL
```

### Method 3: Use port-forward (alternative)

```bash
kubectl port-forward svc/nodeport-demo-nodeport-service 8080:80
# Then in another terminal
curl http://localhost:8080
```

### Method 4: Test from inside cluster

Create a test pod and verify accessibility:
```bash
kubectl run test-pod --image=curlimages/curl -it --rm --restart=Never -- sh
# Inside pod:
curl http://nodeport-demo-nodeport-service
```

## Features

- NodePort opens a port in range 30000-32767 (by default)
- If `nodePort` is specified in values.yaml, Kubernetes uses that port
- Service is accessible via any cluster node on the assigned port
- Suitable for development and testing, but not recommended for production without additional security configuration

## Uninstallation

```bash
helm uninstall nodeport-demo
```
