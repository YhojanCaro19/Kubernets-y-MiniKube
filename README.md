# Kubernetes y Minikube

Proyecto de práctica para aprender los conceptos básicos de Kubernetes usando Minikube en local (macOS, chip Apple Silicon).

## Requisitos previos

- Docker Desktop instalado y corriendo
- kubectl (arm64)
- minikube (arm64)

## Instalación

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl"
sudo install kubectl /usr/local/bin/kubectl

# minikube
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-darwin-arm64
sudo install minikube-darwin-arm64 /usr/local/bin/minikube
```

## Levantar el clúster

```bash
minikube start --driver=docker
```

## Archivos del proyecto

- `pod.yaml` — Pod simple corriendo nginx.
- `deployment.yaml` — Deployment con 3 réplicas de nginx (`app: nginx`).
- `service.yaml` — Service tipo `NodePort` que expone nginx en el puerto `30080`.

## Comandos usados

```bash
# Aplicar recursos
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Ver estado
kubectl get pods
kubectl get pods --show-labels
kubectl get deployments
kubectl get services
kubectl cluster-info

# Entrar a un contenedor
kubectl exec -it nginx -- /bin/bash

# Exponer el service
minikube service mi-servicio-nginx --url

# Actualizar la imagen del deployment
kubectl set image deployment/nginx-deployment nginx=nginx:1.26

# Revertir a la versión anterior
kubectl rollout undo deployment/nginx-deployment
```


## Autor

Yhojan Andres Caro Gonzalez