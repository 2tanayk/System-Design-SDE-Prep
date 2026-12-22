# Docker Images, Containers & Kubernetes

## 1. Why containerization?

An application can behave differently across development, testing, and production because the environments have different runtime versions, dependencies, or configuration.

**Docker** packages an application with the runtime and dependencies it needs, making it easier to run consistently across environments.

## 2. Docker: the essential concepts

- **Dockerfile:** Instructions for building an image.
- **Image:** A packaged, immutable template containing the application and its runtime/dependencies.
- **Container:** A running instance of an image. One image can create multiple containers.

Example Dockerfile for a Spring Boot application:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/application.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build and run:

```bash
docker build -t banking-app:v1 .
docker run -d --name banking-app -p 8080:8080 banking-app:v1
```

**Important:** `EXPOSE` documents the container port; it does not publish it. The `-p` option maps a host port to a container port.

### Containers and persistence

Containers are intended to be disposable. Data written only to a container's writable layer can be lost when the container is removed. Use **volumes** for data that must persist, such as a database's data directory.

Containers share the host OS kernel, while isolation and resource controls are provided by OS mechanisms such as namespaces and cgroups. Unlike a VM, a container does not normally carry its own guest OS.

## 3. Docker vs. Kubernetes

Docker helps build images and run containers. When an application needs to run across multiple machines, maintain multiple instances, recover from failures, and support deployments and scaling, managing containers manually becomes difficult.

**Kubernetes (K8s)** is a container orchestration platform that automates this operational work.

## 4. Kubernetes — high-level mental model

The key idea is **desired state**.

You declare what you want—for example, three instances of an application—and Kubernetes continuously works to make the actual state match that declaration. If an instance disappears, Kubernetes attempts to replace it.

### Core building blocks

- **Cluster:** A group of machines (nodes) managed by Kubernetes.
- **Control plane:** Coordinates the cluster. The API server is the entry point; etcd stores cluster state; the scheduler assigns Pods to nodes; controllers reconcile actual state with desired state.
- **Worker node:** Runs application workloads, using a node agent (kubelet) and a container runtime such as containerd or CRI-O.
- **Pod:** The smallest deployable unit in Kubernetes. It contains one or more containers that share networking and can share storage. Usually, an application runs in one container per Pod.
- **Deployment:** Declares the desired number of Pod replicas and manages updates through ReplicaSets.
- **Service:** Gives a stable network endpoint for a set of Pods. Pods can be replaced and their IPs can change; clients use the Service instead of tracking individual Pod IPs.
- **Ingress:** Provides HTTP/HTTPS routing from outside the cluster to Services. An Ingress Controller implements those routing rules.

### What happens during a deployment?

1. Build the application image and push it to a container registry.
2. Apply a Kubernetes Deployment describing the image and desired replicas.
3. The scheduler selects worker nodes for the Pods.
4. The node agent asks the container runtime to pull the image and start the containers.
5. A Service provides a stable endpoint for the ready Pods; external HTTP traffic can be routed through an Ingress Controller.

### Scaling and reliability — just the essentials

- **Self-healing:** Kubernetes can replace Pods that fail or disappear, subject to available cluster capacity and scheduling constraints.
- **Horizontal Pod Autoscaler (HPA):** Can adjust the number of Pod replicas based on metrics such as CPU utilization. Scaling Pods does not itself add worker nodes.
- **Readiness probe:** Determines whether a Pod should receive traffic.
- **Liveness probe:** Detects an unhealthy container and can trigger a restart.
- **Rolling updates:** Gradually replace old Pods with new ones. Readiness checks, graceful shutdown, and compatible application changes help avoid downtime.
- **ConfigMap / Secret:** Supply configuration; Secrets are intended for sensitive values and still require appropriate access controls and protection.

## 5. Quick comparison

| Docker | Kubernetes |
|---|---|
| Builds images and runs containers | Orchestrates containerized workloads across a cluster |
| Runs containers on a host | Manages Pods across worker nodes |
| Does not by itself provide cluster-level orchestration | Provides desired-state management, recovery, service discovery, scaling, and rollout mechanisms |

## Interview-ready summary

Docker packages an application and its dependencies into an image and runs it as a container. Kubernetes manages containerized workloads across a cluster: you declare the desired state, and Kubernetes works to maintain it using Pods, Deployments, and Services. Know the purpose of these building blocks and how deployment, service discovery, scaling, and recovery fit together; detailed YAML memorization is less important at this level.
