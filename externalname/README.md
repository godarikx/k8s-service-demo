# ExternalName Service Demo

This subproject demonstrates the **ExternalName** service type in Kubernetes.

![ExternalName Service](image.png)

## What is ExternalName?

ExternalName is a service type that creates a DNS CNAME record pointing to an external domain or service. This allows pods in the cluster to access external services using the local Kubernetes service DNS name instead of directly specifying the external domain.

## Installation

```bash
helm install externalname-demo ./externalname
```

## Verification

```bash
# Check service
kubectl get svc externalname-demo-externalname-service

# Get service details
kubectl describe svc externalname-demo-externalname-service

# Check DNS record (test pod needed)
kubectl get pods -l app.kubernetes.io/name=externalname-service
```

## Testing

### Method 1: Use test pod from Helm chart

The Helm chart automatically creates a test pod. Execute:

```bash
# Enter test pod
kubectl exec -it externalname-demo-externalname-service-test -- sh

# Test DNS resolution
nslookup externalname-demo-externalname-service

# Test connection via service DNS name
curl -v http://externalname-demo-externalname-service
```

### Method 2: Create temporary pod

```bash
kubectl run test-pod --image=curlimages/curl -it --rm --restart=Never -- sh
```

Inside the pod:
```bash
# Check DNS resolution
nslookup externalname-demo-externalname-service

# Try to connect via service DNS name
curl -v http://externalname-demo-externalname-service

# Try to connect via full DNS name
curl -v http://externalname-demo-externalname-service.default.svc.cluster.local
```

### Method 3: Use dig or nslookup from pod

```bash
# Enter test pod or create new one
kubectl run dns-test --image=busybox:1.35 --rm -it --restart=Never -- nslookup externalname-demo-externalname-service
```

## Use Cases

ExternalName is useful when:

1. **Service migration**: When migrating a service from cluster to external, you can use ExternalName for smooth migration
2. **Connecting to external databases**: Connecting to managed databases (RDS, Cloud SQL, etc.)
3. **Configuration consistency**: All services use the same name format, regardless of whether they're inside or outside the cluster

## Changing External Service

You can change the external service by updating values.yaml:

```yaml
service:
  externalName: example.com  # Change to another domain
```

And then update the Helm release:
```bash
helm upgrade externalname-demo ./externalname
```

## Important Notes

- ExternalName does not create a proxy or load balancing - it's just a DNS CNAME
- Doesn't work with IP addresses, only DNS names
- Connection goes directly to external service, bypassing Kubernetes proxy
- Some network policies may block direct access to external services

## Uninstallation

```bash
helm uninstall externalname-demo
```
