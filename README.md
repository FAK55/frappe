# Frappe Kubernetes Deployment

This repository contains Kubernetes manifests for deploying Frappe/ERPNext applications using external PostgreSQL and Redis services.

## Architecture

The deployment consists of the following components:

- **Frappe Backend**: Gunicorn web server running Frappe application (2 replicas)
- **Frappe Workers**: Background job processors for different queue types
  - Default queue workers (2 replicas)
  - Short queue workers (1 replica)
  - Long queue workers (1 replica)
- **Frappe Scheduler**: Cron job scheduler (1 replica)
- **Frappe SocketIO**: Real-time websocket server (1 replica)
- **Nginx**: Reverse proxy and static file server (2 replicas)
- **External PostgreSQL**: Database (externally managed)
- **External Redis**: Cache, queue, and socketio stores (externally managed)

## Prerequisites

1. Kubernetes cluster (1.19+)
2. kubectl configured to access your cluster
3. External PostgreSQL database
4. External Redis instances (3 recommended: cache, queue, socketio)
5. Traefik Ingress Controller installed
6. External load balancer for SSL offloading
7. Storage class named `standard` for persistent volumes

## Directory Structure

```
k8s/
├── base/                          # Base manifests
│   ├── namespace.yaml            # Namespace definition
│   ├── configmap.yaml            # Application configuration
│   ├── secret.yaml               # Sensitive data
│   ├── pvc.yaml                  # Persistent volume claims
│   ├── frappe-backend.yaml       # Backend deployment
│   ├── frappe-worker.yaml        # Worker deployments
│   ├── frappe-scheduler.yaml     # Scheduler deployment
│   ├── frappe-socketio.yaml      # SocketIO deployment
│   ├── nginx-config.yaml         # Nginx configuration
│   ├── nginx.yaml                # Nginx deployment
│   ├── traefik-middleware.yaml   # Traefik middleware for headers & buffering
│   ├── ingress.yaml              # Ingress resource
│   └── kustomization.yaml        # Kustomize configuration
└── overlays/
    ├── dev/                      # Development environment
    │   ├── kustomization.yaml
    │   ├── replica-count.yaml
    │   └── ingress-patch.yaml
    └── prod/                     # Production environment
        ├── kustomization.yaml
        ├── replica-count.yaml
        ├── ingress-patch.yaml
        └── resources.yaml
```

## Configuration

### 1. Update ConfigMap

Edit `k8s/base/configmap.yaml` and update the following values:

```yaml
# Database configuration
DB_HOST: "your-postgres-host"
DB_PORT: "5432"
DB_NAME: "frappe"

# Redis configuration
REDIS_CACHE: "redis://your-redis-cache-host:6379"
REDIS_QUEUE: "redis://your-redis-queue-host:6379"
REDIS_SOCKETIO: "redis://your-redis-socketio-host:6379"

# Frappe configuration
FRAPPE_SITE_NAME: "site1.local"
```

### 2. Update Secrets

Edit `k8s/base/secret.yaml` and update the credentials:

```yaml
POSTGRES_PASSWORD: "your-postgres-password"
DB_PASSWORD: "your-database-user-password"
ADMIN_PASSWORD: "your-admin-password"
ENCRYPTION_KEY: "generate-with-openssl-rand-base64-32"
```

To generate a secure encryption key:
```bash
openssl rand -base64 32
```

### 3. Update Ingress

Edit `k8s/base/ingress.yaml` and set your domain:

```yaml
spec:
  rules:
  - host: frappe.example.com  # Your domain
```

**Note**: SSL/TLS termination is handled by your external load balancer. The ingress uses HTTP (web entrypoint) since SSL is offloaded before reaching the cluster.

### 4. Update Storage Class (if needed)

If your cluster uses a different storage class name, update `pvc.yaml`:

```yaml
storageClassName: your-storage-class-name
```

### 5. Traefik Configuration

This deployment uses Traefik as the ingress controller with custom middlewares:

**Traefik Middlewares** (`k8s/base/traefik-middleware.yaml`):
- **frappe-headers**: Sets custom headers for forwarding and security
- **frappe-buffering**: Configures request/response buffering with 50MB limit for file uploads

The middlewares are automatically applied to the ingress via annotations. No additional configuration needed unless you want to customize buffer sizes or add more headers.

**Important**: Ensure Traefik is installed in your cluster:
```bash
# Check if Traefik is installed
kubectl get pods -n kube-system | grep traefik

# Or check in a dedicated namespace
kubectl get pods -n traefik
```

If Traefik is not installed, refer to the [Traefik Kubernetes documentation](https://doc.traefik.io/traefik/providers/kubernetes-ingress/).

## Deployment

### Deploy Base Configuration

```bash
# Apply base manifests
kubectl apply -k k8s/base/

# Check deployment status
kubectl get pods -n frappe
kubectl get svc -n frappe
```

### Deploy Development Environment

```bash
# Deploy to dev namespace
kubectl apply -k k8s/overlays/dev/

# Check deployment
kubectl get pods -n frappe-dev
```

### Deploy Production Environment

```bash
# Deploy to production namespace
kubectl apply -k k8s/overlays/prod/

# Check deployment
kubectl get pods -n frappe-prod
```

## Verification

### Check Pod Status

```bash
kubectl get pods -n frappe
```

All pods should be in `Running` state.

### Check Services

```bash
kubectl get svc -n frappe
```

### Check Ingress

```bash
kubectl get ingress -n frappe
```

### View Logs

```bash
# Backend logs
kubectl logs -f -n frappe -l app=frappe-backend

# Worker logs
kubectl logs -f -n frappe -l app=frappe-worker

# Nginx logs
kubectl logs -f -n frappe -l app=nginx
```

## Accessing the Application

### Via Ingress

Access your application at the configured domain:
```
https://frappe.example.com
```

**Note**: HTTPS is handled by your external load balancer. Traffic from the load balancer to the Kubernetes cluster uses HTTP.

### Port Forwarding (for testing)

```bash
kubectl port-forward -n frappe svc/nginx-service 8080:80
```

Then access: http://localhost:8080

## Scaling

### Scale Backend

```bash
kubectl scale deployment frappe-backend -n frappe --replicas=3
```

### Scale Workers

```bash
kubectl scale deployment frappe-worker-default -n frappe --replicas=4
kubectl scale deployment frappe-worker-short -n frappe --replicas=2
kubectl scale deployment frappe-worker-long -n frappe --replicas=2
```

## Database Migration

The init container in the backend deployment automatically creates the site if it doesn't exist. For manual migrations:

```bash
# Access backend pod
kubectl exec -it -n frappe <frappe-backend-pod> -- bash

# Run migration
bench --site site1.local migrate
```

## Backup and Restore

### Backup

```bash
# Backup sites directory
kubectl exec -n frappe <frappe-backend-pod> -- bench --site site1.local backup

# Copy backup files
kubectl cp frappe/<frappe-backend-pod>:/home/frappe/frappe-bench/sites/site1.local/private/backups ./backups
```

### Restore

```bash
# Copy backup to pod
kubectl cp ./backups frappe/<frappe-backend-pod>:/tmp/backups

# Restore
kubectl exec -it -n frappe <frappe-backend-pod> -- bench --site site1.local restore /tmp/backups/backup-file.sql.gz
```

## Troubleshooting

### Pods Not Starting

```bash
# Describe pod for events
kubectl describe pod -n frappe <pod-name>

# Check logs
kubectl logs -n frappe <pod-name>
```

### Database Connection Issues

1. Verify database credentials in secrets
2. Check network connectivity to PostgreSQL
3. Ensure PostgreSQL allows connections from the cluster

### Redis Connection Issues

1. Verify Redis connection strings in ConfigMap
2. Check network connectivity to Redis instances
3. Ensure Redis instances are accessible from the cluster

### Site Not Created

```bash
# Check init container logs
kubectl logs -n frappe <frappe-backend-pod> -c init-sites

# Manually create site
kubectl exec -it -n frappe <frappe-backend-pod> -- bench new-site site1.local --db-type postgres
```

## Monitoring

Consider deploying the following for production:

1. **Prometheus + Grafana**: For metrics and monitoring
2. **ELK/EFK Stack**: For centralized logging
3. **Horizontal Pod Autoscaler**: For automatic scaling based on CPU/memory

## Security Considerations

1. Use Kubernetes secrets or external secret managers (HashiCorp Vault, AWS Secrets Manager)
2. Enable network policies to restrict pod-to-pod communication
3. Use SSL/TLS for all external communication
4. Regularly update container images
5. Implement pod security policies
6. Use separate namespaces for different environments

## Updating the Application

```bash
# Update to new image version
kubectl set image deployment/frappe-backend -n frappe frappe-backend=frappe/erpnext:v14

# Or edit and apply manifests
kubectl apply -k k8s/base/
```

## Cleanup

```bash
# Delete base deployment
kubectl delete -k k8s/base/

# Delete dev deployment
kubectl delete -k k8s/overlays/dev/

# Delete prod deployment
kubectl delete -k k8s/overlays/prod/

# Delete namespace (this will delete all resources)
kubectl delete namespace frappe
```

## Additional Resources

- [Frappe Documentation](https://frappeframework.com/docs)
- [ERPNext Documentation](https://docs.erpnext.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kustomize Documentation](https://kustomize.io/)

## License

This configuration is provided as-is for deploying Frappe applications on Kubernetes.
