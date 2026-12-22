# Vprofile_app

Kubernetes manifests for running the Vprofile web application as a multi-tier stack: the app itself, a MySQL-compatible database, Memcached and RabbitMQ, exposed through an NGINX Ingress.

This repository holds the deployment definitions only. The application and database run from prebuilt Docker images.

## Architecture

```mermaid
flowchart LR
    user([User]) --> ing[Ingress<br/>vprofile.hkhinfo.uk]
    ing --> appsvc[vproapp-service<br/>:8080]
    appsvc --> app[vproapp pods]
    app --> dbsvc[vprodb<br/>:3306]
    app --> mcsvc[vprocache01<br/>:11211]
    app --> rmqsvc[vprormq01<br/>:5672]
    dbsvc --> db[(Database pods)]
    db --> pvc[(db-pv-claim<br/>3Gi)]
    mcsvc --> mc[Memcached pods]
    rmqsvc --> rmq[RabbitMQ pods]
```

| Component | Deployment | Image | Service | Port | Service type |
|---|---|---|---|---|---|
| Application | `vproapp` | `ibraheemkhan239/vproapp` | `vproapp-service` | 8080 | LoadBalancer |
| Database | `vprodb` | `ibraheemkhan239/vprodb` | `vprodb` | 3306 | ClusterIP |
| Cache | `vpromc` | `memcached:latest` | `vprocache01` | 11211 | ClusterIP |
| Message broker | `vprormq` | `rabbitmq` | `vprormq01` | 5672 | ClusterIP |

Each Deployment is set to 3 replicas. Before the app container starts, an init container waits until the database, cache and message broker accept connections.

## Repository structure

```text
kubedefs/
├── appdeploy.yaml     # Application Deployment and init container
├── appservice.yaml    # Application Service
├── appingress.yaml    # Ingress rule for the public hostname
├── dbdeploy.yaml      # Database Deployment
├── dbpvc.yaml         # Persistent volume claim for database files
├── dbservice.yaml     # Database Service
├── mcdep.yaml         # Memcached Deployment
├── mcservice.yaml     # Memcached Service
├── rmqdeploy.yaml     # RabbitMQ Deployment
├── rmqservice.yaml    # RabbitMQ Service
└── secret.yaml        # Database and RabbitMQ passwords
```

## Prerequisites

- A running Kubernetes cluster, with `kubectl` configured to use it
- The [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/deploy/) installed (ingress class `nginx`)
- A StorageClass named `default`, or `storageClassName` in `dbpvc.yaml` changed to one your cluster has (`kubectl get storageclass`)
- Load balancer support in the cluster, for the application Service
- A domain or subdomain you can point at the Ingress

## Configuration

Review these before deploying:

| Setting | File | Current value |
|---|---|---|
| Public hostname | `appingress.yaml` | `vprofile.hkhinfo.uk` |
| Storage class and size | `dbpvc.yaml` | `default`, `3Gi` |
| Replica counts | `*deploy.yaml`, `mcdep.yaml` | `3` |
| Passwords | `secret.yaml` | Keys `db-pass` and `rmq-pass` |

Values in `secret.yaml` are base64-encoded, which is not encryption. Treat the committed values as demo credentials and replace them for any real deployment. To encode a new value:

```bash
echo -n 'your-password' | base64
```

The passwords must match those the application image is configured to use.

## Deployment

1. Clone the repository:

   ```bash
   git clone https://github.com/esteemyourself084-cloud/Vprofile_app.git
   cd Vprofile_app
   ```

2. Fix the RabbitMQ hostname mismatch described in [Known issues](#known-issues). Without this, the app pods never start.

3. Apply the manifests:

   ```bash
   kubectl apply -f kubedefs/
   ```

4. Watch the pods start:

   ```bash
   kubectl get pods -w
   ```

5. Get the Ingress address, then create a DNS record for your hostname that points to it:

   ```bash
   kubectl get ingress vpro-ingress
   ```

6. Open `http://<your-hostname>` in a browser. TLS is not configured.

To reach the app without DNS, forward a local port and open <http://localhost:8080>:

```bash
kubectl port-forward service/vproapp-service 8080:8080
```

## Troubleshooting

| Symptom | What to check |
|---|---|
| App pods stay in `Init:0/1` | `kubectl logs deployment/vproapp -c app-init`, then see the hostname mismatch below |
| Database pods stay `Pending` | `kubectl describe pvc db-pv-claim`; the StorageClass may not exist |
| Database pods keep restarting | `kubectl logs deployment/vprodb`; see the replica issue below |
| Hostname does not load | `kubectl describe ingress vpro-ingress`, plus the DNS record and ingress controller |

## Known issues

- **RabbitMQ hostname mismatch:** the init container in `appdeploy.yaml` waits for `vpromq01`, but the Service in `rmqservice.yaml` is named `vprormq01`. The two names must match, and must also match the RabbitMQ host configured inside the application image.
- **Database replicas share one volume:** all 3 database pods mount the same `ReadWriteOnce` claim. They are not a replicated cluster and cannot safely share the same data files. Set `replicas: 1` in `dbdeploy.yaml`.
- **Cache and broker replicas are independent:** the Memcached and RabbitMQ pods are not clustered, so each holds its own data. Use `replicas: 1` unless you add clustering.
- **Images are not pinned:** most images use `latest` or no tag. Pin versions for repeatable deployments.

## Clean up

```bash
kubectl delete -f kubedefs/
```

This also deletes the database volume claim. Depending on the StorageClass reclaim policy, the stored data may be permanently lost.
