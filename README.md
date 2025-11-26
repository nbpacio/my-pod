# Moving from docker-compose to Podman pods

## Overview

This guide is based on the Red Hat blog post about transitioning from Docker Compose to Podman pods. Podman provides a powerful alternative to Docker Compose by leveraging Kubernetes pod definitions for container orchestration.

## Table of Contents

1. [Docker Compose Alternatives](#docker-compose-alternatives-still-emerging)
2. [Understanding Pods](#pods)
3. [Podman Play](#podman-play)
4. [Podman Generate](#podman-generate)
5. [Bringing Up a Pod from YAML](#bring-up-a-pod-from-the-yaml)
6. [Conclusion](#conclusion)

---

## Docker Compose Alternatives Still Emerging

I used Docker Compose for one simple reason: I can define my applications in a portable and easy-to-write YAML file, which gives me the ability to group each site with its dependencies. For instance, a site might require a web server running PHP and a database to store its data. Those are two containers, and managing them separately seems silly. Instead, grouping them in a Docker Compose file allows me to work with the whole stack when I want to do things like stop services or pull in updates for the container images I chose to use.

## Pods

When moving to CentOS 8, Docker had to be replaced with Podman. Podman does not have a direct counterpart to the `docker-compose` command. While there's a project in the works called [podman-compose](https://github.com/containers/podman-compose), the "right" solution is to use Podman's native pod functionality.

**Pods** are a way of grouping containers together inside their own namespace, network, and security context. You can start and stop the whole pod at once. The key difference from Docker Compose is that pods use Kubernetes definitions (YAML files) instead of the docker-compose format.

### Creating a Pod

To create a pod with port mapping:

```bash
sudo podman pod create --name my-pod -p 8080:80
```

Check the pod status:

```bash
sudo podman pod ls
```

### Important Notes on Networking

In Podman pods, networking works differently than with individual containers:

- **Networking within the pod** is similar to networking within a host OS
- Pods reach each other over localhost
- External networking reaches the pod, not the containers directly
- **Port mapping** is done on the pod, not the containers
- Containers within the pod communicate via localhost (127.0.0.1)

### Adding Containers to a Pod

Create a database container in the pod:

```bash
sudo podman run \
-d --restart=always --pod=my-pod \
-e MYSQL_ROOT_PASSWORD="myrootpass" \
-e MYSQL_DATABASE="wp" \
-e MYSQL_USER="wordpress" \
-e MYSQL_PASSWORD="w0rdpr3ss" \
--name=wptest-db mariadb
```

Create a web application container in the pod:

```bash
sudo podman run \
-d --restart=always --pod=my-pod \
-e WORDPRESS_DB_NAME="wp" \
-e WORDPRESS_DB_USER="wordpress" \
-e WORDPRESS_DB_PASSWORD="w0rdpr3ss" \
-e WORDPRESS_DB_HOST="127.0.0.1" \
--name wptest-web wordpress
```

Note: Point the database host to `127.0.0.1` because containers in a pod communicate over localhost.

### Verifying Your Pod

View all pods:

```bash
sudo podman pod ls
```

View containers in the pod:

```bash
sudo podman ps
```

The pod will have an infrastructure container (infra) that manages the pod's network namespace.

---

## Podman Play

Podman allows you to import Kubernetes definitions using the `podman play` command. Kubernetes definitions are written in YAML, making it a clean solution for defining complex applications.

You can use tools like [Kompose](https://github.com/kubernetes/kompose) to convert Docker Compose files to Kubernetes definitions, though you may need to adjust the output for pod-specific requirements.

---

## Podman Generate

Once you've manually created and configured a pod with all its containers, you can generate a Kubernetes YAML file that defines the entire setup.

### Generating YAML from a Running Pod

Use the `podman generate kube` command to create a YAML definition:

```bash
sudo podman generate kube my-pod >> my-pod.yaml
```

This creates a Kubernetes Pod manifest that can be version-controlled and shared.

### Cleaning Up Generated YAML

The generated YAML will include many environment variables that the container images can re-propagate. You may want to clean this up by removing unnecessary variables to avoid conflicts when rebuilding from scratch.

**Example cleaned-up YAML:**

```yaml
# Generation of Kubernetes YAML is still under development!
#
# Save the output of this file and use kubectl create -f to import
# it into Kubernetes.
#
# Created with podman-1.9.3
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: "2020-07-01T20:17:42Z"
  labels:
    app: my-pod
  name: my-pod
spec:
  containers:
  - name: wptest-web
    env:
    - name: WORDPRESS_DB_NAME
      value: wp
    - name: WORDPRESS_DB_HOST
      value: 127.0.0.1
    - name: WORDPRESS_DB_USER
      value: wordpress
    - name: WORDPRESS_DB_PASSWORD
      value: w0rdpr3ss
    image: docker.io/library/wordpress:latest
    ports:
    - containerPort: 80
      hostPort: 8080
      protocol: TCP
    resources: {}
    securityContext:
      allowPrivilegeEscalation: true
      capabilities: {}
      privileged: false
      readOnlyRootFilesystem: false
      seLinuxOptions: {}
    workingDir: /var/www/html
  - name: wptest-db
    env:
    - name: MYSQL_ROOT_PASSWORD
      value: myrootpass
    - name: MYSQL_USER
      value: wordpress
    - name: MYSQL_PASSWORD
      value: w0rdpr3ss
    - name: MYSQL_DATABASE
      value: wp
    image: docker.io/library/mariadb:latest
    resources: {}
    securityContext:
      allowPrivilegeEscalation: true
      capabilities: {}
      privileged: false
      readOnlyRootFilesystem: false
      seLinuxOptions: {}
    workingDir: /
status: {}
```

---

## Bring Up a Pod from the YAML

Once you have your pod definition in YAML format, you can bring it up using the `podman play kube` command:

```bash
sudo podman play kube ./my-pod.yaml
```

Verify the pod is running:

```bash
sudo podman pod ls
sudo podman ps
```

You can now access your applications through the mapped ports (e.g., `localhost:8080` in the example above).

### Benefits of This Approach

- **Version control**: Keep your pod definitions in Git
- **Reproducibility**: Easily recreate the exact same setup on different hosts
- **Portability**: Kubernetes definitions can be used across Podman and actual Kubernetes environments
- **Documentation**: YAML format is human-readable and self-documenting

---

## Security Considerations

When working with Podman pods, you may encounter security issues, particularly around SELinux. The guide recommends:

- Running pods as root if you encounter SELinux-related security problems
- Revisiting security configurations later to enable running as a standard user
- Understanding that pod security contexts differ from Docker container security contexts

---

## Conclusion

Migrating from Docker Compose to Podman pods may seem complex at first, but it offers several advantages:

1. **Native pod support**: Podman's pods are lightweight and efficient
2. **Kubernetes compatibility**: Your pod definitions work with Kubernetes
3. **Better for single-host deployments**: Simpler than full Kubernetes but more powerful than Docker Compose
4. **YAML-based configuration**: Clean, version-controllable definitions

The process involves:
- Creating pods and containers manually
- Using `podman generate kube` to create YAML definitions
- Cleaning up and refining the generated YAML
- Using `podman play kube` to deploy from YAML

This approach provides a smooth transition path from Docker Compose while embracing Kubernetes-compatible configurations.

---

## Additional Resources

- [Podman Documentation](https://podman.io/)
- [Kompose - Convert Docker Compose to Kubernetes](https://github.com/kubernetes/kompose)
- [Red Hat Developers - Podman and Containers](https://developers.redhat.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

**Originally written by Nathan Lager for Red Hat**  
*10-minute read | August 10, 2020*

Nathan Lager is a Technical Account Manager with Red Hat and an experienced sysadmin with 20 years in the industry. Learn more at [Red Hat](https://www.redhat.com/en/authors/nathan-lager).
