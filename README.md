# TP09 — Kubernetes: Pods, Deployments y Services

## Arquitectura

Namespace: devops-portfolio
- Deployment: postgres  (1 replica)  - ClusterIP  :5432
- Deployment: backend   (2 replicas) - ClusterIP  :5000
- Deployment: frontend  (2 replicas) - NodePort   :30080

## Recursos Kubernetes usados

| Recurso                 | Para que sirve                           |
|-------------------------|------------------------------------------|
| Namespace               | Aislar todos los recursos del proyecto   |
| Secret                  | Credenciales de Postgres en base64       |
| ConfigMap               | Variables de entorno no sensibles        |
| PersistentVolumeClaim   | Almacenamiento persistente para DB       |
| Deployment              | Gestion declarativa de pods y replicas   |
| Service ClusterIP       | Comunicacion interna entre pods          |
| Service NodePort        | Exposicion al exterior del cluster       |
| initContainer           | Esperar a que Postgres este listo        |
| readinessProbe          | Verificar que el pod esta listo          |
| livenessProbe           | Reiniciar pod si esta colgado            |
| resources               | Limites de CPU y memoria por pod         |

## Deploy

    bash scripts/deploy.sh

## Verificar

    bash scripts/verificar.sh
    kubectl get all -n devops-portfolio

## Comandos utiles

    # Escalar backend a 3 replicas
    kubectl scale deployment backend --replicas=3 -n devops-portfolio

    # Ver logs en tiempo real
    kubectl logs -l app=backend -n devops-portfolio -f

    # Rollback
    kubectl rollout undo deployment/backend -n devops-portfolio
