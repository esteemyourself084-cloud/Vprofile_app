# Vprofile_app

Kubernetes manifests for running the Vprofile web application as a multi-tier stack: the app itself, a MySQL-compatible database, Memcached and RabbitMQ, exposed through an NGINX Ingress.

This repository holds the Kubernetes manifests plus the configuration files used to build and run the app. The Java source code is not included; the app and database run from prebuilt Docker images.

## Architecture

```mermaid
flowchart LR
    user([User]) --> ing[Ingress<br/>vprofile.hkhinfo.uk]
    ing --> appsvc[vproapp-service<br/>:8080]
    appsvc --> app[vproapp pods]
    app --> dbsvc[vprodb<br/>:3306]
    app --> mcsvc[vprocache01<br/>:11211]
    app --> rmqsvc[vpromq01<br/>:5672]
    dbsvc --> db[(Database pods)]
    db --> pvc[(db-pv-claim<br/>3Gi)]
    mcsvc --> mc[Memcached pods]
    rmqsvc --> rmq[RabbitMQ pods]
```

| Component | Deployment | Image | Service | Port | Service type |
|---|---|---|---|---|---|
| Application | `vproapp` | `ibraheemkhan239/vproapp` | `vproapp-service` | 8080 | LoadBalancer |
| Database | `vprodb` | `ibraheemkhan239/vprodb` | `vprodb` | 3306 | ClusterIP |
| Cache | `vpromc` | `memcached:1.6.47` | `vprocache01` | 11211 | ClusterIP |
| Message broker | `vprormq` | `rabbitmq:4.3.6` | `vpromq01` | 5672 | ClusterIP |

The application runs 3 replicas. The database, cache and message broker run 1 each, because they are not set up for clustering or replication. Before the app container starts, an init container waits until the database, cache and message broker accept connections.

## Repository structure

```text
kubedefs/                        # Kubernetes manifests
├── appdeploy.yaml               # Application Deployment and init container
├── appservice.yaml              # Application Service
├── appingress.yaml              # Ingress rule for the public hostname
├── dbdeploy.yaml                # Database Deployment
├── dbpvc.yaml                   # Persistent volume claim for database files
├── dbservice.yaml               # Database Service
├── mcdep.yaml                   # Memcached Deployment
├── mcservice.yaml               # Memcached Service
├── rmqdeploy.yaml               # RabbitMQ Deployment
└── rmqservice.yaml              # RabbitMQ Service
Docker-files/                    # Dockerfiles for the app, database and NGINX images
docker-compose.yml               # Local container stack
.env.example                     # Template for the Compose passwords
src/main/resources/              # application.properties, logging and validation messages
src/main/webapp/WEB-INF/         # Spring and web.xml configuration
ansible/                         # Tomcat setup and WAR deployment playbooks
vagrant/                         # Local virtual machine definitions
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
| Application replicas | `appdeploy.yaml` | `3` |
| Application and database images | `appdeploy.yaml`, `dbdeploy.yaml` | Pinned by digest |

### Images

The application and database images are pinned to a specific build by digest. Pushing a new `latest` image does not change what is deployed; update the digest in the manifest to roll out a new build.

### Passwords

Passwords are not stored in this repository. The manifests read them from a Kubernetes Secret named `app-secret`, with keys `db-pass` and `rmq-pass`, which you create during deployment.

The values must match the `jdbc.password` and `rabbitmq.password` settings built into the application image. To change a password, update `application.properties` in the application source, rebuild the image and update the Secret. The database password is only set when the volume is first created, so an existing database also needs its password changed in MySQL.

### Application settings

`src/main/resources/application.properties` shows the settings the app uses. Its password values are placeholders (`${DB_PASSWORD}`, `${RABBITMQ_PASSWORD}`, `${ADMIN_PASSWORD}`). Editing this copy does not affect the prebuilt images.

## Deployment

1. Clone the repository:

   ```bash
   git clone https://github.com/esteemyourself084-cloud/Vprofile_app.git
   cd Vprofile_app
   ```

2. Create the Secret (Bash prompts for each password so it stays out of your shell history):

   ```bash
   read -rsp 'Database password: ' DB_PASS; echo
   read -rsp 'RabbitMQ password: ' RMQ_PASS; echo
   kubectl create secret generic app-secret \
     --from-literal=db-pass="$DB_PASS" \
     --from-literal=rmq-pass="$RMQ_PASS"
   unset DB_PASS RMQ_PASS
   ```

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

## Upgrading an existing deployment

The RabbitMQ Service was previously named `vprormq01`. After applying the new manifests, remove the old one:

```bash
kubectl delete service vprormq01 --ignore-not-found
```

## Run locally with Docker Compose

```bash
cp .env.example .env    # then fill in the passwords
docker compose up -d
```

This uses the `vprocontainers/*` images named in `docker-compose.yml`, not the images used by Kubernetes. Rebuilding images from `Docker-files/` needs files that are not in this repository: the Java source or built WAR for the app, and `db_backup.sql` for the database.

## Troubleshooting

| Symptom | What to check |
|---|---|
| App pods stay in `Init:0/1` | `kubectl logs deployment/vproapp -c app-init`, then check that the database, cache and broker pods are running |
| Pods show `CreateContainerConfigError` | The `app-secret` Secret is missing; see step 2 of [Deployment](#deployment) |
| Database pods stay `Pending` | `kubectl describe pvc db-pv-claim`; the StorageClass may not exist |
| Database pods keep restarting | `kubectl logs deployment/vprodb`; `replicas` must stay at 1 |
| Hostname does not load | `kubectl describe ingress vpro-ingress`, plus the DNS record and ingress controller |

## Limitations

- The database, cache and message broker are single instances, so each is a single point of failure.
- RabbitMQ has no persistent volume, so queued messages are lost if its pod is replaced.
- The Ingress does not use TLS.

## Clean up

```bash
kubectl delete -f kubedefs/
kubectl delete secret app-secret
```

This also deletes the database volume claim. Depending on the StorageClass reclaim policy, the stored data may be permanently lost.
