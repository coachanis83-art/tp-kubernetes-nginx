# TP9 Kubernetes : Déploiement d'une app NGINX

## Tâche 1 : Installation
- kubectl et minikube installés
- Cluster démarré avec `minikube start --driver=docker`
- `kubectl get nodes` : le nœud minikube est Ready

## Tâche 2 : Exploration du cluster
- 4 namespaces par défaut : default, kube-system, kube-public, kube-node-lease
- `kubectl get all` ne montre que le service kubernetes

## Tâche 3 : Déploiement NGINX
- Fichiers : manifests/deployment-nginx.yaml et manifests/service-nginx.yaml
- Deployment avec 2 replicas, service de type NodePort (30080)

## Tâche 4 : Auto-guérison et scalabilité
- Un pod supprimé est recréé automatiquement
- `kubectl scale` permet de passer de 2 à 5 replicas

## Tâche 5 : Namespace
- Création du namespace demo-nginx
- Déploiement de NGINX dans ce namespace
- Remarque : le nodePort 30080 est unique pour tout le cluster, il a fallu supprimer
  le service du namespace default avant de créer celui de demo-nginx