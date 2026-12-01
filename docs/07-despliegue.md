# 7. Despliegue

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: qué hace falta para que *otras personas*, desde su propio
> navegador, puedan hacer esa pregunta.

## Lo que cambia al salir de tu computador

En local, todo vive en `localhost`. Publicar implica que **el navegador de
cada visitante** debe alcanzar cada pieza:

| Pieza | En local | Publicado |
|---|---|---|
| La app (HTML + JSON) | `http://localhost:8000` | GitHub Pages o Kubernetes, con **HTTPS** |
| Servidor MCP | `http://localhost:8001/mcp` | URL pública con **HTTPS** |
| Catálogo STAC (`catalog`) | `http://172.191.168.255:8082/` | URL con **HTTPS** |
| COG / PMTiles | URLs públicas | Igual (ya son públicas) |
| LLM | API key del usuario | API key del usuario, o proxy con clave del servidor |

> ⚠️ **Dos bloqueos con la configuración actual:**
>
> 1. **`localhost` es el computador de quien abre la página**, no el tuyo. Con
>    `"mcp_url": "http://localhost:8001/mcp"`, un visitante solo tendría datos
>    si corre su propio servidor.
> 2. **Una página servida por HTTPS no puede pedir recursos por HTTP** (el
>    navegador lo bloquea como *mixed content*). El catálogo
>    `http://172.191.168.255:8082/` se bloquearía y, como la app siempre
>    descarga el catálogo raíz, **la app no cargaría**.
>
> Antes de publicar: servidor MCP y catálogo STAC en HTTPS, y actualizar
> `mcp_url` y `catalog` en `layers-input.json`.

## Publicar el servidor MCP

El servidor no trae autenticación propia y la tool `query` ejecuta SQL DuckDB
arbitrario: puede leer cualquier archivo al que tenga acceso el proceso y
escribir con `COPY`. Para exponerlo:

- **Córrelo aislado** (contenedor o usuario sin privilegios) con acceso solo a
  `data/` y `tiles/`, sin otros secretos en el entorno.
- **Ponlo detrás de un proxy inverso con HTTPS** (nginx, Caddy, el ingress de
  Kubernetes). El servidor escucha en `HOST`/`PORT`; con un proxy delante,
  `HOST=0.0.0.0` dentro del contenedor.
- **Configura `PUBLIC_URL`** con la URL pública (p. ej.
  `https://geo-mcp.ejemplo.org`), para que `register_hex_tiles` devuelva URLs
  de `/tiles/…` que el navegador pueda alcanzar.
- **Postgres solo con un rol de solo lectura** (`PG_DSN`).
- Si los datos no son públicos, restringe el acceso en el proxy (red interna,
  autenticación).

## Opción A — GitHub Pages

La forma más simple: la app es estática y cada visitante usa su propia API
key (modo BYOK, `"user_provided": true`).

1. En GitHub: **Settings → Pages → Source → GitHub Actions**.
2. El flujo [`.github/workflows/gh-pages.yml`](../.github/workflows/gh-pages.yml)
   ya existe: publica el repositorio en cada push a `main`.
3. Verifica que `mcp_url` y `catalog` sean HTTPS y públicos (ver arriba).

Ventajas: gratis, sin servidores. Desventajas: cada persona necesita su propia
API key.

## Opción B — Kubernetes

Útil cuando no se quiere pedir API key a las personas: un proxy nginx agrega la
clave del LLM del lado del servidor y el navegador nunca la ve.

Los manifiestos de [`k8s/`](../k8s/) **son los de la plantilla original** (la
app `padus` de boettiger-lab en la infraestructura NRP) y **no están adaptados
a este proyecto**. Antes de usarlos hay que cambiar:

| Archivo | Qué cambiar |
|---|---|
| todos | `name: padus`, `app: padus` y `namespace: biodiversity` por los nuestros |
| `deployment.yaml` | URL del `git clone` (hoy `boettiger-lab/geo-agent-template`) por este repo; agregar `cp` de `coberturas-stac.json`; `MCP_SERVER_URL` |
| `configmap.yaml` | Modelos y endpoint del LLM (hoy, el proxy de NRP) |
| `configmap.yaml` (nginx) | `proxy_pass` al proveedor de LLM que usemos |
| `ingress.yaml` | Host (`padus.nrp-nautilus.io`) y clase de ingress |
| secreto | `kubectl create secret generic <nombre> --from-literal=proxy-key=…` |

Cómo funciona:

1. Un *init container* clona el repo y copia `index.html`,
   `layers-input.json` y `system-prompt.md` al nginx.
2. Al arrancar, nginx genera `config.json` (modelos, `mcp_server_url`), que
   **tiene prioridad** sobre `layers-input.json`. En este modo se elimina el
   bloque `llm` de `layers-input.json`.
3. Las peticiones al LLM van a `/api/llm/`; nginx les agrega la clave real.

Para actualizar después de un push a `main`:

```bash
kubectl rollout restart -f k8s/deployment.yaml   # vuelve a clonar el repo
kubectl rollout status  -f k8s/deployment.yaml
```

Usa siempre `-f k8s/deployment.yaml` (y no `deployment/<nombre>`) para no
reiniciar otra app por error.

## Actualizar la versión del core

`index.html` fija la librería a una versión (hoy el commit `24020ac1`). Una
versión nueva **no** llega sola: hay que cambiarla a mano, y es mejor así.

1. Revisa las [releases de geo-agent](https://github.com/boettiger-lab/geo-agent/releases)
   y sus notas de migración. Prefiere un **tag** (`@vX.Y.Z`) a un commit.
2. Comprueba que jsDelivr ya lo sirve (puede tardar hasta una hora):
   ```bash
   curl -sI https://cdn.jsdelivr.net/gh/boettiger-lab/geo-agent@<versión>/app/main.js | head -1
   # Debe ser: HTTP/2 200
   ```
3. En `index.html`, cambia las **cuatro** URLs (`style.css`, `chat.css`,
   `sidebar.css`, `main.js`) a la nueva versión.
4. Si la nueva versión cambia las librerías de terceros (MapLibre, SDK de MCP…),
   copia esas etiquetas con sus hashes `integrity` desde el `index.html` de
   esa versión de geo-agent.
5. Prueba en local ([04](04-instalacion-local.md)) con las preguntas de la
   sección 8, incluyendo la de Antioquia.
6. Actualiza la tabla de versiones del [README](../README.md#versiones) y el
   [CHANGELOG](../CHANGELOG.md), y haz commit.

## Versionar nuestros repos

- Registra cada cambio relevante en `CHANGELOG.md` (este repo y local-mcp-server).
- Marca las versiones estables con tags: `git tag v0.2.0 && git push --tags`.
- Mantén al día la tabla de compatibilidad del README: qué versión del core y
  del servidor MCP se probaron juntas.

---

**Anterior:** [06 — Agregar datos](06-agregar-datos.md) ·
**Siguiente:** [08 — Solución de problemas](08-solucion-problemas.md)
