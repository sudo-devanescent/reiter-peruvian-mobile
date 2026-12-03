# Contenerización de Reiter_Peruvian_Berry — propuesta

Repositorio clonado con `git clone --depth 1` (commit 2d6c4af, 83 ficheros). Destino: pruebas (Podman local y k3s).

## 1. Hallazgos (Fase 1)

Verificado = leído en el código o comprobado ejecutando. Supuesto = no se puede saber desde el repo.

| Aspecto | Hallazgo | Fuente | Estado |
|---|---|---|---|
| Lenguaje / framework | Python + FastAPI, Uvicorn; inferencia con Ultralytics YOLO | `backend/requirements.txt`, `backend/app/main.py` | Verificado |
| Versión de runtime | Python 3.10–3.12 (no 3.13+); el script usa 3.12. No hay `.python-version` ni `pyproject.toml` | `README.md`, `backend/iniciar_servidor.ps1` | Verificado |
| Gestor de dependencias | pip + `requirements.txt`; se añade `backend/constraints.txt` con 44 pins (sin torch/torchvision). `ultralytics>=8.3.0` resolvió a 8.4.226; el par CPU final es torch 2.14.1 + torchvision 0.29.1 (torchvision 0.29.2 no existe en el índice CPU) | `backend/requirements.txt`, `backend/constraints.txt`; `pip install --dry-run`, build real | Verificado |
| Conflicto OpenCV | ultralytics arrastra `opencv-python` y el proyecto pide `opencv-python-headless`: ambos instalan `cv2` | `pip --dry-run`, METADATA de ultralytics | Verificado |
| Procesos | Uno solo: `uvicorn app.main:app --host 0.0.0.0 --port 8000`. Sin workers, planificadores ni colas | `iniciar_servidor.ps1`, `README.md`, código de `app/` | Verificado |
| Concurrencia | Modelo en memoria con `threading.Lock`; SQLite (un escritor). Obliga a 1 worker y 1 réplica | `app/detector.py`, `app/db.py` | Verificado |
| Dependencias externas | Ninguna: ni BD externa, ni caché, ni broker, ni servicios de terceros | `app/*.py` | Verificado |
| Estado en disco | `data/inspections.db` (SQLite), `uploads/original/` y `uploads/annotated/` (imágenes), `models/best.pt` (no está en el repo: gitignored) | `app/db.py`, `app/main.py`, `app/detector.py`, `.gitignore` | Verificado |
| Configuración | Variables `CONF_THRESHOLD` (0.35), `IMG_SIZE` (640, debe coincidir con el entrenamiento), `MODEL_PATH` (`models/best.pt`, relativa al directorio de trabajo) | `app/detector.py` | Verificado |
| Secretos | Ninguno. Sin autenticación; CORS abierto (`*`) | `app/main.py`, `README.md` | Verificado |
| Puertos / salud | 8000. `GET /health` no carga el modelo (carga perezosa en la primera detección). `/` sirve el dashboard, `/docs` la API | `app/main.py` | Verificado (arrancado) |
| Pasos previos | `db.init_db()` y `mkdir uploads/*` se ejecutan al importar. Sin migraciones ni seed | `app/main.py`, `app/db.py` | Verificado |
| Dockerfile / compose / CI | No existen | listado completo del repo | Verificado |
| Móvil | App Flutter cliente; no se contenedoriza. URL por defecto `http://10.0.2.2:8000`, tráfico HTTP en claro habilitado | `mobile/lib/api_service.dart`, `AndroidManifest.xml` | Verificado |
| Inferencia en CPU | El código no fija `device`; se asume destino sin GPU | `app/detector.py` | Supuesto |
| Recursos (250m/768Mi → 2 CPU/3Gi) | Estimación para YOLO11s a 640 px en CPU; no medida | — | Supuesto |

Nota de licencia (del propio README): Ultralytics es AGPL-3.0; revisar antes de uso comercial cerrado.

## 2. Arquitectura propuesta

**Un único contenedor** (`reiter-api`) en un Deployment de 1 réplica con estrategia `Recreate`, y tres volúmenes persistentes:

| Volumen | Ruta | Contenido |
|---|---|---|
| `reiter-data` | `/app/data` | base SQLite |
| `reiter-uploads` | `/app/uploads` | fotos originales y anotadas |
| `reiter-models` | `/app/models` | `best.pt` (se copia aparte) |
| `emptyDir` | `/tmp` | caché/config de ultralytics y matplotlib (rootfs de solo lectura) |

Por qué uno: la app ya es un solo proceso que sirve API, dashboard estático e inferencia; no hay nada que separar sin tocar código.

Alternativas descartadas:

- **Nginx para el dashboard + contenedor API.** El dashboard es un único `index.html` que llama a rutas relativas (`/api/...`); un segundo contenedor solo añade CORS/proxy sin beneficio.
- **Worker de inferencia separado con cola.** La inferencia es síncrona dentro de la petición (`/api/detect`); requeriría reescribir el flujo.
- **PostgreSQL en StatefulSet propio.** `app/db.py` usa `sqlite3` directamente; migrar es un cambio de código, no de despliegue. SQLite sobre un PVC local es correcto para pruebas.
- **Varias réplicas.** SQLite admite un solo escritor y los PVC son RWO.
- **Modelo dentro de la imagen.** Acopla la imagen a una versión de `best.pt` y obliga a reconstruir al reentrenar. Un ConfigMap no sirve (límite de 1 MiB).
- **Contenerizar la app Flutter.** Es un cliente móvil, no un servicio.

Decisiones del Containerfile: base `python:3.12-slim-bookworm` (glibc; los wheels de torch/opencv no sirven en Alpine); multi-stage con venv copiado; PyTorch solo-CPU (evita varios GB de CUDA); `opencv-python` retirado para dejar solo el headless (sin libGL); usuario 10001 no root; sin secretos ni modelo en la imagen; capa de torch primero, luego requirements, luego código (caché); `constraints.txt` con 44 pins; el par CPU final es torch 2.14.1 + torchvision 0.29.1.

Variante k3s (`reiter-k3s.yaml`): solo añade `Service` (80→8000) e `Ingress` de Traefik sin `host` (accesible por IP del nodo desde el celular). Los PVC usan la StorageClass por defecto de k3s (`local-path`) sin cambios. La separación de la BD en un StatefulSet **no se incluye**: no hay BD separable hasta que `db.py` migre a PostgreSQL.

## 3. Qué se validó y qué no

Validado en entorno real (3 dic 2026; Podman 6.2.1, cliente k3s v1.37.2):

- `podman build --no-cache -t localhost/reiter-api:0.1.0 -f backend/Containerfile backend/`: correcto en 168 s. Smoke test del Containerfile OK: `cv2 5.1.0`, torch 2.14.1+cpu, torchvision 0.29.1+cpu, ultralytics 8.4.226, numpy 2.5.5. Imagen de 1.64 GB (venv 1.5 GB; torch 769 MB).
- `pip list` muestra solo `opencv-python-headless 5.1.0.95` e `import cv2` funciona sin libGL. `pip check` avisa de que ultralytics declara `opencv-python` (solo metadato de dependencia); no afecta al runtime.
- `hadolint` sin avisos y `kubeconform -strict -kubernetes-version 1.37.2`: 7/7 recursos válidos en los dos ficheros.
- `podman run` con `--read-only`, UID 10001, `--cap-drop ALL`, `no-new-privileges` y volúmenes vacíos: `/health` 200, `/` 200 (dashboard), `/api/stats` 200 y probe exec rc=0. La escritura fuera de los volúmenes falla con `Read-only file system`; `/tmp` es escribible; `/api/detect` da 400 con un archivo no imagen y 500 claro sin `best.pt`; SQLite se crea en el volumen con dueño 10001.
- `podman kube play --publish 8000:8000 k8s/reiter.yaml`: pod y contenedor arriba, UID 10001, rootfs ro, `CapEff=0`, variables del ConfigMap, liveness traducida a healthcheck y en estado `healthy`. Persistencia comprobada: un archivo en `/app/uploads` y la BD sobreviven a `podman kube down` (sin `--force`) y a un nuevo `kube play`; `kube down --force` elimina pod y volúmenes.
- Los volúmenes nombrados de Podman heredan `10001:10001` de los directorios de la imagen al crearse. `reiter-models` quedó `root:root`, pero solo se lee (el modelo se copia con `podman cp`); no hizo falta chown manual.

**No validado / pendiente de intervención manual:**

- **k3s**: sin `sudo` no se pudo importar la imagen ni crear el namespace; la validación es solo estática (`kubeconform`). Pasos exactos en `docs/COMANDOS.md` §3.
- **Inferencia real**: no hay `best.pt` en el entorno (solo `backend/models/.gitkeep`); no se ha ejecutado YOLO ni la escritura de imágenes anotadas. No se sustituye por un modelo genérico. Con imagen válida y sin modelo, `/api/detect` devuelve el 500 esperado.
- Recursos 250m/768Mi → 2 CPU/3Gi: estimados; no hay medición de inferencia. `podman stats` en reposo: 47.63 MB (la primera muestra de CPU no es fiable).
- El comportamiento de los PVC `local-path` y `fsGroup` en k3s no se ha ejecutado.

Si el rootfs de solo lectura bloquea una escritura durante la inferencia, orden de fallback: (1) redirigir la caché a `/tmp` con `YOLO_CONFIG_DIR`, `MPLCONFIGDIR`, `XDG_CACHE_HOME`/`FONTCONFIG_PATH`; (2) montar un `emptyDir` en la ruta concreta; (3) solo como último recurso, quitar `readOnlyRootFilesystem` documentando el error exacto.

## 4. Ruta a producción (fuera del alcance de pruebas)

PostgreSQL en StatefulSet propio (requiere reescribir `db.py`), autenticación y TLS (Traefik + cert-manager), almacenamiento de imágenes en objeto o PVC con retención, NetworkPolicy, y un registro de imágenes en lugar de `podman save`.
