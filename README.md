# Taller Argo Rollouts: despliegue progresivo Canary y Blue-Green

Despliegue progresivo de una aplicación en Kubernetes (minikube) con Argo Rollouts, usando un recurso `Rollout` en lugar de un `Deployment`.

| Versión | Imagen | Color en pantalla |
|---|---|---|
| v1 | `argoproj/rollouts-demo:blue` | azul |
| v2 (Canary) | `argoproj/rollouts-demo:yellow` | amarillo |
| v2 (Blue-Green) | `argoproj/rollouts-demo:green` | verde |
| versión con fallo | `argoproj/rollouts-demo:bad-red` | rojo, con errores |

## Estructura

| Archivo | Qué hace |
|---|---|
| `namespace.yaml` | Namespace `taller-rollouts` |
| `canary/rollout.yaml` | Rollout Canary: 5 réplicas, pasos de 20% (20 → 40 → 60 → 80 → 100) con pausas |
| `canary/service.yaml` | Service NodePort `app-canary-svc` (30081) |
| `bluegreen/rollout.yaml` | Rollout Blue-Green con Service activo y de preview, promoción manual |
| `bluegreen/services.yaml` | Services `app-bluegreen-active` (30082) y `app-bluegreen-preview` (30083) |

## Pasos del Canary

| Paso | Tráfico a la versión nueva | Pausa |
|---|---|---|
| 1 | 20% (1 de 5 Pods) | indefinida: promoción manual |
| 2 | 40% | 2 minutos |
| 3 | 60% | 2 minutos |
| 4 | 80% | indefinida: promoción manual |
| 5 | 100% | — |

Sin un service mesh, el porcentaje se consigue con el número de Pods: 20% = 1 de 5.

## Instalación

```bash
minikube start
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts --server-side -f https://github.com/argoproj/argo-rollouts/releases/download/v1.10.0/install.yaml
brew install argoproj/tap/kubectl-argo-rollouts
kubectl apply -f namespace.yaml -f canary/ -f bluegreen/
```

Panel web de Argo Rollouts:

```bash
kubectl argo rollouts dashboard -p 3101
```

## Canary

```bash
# Publicar v2
kubectl argo rollouts set image app-canary app=argoproj/rollouts-demo:yellow -n taller-rollouts
# Ver el avance
kubectl argo rollouts get rollout app-canary -n taller-rollouts --watch
# Promoción manual (pasa a la siguiente etapa)
kubectl argo rollouts promote app-canary -n taller-rollouts
```

Rollback ante un problema:

```bash
kubectl argo rollouts set image app-canary app=argoproj/rollouts-demo:bad-red -n taller-rollouts
kubectl argo rollouts abort app-canary -n taller-rollouts      # corta el canary y vuelve todo a la versión estable
kubectl argo rollouts undo app-canary -n taller-rollouts       # vuelve a la revisión anterior
```

## Blue-Green

```bash
kubectl argo rollouts set image app-bluegreen app=argoproj/rollouts-demo:green -n taller-rollouts
kubectl argo rollouts promote app-bluegreen -n taller-rollouts   # preview -> active
kubectl argo rollouts undo app-bluegreen -n taller-rollouts      # rollback a la versión anterior
```
