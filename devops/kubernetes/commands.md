# Команды

## Содержание

- [Docker](#docker)
- [Pods](#pods)
- [Deployment](#deployment)
- [Services](#services)

### Docker

![docker-commands](../assets/docker-commands.png)

### Pods

A [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) is the smallest Kubernetes workload object. It is the unit of deployment in Kubernetes, which represents a single instance of the application. A Pod is a logical collection of one or more containers, enclosing and isolating them to ensure that they:

- Are scheduled together on the same host with the Pod.
- Share the same network namespace, meaning that they share a single IP address originally assigned to the Pod.
- Have access to mount the same external storage (volumes) and other common dependencies.

![kubectl-pods-commands](../assets/kubectl-pods-commands.png)

### Deployment

![kubectl-deployment-commands](../assets/kubectl-deployment-commands.png)

### Services
