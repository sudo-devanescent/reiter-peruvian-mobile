# Comandos

Los ficheros ya están en el repo: `backend/Containerfile`, `backend/.containerignore`,
`backend/constraints.txt`, `k8s/reiter.yaml` y `k8s/reiter-k3s.yaml`. Ejecuta los comandos desde la raíz.

Necesitas `best.pt` (el modelo entrenado; no está en el repo ni en la imagen).

## 1. Construir la imagen

```bash
podman build -t localhost/reiter-api:0.1.0 -f backend/Containerfile backend/
```

## 2. Ejecutar con podman kube play

```bash
podman kube play --publish 8000:8000 k8s/reiter.yaml

# copiar el modelo al volumen (la app arranca sin él; /health responde y /api/detect da 500 hasta que esté)
podman cp ./best.pt reiter-api-pod-api:/app/models/best.pt
# alternativa si podman cp falla:
# podman run --rm --user 0 --entrypoint cp -v reiter-models:/app/models -v "$PWD/best.pt:/in/best.pt:ro,Z" \
#   localhost/reiter-api:0.1.0 /in/best.pt /app/models/best.pt

curl http://localhost:8000/health        # dashboard: http://localhost:8000
podman logs -f reiter-api-pod-api
```

Limpiar:

```bash
podman kube down k8s/reiter.yaml            # borra el pod, CONSERVA los volúmenes (datos y modelo)
podman kube down --force k8s/reiter.yaml    # borra también los volúmenes (se pierden BD, fotos y modelo)
podman rmi localhost/reiter-api:0.1.0
```

## 3. Desplegar en k3s

Pasar la imagen (opción A, sin registro):

```bash
podman save -o reiter-api-0.1.0.tar localhost/reiter-api:0.1.0
sudo k3s ctr images import reiter-api-0.1.0.tar
sudo k3s ctr images ls | grep reiter-api     # el nombre debe ser localhost/reiter-api:0.1.0
```

Opción B, con registro:

```bash
podman tag localhost/reiter-api:0.1.0 registry.ejemplo.com/reiter/reiter-api:0.1.0
podman push registry.ejemplo.com/reiter/reiter-api:0.1.0
# cambiar `image:` en k8s/reiter.yaml; si es privado, configurar /etc/rancher/k3s/registries.yaml o imagePullSecrets
```

Desplegar (si `kubectl` no está configurado: `export KUBECONFIG=/etc/rancher/k3s/k3s.yaml` o usar `sudo k3s kubectl`):

```bash
kubectl create namespace reiter
kubectl -n reiter apply -f k8s/reiter.yaml -f k8s/reiter-k3s.yaml
kubectl -n reiter rollout status deploy/reiter-api

POD=$(kubectl -n reiter get pod -l app=reiter-api -o jsonpath='{.items[0].metadata.name}')
kubectl -n reiter cp ./best.pt "$POD":/app/models/best.pt

curl http://IP-DEL-NODO/health           # puerto 80 por Traefik
kubectl -n reiter logs deploy/reiter-api
```

En la app móvil (Ajustes): `http://IP-DEL-NODO`.

Limpiar:

```bash
kubectl -n reiter delete deploy/reiter-api      # conserva los PVC (datos y modelo)
kubectl delete namespace reiter                 # borra todo, incluidos los PVC (local-path los elimina con sus datos)
sudo k3s ctr images rm localhost/reiter-api:0.1.0
```
