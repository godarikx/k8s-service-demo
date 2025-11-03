# LoadBalancer Service Demo

This subproject demonstrates the **LoadBalancer** service type in Kubernetes.

![LoadBalancer Service](image.png)

## What is LoadBalancer?

LoadBalancer is a service type that automatically creates an external load balancer (usually in cloud providers). Kubernetes requests the cloud provider to create a load balancer and provides an external IP address for accessing the service.

## Installation

```bash
helm install loadbalancer-demo ./loadbalancer
```

## Verification

```bash
# Check pods
kubectl get pods -l app.kubernetes.io/name=loadbalancer-service

# Check service (may take time to get EXTERNAL-IP)
kubectl get svc loadbalancer-demo-loadbalancer-service

# Wait for external IP
watch kubectl get svc loadbalancer-demo-loadbalancer-service

# Get external IP address
kubectl get svc loadbalancer-demo-loadbalancer-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

## Testing

### In cloud clusters (AWS, GCP, Azure)

After the service gets EXTERNAL-IP, you can access it directly:

```bash
EXTERNAL_IP=$(kubectl get svc loadbalancer-demo-loadbalancer-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl http://$EXTERNAL_IP
```

### In local clusters (minikube, kind)

LoadBalancer in local clusters requires additional setup:

#### Minikube:

**⚠️ Windows issue**: `minikube tunnel` may not work with ports below 1024 on Windows due to OpenSSH limitations.

**Solution 1: Use port-forward (recommended for Windows)**
```bash
kubectl port-forward svc/loadbalancer-demo-loadbalancer-service 8080:80
# In another terminal
curl http://localhost:8080
```

**Solution 2: Use minikube tunnel (if it works)**
```bash
# Run minikube tunnel in a separate terminal (admin rights may be required)
minikube tunnel

# Then check EXTERNAL-IP (in another terminal)
kubectl get svc loadbalancer-demo-loadbalancer-service

# And use it for access
EXTERNAL_IP=$(kubectl get svc loadbalancer-demo-loadbalancer-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl http://$EXTERNAL_IP
```

#### Kind:
Kind doesn't support LoadBalancer out of the box, but you can use MetalLB or port-forward:
```bash
kubectl port-forward svc/loadbalancer-demo-loadbalancer-service 8080:80
curl http://localhost:8080
```

#### Other local solutions:
- **k3d/k3s**: Usually works out of the box
- **Docker Desktop Kubernetes**: Supports LoadBalancer

## Features

- LoadBalancer automatically creates external load balancer
- Requires support from cloud provider or local solution
- May take some time to get EXTERNAL-IP
- Usually used in production for public service access
- Can be expensive in cloud providers

## Alternative for local testing

### Port-forward (works everywhere, including Windows)

If `minikube tunnel` doesn't work (especially on Windows), use port-forward:
```bash
kubectl port-forward svc/loadbalancer-demo-loadbalancer-service 8080:80
```

Then in another terminal:
```bash
curl http://localhost:8080
```

### Testing from inside cluster

```bash
kubectl run test-curl --image=curlimages/curl -it --rm --restart=Never -- curl http://loadbalancer-demo-loadbalancer-service
```

### Using ClusterIP

LoadBalancer service is also accessible via ClusterIP from inside the cluster:
```bash
CLUSTER_IP=$(kubectl get svc loadbalancer-demo-loadbalancer-service -o jsonpath='{.spec.clusterIP}')
kubectl run test-pod --image=curlimages/curl -it --rm --restart=Never -- curl http://$CLUSTER_IP
```

## Uninstallation

```bash
helm uninstall loadbalancer-demo
```
