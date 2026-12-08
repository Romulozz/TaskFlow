# TaskFlow

Aplicación de gestión de tareas con React, TypeScript, Express y PostgreSQL. El proyecto recorre un laboratorio de DevOps desde Docker Compose hasta Kubernetes en Minikube, con CI/CD y monitoreo en Prometheus y Grafana.

## Estado del proyecto

**Fases 0 a 5 completadas.** El alcance es un laboratorio local.

| Fase | Entrega verificada |
| --- | --- |
| 0 · Aplicación | CRUD de tareas desde la interfaz y persistencia en PostgreSQL. |
| 1 · Docker Compose | Imágenes propias, migración de la base y conservación de datos tras recrear los contenedores. |
| 2 · Docker Hub | Imágenes versionadas verificadas en AMD64 y ARM64 desde entornos limpios. |
| 3 · Kubernetes | Despliegue en Minikube con Services, Secrets, un Job de migración y volumen persistente. Se probaron una actualización y un rollback. |
| 4 · CI/CD | GitHub Actions valida los pull requests y publica ambas imágenes a partir de un tag de Git. |
| 5 · Observabilidad | Logs HTTP, contador e histograma del backend, Prometheus, dashboard en Grafana y una prueba de fallo y recuperación. |

### Validación de la Fase 2

El 28 de noviembre de 2026 se probó `compose.hub.yml` con las imágenes `1.0.0`, sin construir localmente. Cada ejecución usó un motor Docker temporal sin imágenes, contenedores ni volúmenes previos. Se utilizó Docker-in-Docker sobre Docker Desktop en un Mac Apple Silicon, con ejecución nativa de `arm64` y emulación de `amd64`.

| Plataforma | Migración desde un volumen vacío | Arranque de Nginx | Postman CLI |
|---|---|---|---|
| `linux/arm64` | Salida 0, tabla `tasks` vacía | Sin reinicios | 24 de 24 aserciones |
| `linux/amd64` | Salida 0, tabla `tasks` vacía | Sin reinicios | 24 de 24 aserciones |

Las pruebas comprobaron la disponibilidad de `/ready`, la entrega del frontend, el CRUD a través de Nginx y la persistencia de la misma tarea tras `docker compose down` y un nuevo arranque. Los manifiestos de Docker Hub contienen ambas plataformas. Para cada imagen, `1.0.0` y `latest` apuntaban al mismo índice al momento de la prueba.

## Arquitectura

### Docker Compose

```text
Navegador → localhost:8080 → frontend (Nginx:80)
                              ├── /       → archivos de dist
                              └── /api/   → backend:3000 → db:5432
                                                           └── volumen postgres-db

Orden de arranque: db healthy → migrate termina con código 0 → backend healthy → frontend
```

Frontend, backend y base comparten la red predeterminada de Compose. `migrate` usa la imagen del backend y ejecuta una tarea puntual. `Exited (0)` en ese servicio es el resultado correcto.

### Kubernetes en Minikube

```text
Navegador → Service frontend → Nginx → Service backend → Express → PostgreSQL → PV/PVC
Prometheus → http://backend:3000/metrics
Grafana → http://prometheus:9090
```

El Job `taskflow-migration` prepara el esquema antes de iniciar la aplicación. Los manifiestos fijan el frontend en `1.0.1`, el backend en `1.0.4` y la imagen del Job en `1.0.0`, que contiene la migración inicial.

## Iniciar con Docker Compose

Requiere Docker y Docker Compose; en macOS, Docker Desktop iniciado. No necesitas instalar Node.js ni PostgreSQL en el equipo para esta modalidad. Ejecuta los comandos desde la raíz del repositorio.

### 1. Configurar las variables locales

Crea un archivo `.env` en la raíz (no sobrescribas uno existente):

```dotenv
POSTGRES_PWD=REEMPLAZAR_POR_TU_CONTRASENA
POSTGRES_USER=postgres
POSTGRES_DB=taskflow
```

Compose utiliza este archivo para sustituir `${POSTGRES_PWD}`, `${POSTGRES_USER}` y `${POSTGRES_DB}` en el YAML. El ejemplo usa `postgres`; si eliges otro usuario, actualiza también `DATABASE_URL`.

Crea o ajusta `backend/.env`:

```dotenv
HOST=0.0.0.0
PORT=3000
DATABASE_URL=postgresql://postgres:REEMPLAZAR_POR_TU_CONTRASENA@db:5432/taskflow
CORS_ORIGIN=http://localhost:8080
```

Usa la misma contraseña y base en ambos archivos. Codifica los caracteres especiales de la contraseña para incluirlos en `DATABASE_URL`. La raíz `.env` sirve para la interpolación de Compose; `env_file: ./backend/.env` inyecta las variables en backend y migrate. No son intercambiables.

Ambos archivos están ignorados por Git. No subas credenciales ni las incorpores a las imágenes. Las variables `VITE_*` son públicas y se incorporan al compilar; nunca deben contener secretos.

Las variables de inicialización de PostgreSQL crean la base y el usuario cuando el volumen está vacío. Cambiarlas después no cambia automáticamente las credenciales de una base ya inicializada.

### 2. Validar y levantar

```sh
docker compose config --quiet
docker compose up --build
```

El healthcheck comprueba que PostgreSQL acepta conexiones. Después `migrate` ejecuta `npm run db:migrate:prod` y, si termina correctamente, se inicia el backend. El frontend espera una respuesta satisfactoria de `/ready`. La migración inicial crea `tasks` sin borrar datos existentes; no es todavía un sistema de migraciones versionadas para cambios futuros de esquema.

Abre **http://localhost:8080**. Para ejecutar en segundo plano, utiliza `docker compose up -d --build`.

### 3. Comprobar y diagnosticar

```sh
docker compose ps -a
docker compose logs --tail=50 db migrate backend frontend
curl --fail http://localhost:3000/ready
curl --fail http://localhost:8080/api/tasks
```

La segunda petición atraviesa Nginx y debe devolver JSON de la API. El CRUD y los cambios de estado, incluido arrastrar tarjetas, se confirman con el servidor antes de actualizar la interfaz.

Puertos publicados actualmente:

| Servicio | Equipo | Contenedor | Uso |
|---|---|---|---|
| Frontend | 8080 | 80 | Interfaz y proxy de la API |
| Backend | 3000 | 3000 | Diagnóstico directo |
| PostgreSQL | 5432 | 5432 | Cliente SQL como TablePlus |

Los mapeos actuales no se restringen a loopback. Este entorno es un laboratorio local sin autenticación; no se presenta como despliegue productivo. Para limitar el acceso al equipo, publica en `127.0.0.1`. Backend y base no necesitan publicar puertos para comunicarse internamente.

En TablePlus utiliza host `127.0.0.1`, puerto `5432`, el usuario de `POSTGRES_USER`, la base de `.env` y su contraseña local. Desde los contenedores, la base se alcanza mediante `db`, no `localhost`.

## Ejecutar las imágenes publicadas en Docker Hub

| Componente | Imagen usada por Compose |
|---|---|
| Backend y migraciones | `romulozz/taskflow-backend:1.0.0` |
| Frontend | `romulozz/taskflow-frontend:1.0.0` |
| PostgreSQL | `postgres:17-alpine` |

Repositorios: [backend](https://hub.docker.com/r/romulozz/taskflow-backend) y [frontend](https://hub.docker.com/r/romulozz/taskflow-frontend). Se publicaron `1.0.0` y `latest`; el Compose utiliza la versión explícita. No hace falta cambiar el código para asignar la primera versión a una imagen. `latest` es una etiqueta móvil, no una versión adicional.

`compose.hub.yml` no contiene `build`: permite arrancar con las imágenes publicadas, sin utilizar los Dockerfiles ni compilar. Sí necesita el archivo Compose y la configuración local `.env` y `backend/.env` descrita arriba.

Para cambiar del entorno de construcción local al de Docker Hub, desde la raíz:

```sh
docker compose -f docker-compose.yml down
docker compose -f compose.hub.yml config --quiet
docker compose -f compose.hub.yml pull
docker compose -f compose.hub.yml up -d
docker compose -f compose.hub.yml ps -a
```

No ejecutes ambos simultáneamente con los mismos puertos. Abre http://localhost:8080 y comprueba las tareas. Para diagnosticar o detener esta modalidad, indica siempre el archivo:

```sh
docker compose -f compose.hub.yml logs --tail=50 migrate backend frontend
docker compose -f compose.hub.yml down
```

**Diferencia de volúmenes:** el Compose de desarrollo declara el nombre fijo `postgres-db`. El archivo de Docker Hub omite ese nombre y utiliza un volumen con prefijo de proyecto, por ejemplo `taskflow_postgres-db`. Por tanto, puede presentar una base distinta de la anterior; no mueve ni elimina automáticamente sus datos. Solo será una base vacía si ese volumen no existía previamente. `down` sin `-v` conserva los datos de la modalidad utilizada.

Los textos preparados para las fichas de Docker Hub están en [docs/dockerhub](docs/dockerhub/README.md).

## Desplegar en Minikube

Requiere Docker, Minikube y `kubectl`. Ejecuta los comandos desde la raíz del repositorio.

### 1. Preparar el clúster y los Secrets

```sh
minikube start -p minikube --driver=docker
```

En un clúster nuevo con un volumen de PostgreSQL vacío, genera una contraseña hexadecimal con `openssl` y crea los dos Secrets requeridos. Si ya tienes PostgreSQL inicializado, conserva las credenciales asociadas a ese volumen. El usuario `postgres` y la base `taskflow` coinciden con el [ConfigMap de PostgreSQL](k8s/postgres-config.yml).

```sh
taskflow_pg_password=$(openssl rand -hex 24)
printf 'POSTGRES_PASSWORD=%s\n' "$taskflow_pg_password" |
  kubectl --context=minikube -n default create secret generic postgres-secret --from-env-file=/dev/stdin
printf 'DATABASE_URL=postgresql://postgres:%s@postgres-service:5432/taskflow\n' "$taskflow_pg_password" |
  kubectl --context=minikube -n default create secret generic backend-secret --from-env-file=/dev/stdin
unset taskflow_pg_password
```

### 2. Levantar PostgreSQL, ejecutar la migración y desplegar la aplicación

```sh
kubectl --context=minikube -n default apply -f k8s/postgres-config.yml \
  -f k8s/postgres-pv.yml -f k8s/postgres-pvc.yml -f k8s/postgres.yml
kubectl --context=minikube -n default wait --for=jsonpath='{.status.phase}'=Bound pvc/postgres-pvc --timeout=120s
kubectl --context=minikube -n default rollout status deployment/postgres-deployment --timeout=120s

kubectl --context=minikube -n default apply -f k8s/migration-job.yml
kubectl --context=minikube -n default wait --for=condition=complete job/taskflow-migration --timeout=300s

kubectl --context=minikube -n default apply -f k8s/backend.yml -f k8s/frontend.yml
kubectl --context=minikube -n default rollout status deployment/backend-deployment --timeout=120s
kubectl --context=minikube -n default rollout status deployment/frontend-deployment --timeout=120s
kubectl --context=minikube -n default port-forward service/frontend 8081:80
```

Con el túnel activo, abre `http://127.0.0.1:8081/`. En otra terminal, comprueba la API a través de Nginx con `curl -fsS http://127.0.0.1:8081/api/tasks`. En una base nueva devuelve `[]`.

## CI/CD con GitHub Actions

- [CI](.github/workflows/ci.yml) instala las dependencias con `npm ci`, compila frontend y backend y ejecuta las pruebas automatizadas en los pull requests hacia `main`. Usa Node.js 24 en Ubuntu 24.04.
- [Publicación](.github/workflows/publish.yml) toma un tag `vX.Y.Z`, vuelve a ejecutar CI y publica las imágenes `X.Y.Z` de ambos componentes en Docker Hub para `linux/amd64` y `linux/arm64`. [Ejecución de `v1.0.4`](https://github.com/Romulozz/TaskFlow/actions/runs/48173390980)
- Para actualizar Minikube, elige la imagen publicada en el manifiesto correspondiente, aplica el archivo y comprueba el despliegue con `kubectl rollout status`.

## Observabilidad en Minikube

```sh
kubectl --context=minikube -n default apply -f k8s/prometheus-config.yml -f k8s/prometheus.yml
kubectl --context=minikube -n default rollout status deployment/prometheus-deployment --timeout=120s
kubectl --context=minikube -n default apply -f k8s/grafana-config.yml -f k8s/grafana.yml
kubectl --context=minikube -n default rollout status deployment/grafana-deployment --timeout=120s
kubectl --context=minikube -n default port-forward service/grafana 3001:3000
```

Abre `http://127.0.0.1:3001` e inicia sesión en Grafana. En el primer ingreso de una instalación nueva, el usuario y la contraseña iniciales son `admin`. Grafana pide cambiar la contraseña al entrar. [Inicio de sesión en Grafana](https://grafana.com/docs/grafana/latest/setup-grafana/sign-in-to-grafana/)

En **Explore**, elige la fuente **Prometheus** y ejecuta `up{job="taskflow-backend"}`. El valor `1` confirma que Prometheus pudo leer `/metrics`. La fuente se aprovisiona desde el [ConfigMap de Grafana](k8s/grafana-config.yml), y el [ConfigMap de Prometheus](k8s/prometheus-config.yml) programa lecturas cada 15 segundos.

Consulta los logs HTTP del backend con este comando.

```sh
kubectl --context=minikube -n default logs deployment/backend-deployment --since=2m
```

Cada respuesta completada genera un log JSON con método, ruta, código HTTP y duración. El backend expone `http_requests_total` y `http_request_duration_seconds` en `/metrics`.

### Dashboard de TaskFlow

Crea tres paneles **Time series**, elige la fuente **Prometheus** y ejecuta las consultas en modo **Range**.

#### Peticiones por segundo

```promql
sum(rate(http_requests_total{job="taskflow-backend", route=~"/api/tasks(/:id)?"}[5m]))
```

#### Errores del backend (%)

Selecciona la unidad **Percent (0-100)**.

```promql
100 * (
  sum(rate(http_requests_total{
    job="taskflow-backend", route=~"/api/tasks(/:id)?", status=~"5.."
  }[5m])) or vector(0)
) / (
  sum(rate(http_requests_total{job="taskflow-backend", route=~"/api/tasks(/:id)?"}[5m])) > 0
)
```

#### Latencia p95 del backend

Selecciona la unidad **Milliseconds (ms)**.

```promql
1000 * histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket{
    job="taskflow-backend", route=~"/api/tasks(/:id)?"
  }[5m]))
)
```

Usa un rango de **Last 15 minutes** y recarga TaskFlow para generar tráfico. Prometheus y Grafana usan volúmenes `emptyDir` para este laboratorio. Si se reemplaza el pod de Prometheus, se reinicia el historial de métricas. Si se reemplaza el de Grafana, su fuente de datos se carga desde el ConfigMap y los paneles se pueden recrear con la tabla anterior.

### Validación de la fase final

El 8 de diciembre de 2026 se probó una caída controlada de PostgreSQL en Minikube. El backend registró `503` en `/ready` y `500` en `/api/tasks`. Prometheus observó `up: 1 → 0 → 1`. Tras restaurar PostgreSQL, `/api/tasks` volvió a `200` y devolvió la misma tarea. El PVC continuó enlazado.

## Persistencia y limpieza

```sh
docker compose down
docker compose up -d
```

`down` elimina contenedores y red, pero conserva el volumen `postgres-db`. Se confirmó manualmente que las tareas reaparecen tras este ciclo.

**`docker compose down -v` elimina el volumen y los datos.** No lo uses para reiniciar normalmente ni para solucionar errores. Prueba bases vacías en un entorno aislado. El volumen tiene un nombre explícito, por lo que cambiar solo el nombre del proyecto Compose no basta para aislarlo.

En Minikube, PostgreSQL usa `postgres-pvc`, enlazado a un volumen `hostPath` del nodo. Para pausar el laboratorio, cierra los túneles con `Ctrl+C` y ejecuta `minikube stop -p minikube`.

## Problemas resueltos

### Backend reiniciándose por tablas faltantes

PostgreSQL creaba la base, pero la tabla de tareas aún no existía. `depends_on` en forma corta no esperaba disponibilidad ni migraciones. Se añadieron un healthcheck, el servicio `migrate` y las condiciones `service_healthy` y `service_completed_successfully`.

### Frontend sin conexión a la API

El proxy de Vite no se incluye en `dist`. Nginx ahora reenvía `/api/` a `http://backend:3000`, conservando el prefijo. Su configuración está en `frontend/nginx/nginx.conf` y se copia a la imagen.

En el primer arranque con un volumen vacío, Nginx podía iniciarse antes del backend y fallar al resolver su nombre. Compose ahora espera a que el backend responda en `/ready` antes de iniciar el frontend.

### Contenedor con una imagen anterior

El usuario detectó que el contenedor seguía usando una imagen que no incluía el archivo de Nginx. Reconstruir y recrear el frontend resolvió el problema:

```sh
docker compose up -d --build frontend
```

Reiniciar un contenedor no incorpora cambios en archivos copiados con `COPY`. El usuario confirmó después el funcionamiento de la interfaz y todas las operaciones de tareas.

## Desarrollo y pruebas fuera de contenedores

Usa Node.js 24, la misma versión principal que ejecuta CI, e instala las dependencias de ambas carpetas.

```sh
npm ci --prefix frontend
npm ci --prefix backend
npm run build --prefix frontend
npm run build --prefix backend
npm test --prefix backend
```

Las pruebas usan una base PGlite temporal. Incluyen CRUD, validaciones, persistencia tras reabrir la base, formato y conteo de métricas Prometheus e integración del cliente HTTP con Vite y Express. La construcción Docker del backend ejecuta `test:backend` dentro del contexto del backend.

Para desarrollar únicamente el frontend con Vite mientras backend y db siguen en Compose:

```sh
npm run dev --prefix frontend
```

Abre `http://localhost:5173`. Vite reenvía `/api` a `127.0.0.1:3000`. Si ejecutas también el backend fuera de Docker, detén el backend del contenedor para liberar el puerto y utiliza una conexión a `127.0.0.1:5432`, no a `db`. No sobrescribas la configuración destinada a Compose sin conservarla.

Las tareas antiguas de la primera versión en localStorage no se importan automáticamente; PostgreSQL es la fuente de datos actual.

Más detalles: [backend](backend/README.md), [frontend](frontend/README.md) y [contrato OpenAPI](backend/openapi.json).
