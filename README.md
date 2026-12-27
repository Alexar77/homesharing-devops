# HomeSharing on Kubernetes

The Kubernetes files that run HomeSharing, a Spring Boot application for short stays, with its database, file storage, HTTPS certificate and weekly database backup. Written for [MicroK8s](https://microk8s.io) on a cloud server.

Part of a DevOps project at Harokopio University of Athens.

## How it fits together

```mermaid
flowchart LR
    U[Browser] -- HTTPS --> G[Ingress]
    L[Let's Encrypt] -. certificate by cert-manager .-> G
    G --> S[Spring Boot app]
    S --> P[(PostgreSQL 16)]
    S --> M[(MinIO files)]
    B[Weekly backup] -- reads --> P
    B -- saves for 30 days --> M
```

The project is split into three repositories:

| Repository | What it holds |
|---|---|
| [homesharing-app](https://github.com/Alexar77/homesharing-app) | The application, its Docker files and the Jenkins pipelines |
| homesharing-devops (this one) | The Kubernetes files |
| Ansible playbooks (kept privately by John) | Installation on virtual machines, and the step that gives Kubernetes a new image |

When the Jenkins pipeline publishes a new image to GitHub Packages, an Ansible playbook changes the image of `spring-deployment` and waits until the new version is running.

## What is inside

| Folder | Contents |
|---|---|
| `k8s/spring` | The application with health checks and resource limits, its service, and the HTTPS ingress |
| `k8s/postgres` | PostgreSQL with a persistent volume |
| `k8s/minio` | MinIO, a job that deletes backups after 30 days, and the backup every Sunday at 01:00 |
| `k8s/cert` | The Let's Encrypt issuer for cert-manager |
| `k8s/secrets` | Empty templates for the logins. The real files are never committed. |
| `.devcontainer` | A Codespaces setup with Minikube and command-line tools |

## How to run

> **MinIO:** the images `minio/minio` and `minio/mc`, and the `mc` program that the backup downloads, are no longer available (December 2026). On a new cluster the storage does not start and the weekly backup fails until they are replaced.

1. **Write your own values.**

   ```bash
   cd k8s/secrets
   for f in *.example; do cp "$f" "${f%.example}"; done
   ```

   Fill in the three new files. Then put your image in `k8s/spring/spring-deployment.yaml`, your domain in `k8s/spring/spring-ingress.yaml` (two places) and your email in `k8s/cert/cluster-issuer.yaml`.

2. **Prepare MicroK8s** and cert-manager:

   ```bash
   microk8s enable dns hostpath-storage ingress
   microk8s kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.15.0/cert-manager.yaml
   ```

3. **Let the cluster download the application image.** You need a GitHub token with `read:packages`:

   ```bash
   microk8s kubectl create secret docker-registry registry-credentials \
     --docker-server=ghcr.io --docker-username=<github-user> --docker-password=<token>
   ```

4. **Start everything** from the main folder, the logins first:

   ```bash
   microk8s kubectl apply -f k8s/secrets/
   microk8s kubectl apply -f k8s/postgres/ -f k8s/minio/
   microk8s kubectl apply -f k8s/cert/ -f k8s/spring/
   ```

5. **Check it:**

   ```bash
   microk8s kubectl get pods,ingress,certificate
   ```

## Known limits

- MinIO is also open outside the cluster, on ports 30900 and 30901. Close them in the firewall or change its login.
- MinIO has no persistent volume, so the uploaded files and the backups are lost if its pod is replaced.

## Tested

In December 2026 all the files except the cert-manager issuer were checked against the Kubernetes schemas and are valid. They were not run on a cluster after the changes below.

## Changes since the coursework version

- The database login was written in three files. It now comes from one Kubernetes secret.
- The secrets are empty templates, and Git ignores the filled-in files.
- The first administrator of the application comes from a secret too.

## Authors

Alex Aratos ([Alexar77](https://github.com/Alexar77)) wrote the Kubernetes files. The Ansible playbooks are mostly by John ([John202021](https://github.com/John202021)). The application was made by the whole HomeSharing team.
