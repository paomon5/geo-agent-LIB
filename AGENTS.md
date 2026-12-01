# Guía para agentes de IA — geo-agent-LIB

Contexto para asistentes de programación (Claude Code, Codex, Roo…) que
trabajen en este repositorio. La documentación para personas está en
[`docs/`](docs/) y empieza en el [README](README.md).

## Qué es este repo

App de [geo-agent](https://github.com/boettiger-lab/geo-agent) para
ecosistemas y biodiversidad de Colombia. **Solo contiene configuración**: la
librería (mapa, chat, agente) se carga desde jsDelivr.

| Repo | Rol | ¿Se edita aquí? |
|---|---|---|
| `geo-agent-LIB` (este) | Configuración: capas, prompt, modelos, versión del core | Sí |
| `boettiger-lab/geo-agent` | Librería core (JS) | **No**. Es upstream; se consume por CDN |
| `PEM-Humboldt/local-mcp-server` | Servidor MCP: SQL DuckDB sobre parquet H3 (+ Postgres opcional) | En su propio repo |

## Reglas

1. **No escribas JavaScript aquí.** Si algo requiere cambiar el core, se hace
   en un clon de `geo-agent` (ver
   [docs/04](docs/04-instalacion-local.md#avanzado-probar-cambios-en-la-librería-geo-agent)).
2. **No hagas commit de secretos.** `api_keys.txt`, `.env` y `config.json`
   contienen o pueden contener claves. `.gitignore` los excluye; no lo
   sobrescribas.
3. **`index.html` siempre apunta al CDN con una versión fija** (tag o SHA),
   igual en las cuatro URLs. Nunca `@main`, nunca `_core-app-test/` en un
   commit. No edites a mano los hashes `integrity=`.
4. **Verifica los IDs STAC; no los adivines.** `collection_id` debe ser
   idéntico al `"id"` del JSON de la colección, y cada `assets[].id` una clave
   real de `assets`. Comando en [docs/06 — A3](docs/06-agregar-datos.md#a3-verificar-los-ids-no-adivinar).
5. **Revisa los impactos entre repos antes de cambiar algo.** El prompt y la
   configuración mencionan tools, datasets y columnas del servidor MCP por
   nombre, y nada lo valida automáticamente. Consulta la tabla de impactos de
   [docs/09](docs/09-como-editar-los-repositorios.md#tabla-de-impactos-si-cambio-x-qué-más-cambio)
   y actualiza también el documento de `docs/` correspondiente, la tabla de
   versiones del README y `CHANGELOG.md`.
6. **Sin credenciales, no improvises.** Si no tienes acceso a `kubectl`,
   `git push` o a la base de datos, entrega los comandos exactos a la persona
   en vez de buscar credenciales.

## Los tres catálogos (la confusión más común)

| Catálogo | Para qué | IDs de ejemplo | Tools |
|---|---|---|---|
| STAC (`layers-input.json`) | Capas visuales del mapa | `Coberturas` | `list_datasets`, `get_schema`, `show_layer`… (locales) |
| Parquet H3 (`data/` del MCP) | Cifras por SQL | `coberturas_h8`, `departamentos_h8` | `list_local_datasets`, `get_local_schema`, `query`… (MCP) |
| PostgreSQL (opcional, `PG_DSN`) | Biodiversidad en cifras | tablas de `public` | `list_pg_tables`, `get_pg_schema`, `query_pg` (MCP) |

Los IDs **no** coinciden entre catálogos. `get_stac_details` (MCP) empareja un
ID STAC con los parquet cuyo nombre empieza igual.

## `system-prompt.md`

Mantenlo **corto y sin datos que las tools ya entregan**. Sí van: contexto de
dominio, la regla de los catálogos, cuándo usar mapa o SQL, trampas entre
datasets y estilo. No van: listas de columnas, rutas de parquet, ejemplos de
SQL con rutas fijas ni descripciones que ya están en STAC. Detalle en
[docs/05](docs/05-configuracion.md#system-promptmd).

## `layers-input.json`: errores que fallan en silencio

- **`"layer_type": "line"` sobre polígonos** → no dibuja nada. Para contornos
  usa `outline_style` + `"fill-opacity": 0`. `layer_type` solo para geometrías
  de línea (`"line"`) o punto (`"circle"`).
- **Filtros con sintaxis antigua** `["in", "campo", "a", "b"]` → se ignoran.
  Usa `["match", ["get", "campo"], ["a", "b"], true, false]`.
- **PMTiles sin `vector:layers`** en el asset STAC → la capa no se dibuja.
- **`tooltip_fields` / `default_filter`** solo pueden usar atributos que
  existan *dentro de las teselas*, que pueden ser menos que las columnas del
  parquet.
- **`catalog`** se descarga siempre al arrancar: si no responde (o es HTTP en
  una página HTTPS), la app no carga.

Referencia completa de campos: [docs/05](docs/05-configuracion.md) y
<https://boettiger-lab.github.io/geo-agent/docs/guide/configuration>.

## Despliegue

- **GitHub Pages**: `.github/workflows/gh-pages.yml` publica `main`. Requiere
  `mcp_url` y `catalog` en HTTPS y públicos.
- **Kubernetes**: los manifiestos de `k8s/` son los de la plantilla (`padus`,
  namespace `biodiversity`, repo de boettiger-lab) y **no están adaptados**.
  No los apliques sin adaptarlos. Usa siempre
  `kubectl … -f k8s/deployment.yaml`, nunca un nombre de deployment copiado de
  un ejemplo.
- **Actualizar el core**: verifica que jsDelivr sirva la versión
  (`curl -sI …/main.js` → `HTTP/2 200`) antes de cambiarla en `index.html`.

Detalle en [docs/07](docs/07-despliegue.md).

## Desarrollo local

Todo se ejecuta dentro del ambiente `geoagent` (conda: `environment.yml`, o
venv: `requirements.txt`, ambos en local-mcp-server). No instales paquetes en
el Python del sistema ni en `base`.

```bash
conda activate geoagent           # o: source ../local-mcp-server/.venv/bin/activate
# Servidor MCP (repo local-mcp-server)
python -m geoagent_mcp            # http://127.0.0.1:8001/mcp
# App (este repo, desde la raíz)
python -m http.server 8000        # http://localhost:8000
```

Guía completa con verificaciones: [docs/04](docs/04-instalacion-local.md).
