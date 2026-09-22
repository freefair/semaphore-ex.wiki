<a id="cloud-deployment"></a>

You can run Semaphore in any cloud environment using the same supported installation methods:

- Virtual machines: install via package manager or binary, and run behind a reverse proxy such as NGINX. Use a managed database (e.g., Amazon RDS, Cloud SQL) for reliability.
- Containers: deploy with Docker or Docker Compose on a VM or container service. See persistent volumes and environment configuration in the Docker guide.
- Kubernetes: adapt the upstream Helm chart with an explicit Semaphore EX image override. See [Kubernetes installation](Kubernetes-Installation); configure persistent storage and the database for your environment.

Essentials:

- Configure external URL and TLS at your load balancer or reverse proxy.
- Store sensitive values (DB credentials, OAuth secrets) in a secure secret manager or Kubernetes Secrets.
- Use managed databases for production and enable regular backups.
- Put runners close to your workloads to reduce latency and egress.

Related guides:

- [Docker](Docker-Installation)
- [Kubernetes (Helm chart)](Kubernetes-Installation)
- [Binary file](Binary-Installation)
- [Security hardening](Security)
