# asistencia-k8s

Manifiestos de Kubernetes de la **app de asistencia con QR**. ArgoCD lee este repo (GitOps): lo que está en `main` es lo que corre en el clúster.

- Código de la app: [`asistencia-app`](https://github.com/Vortex-cloud1997/asistencia-app)
- Orden de ArgoCD: `vortex-platform/argocd/asistencia-app.yaml`

## Qué se despliega

Todo en el namespace `asistencia`:

| Archivo | Recurso | Para qué |
|---|---|---|
| `namespace.yaml` | Namespace | Lo crea ArgoCD en el primer sync |
| `deployment.yaml` | Deployment `asistencia-app` | Quarkus (API + páginas), 1 réplica |
| `service.yaml` | Service `asistencia-app` | Puerto 80 → 8080 del pod |
| `ingress.yaml` | Ingress | `/asistencia` → la app (Traefik) |
| `postgres-statefulset.yaml` | StatefulSet `asistencia-postgres` | PostgreSQL 17 con un disco propio de 1 GiB (`datos-asistencia-postgres-0`) |
| `postgres-service.yaml` | Service `asistencia-postgres` (headless) | Nombre DNS estable: `asistencia-postgres:5432` |

```
Ingress /asistencia ─▶ Service asistencia-app ─▶ Deployment (Quarkus)
                                                     │ JDBC
       Service asistencia-postgres (headless) ─▶ StatefulSet asistencia-postgres-0 ─▶ PVC 1 GiB
```

## Nombres y etiquetas

Se siguen las [etiquetas recomendadas de Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/):

| Etiqueta | asistencia-app | asistencia-postgres |
|---|---|---|
| `app.kubernetes.io/name` (el software) | `asistencia-app` | `postgresql` |
| `app.kubernetes.io/instance` (esta instancia, única) | `asistencia-app` | `asistencia-postgres` |
| `app.kubernetes.io/component` | `api` | `database` |
| `app.kubernetes.io/part-of` | `asistencia` | `asistencia` |

Los selectores usan `instance` (única). Los recursos llevan el prefijo `asistencia-` para agruparse en `kubectl get` y no chocar si el namespace se comparte.

## Secrets (a mano, nunca en Git)

Los Secrets de Kubernetes solo están en base64, no cifrados: por eso **no van en este repo**. Se crean una sola vez en el servidor, después de que ArgoCD cree el namespace:

```shell
# Usuario, contraseña y base de PostgreSQL (la app usa las mismas)
sudo k3s kubectl -n asistencia create secret generic asistencia-db \
  --from-literal=POSTGRES_USER=asistencia \
  --from-literal=POSTGRES_PASSWORD="$(head -c 24 /dev/urandom | base64)" \
  --from-literal=POSTGRES_DB=asistencia

# Secreto que firma las cookies de sesión
sudo k3s kubectl -n asistencia create secret generic asistencia-app \
  --from-literal=ASISTENCIA_SESION_SECRETO="$(head -c 48 /dev/urandom | base64)"
```

Mientras no existan, los pods quedan en `CreateContainerConfigError` y arrancan solos apenas se crean.

> Pendiente: pasar estos Secrets a Git de forma segura (Sealed Secrets o External Secrets), como en una empresa.

## Comprobar

```shell
sudo k3s kubectl -n asistencia get pods,pvc,svc,ingress
sudo k3s kubectl -n asistencia logs deploy/asistencia-app
curl -s https://p20.nebulosa-ruffe.ts.net/asistencia/q/health
```

## Avisos del prototipo

- **Los datos se borran al reiniciar la app** (`drop-and-create` + `import.sql`). El disco de PostgreSQL se conserva, pero las tablas se recrean. Antes de producción: migraciones con Flyway.
- **Imagen:** el pipeline de `asistencia-app` abre un PR aquí con el SHA nuevo; al hacer merge, ArgoCD despliega.
- **RAM:** app con límite de 384 Mi (heap ≈ 35%) y PostgreSQL con 256 Mi.
