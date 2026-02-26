# Fleet Management – Kubernetes Deployment

## Description
Ce projet consiste à déployer une application de **suivi de flotte de véhicules basée sur des microservices** sur un **cluster Kubernetes**.  
L'application est conteneurisée avec **Docker** puis orchestrée avec **Kubernetes** afin d'assurer la scalabilité et la persistance des données.

## Technologies
- Docker
- Kubernetes
- YAML
- MongoDB

## Architecture
L’application est composée de plusieurs microservices :

- API Gateway
- Position Tracker
- Position Simulator
- Queue Service
- Web Application
- MongoDB (base de données)

Chaque service est déployé via des **Kubernetes Deployments et Services**.

## Déploiement

Appliquer les manifestes Kubernetes :

```bash
kubectl apply -f .
```

## Vérifier les pods :

```bash

kubectl get pods .
```
## Vérifier les services :

```bash
kubectl get services .
```
