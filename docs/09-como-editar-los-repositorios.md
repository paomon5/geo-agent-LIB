# 9. Cómo editar los repositorios

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: cómo hacer un cambio sin romper esa respuesta, y qué
> cambios en un repositorio obligan a cambiar el otro.

## Quién es dueño de qué

| Repositorio | Lo editamos | Rama principal | Qué contiene |
|---|---|---|---|
| [geo-agent-LIB](https://github.com/paomon5/geo-agent-LIB) | Sí | `main` | Configuración de la app + documentación central |
| [local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server) | Sí | `master` | Servidor MCP, ETL, datos (no versionados) |
| [geo-agent](https://github.com/boettiger-lab/geo-agent) | **No** (es upstream) | `main` | Librería core; la usamos fijada a una versión |

Los dos repositorios que editamos están **acoplados por nombres**: el prompt
y la configuración de la app mencionan tools, datasets y columnas que define
el servidor. Ningún test automático detecta si dejan de coincidir; por eso
existe la [tabla de impactos](#tabla-de-impactos-si-cambio-x-qué-más-cambio).

## Flujo de trabajo

### 1. Preparar el ambiente

```bash
conda activate geoagent              # o: source local-mcp-server/.venv/bin/activate
cd local-mcp-server && git checkout master && git pull
conda env update -f environment.yml --prune   # solo si cambió requirements.txt
cd ../geo-agent-LIB && git checkout main && git pull
```

Ver [04 — Instalación local](04-instalacion-local.md#2-crear-el-ambiente-e-instalar-el-servidor-mcp)
si aún no tienes el ambiente.

### 2. Crear una rama

Una rama por tarea, con el usuario y el ticket:

```bash
git checkout -b <usuario>/LIB-<número>       # p. ej. amontoya/LIB-1085
```

**Si la tarea toca los dos repositorios, usa el mismo nombre de rama en
ambos** y menciona en cada pull request el PR del otro repo.

### 3. Hacer el cambio

Consulta la [tabla de impactos](#tabla-de-impactos-si-cambio-x-qué-más-cambio)
**antes** de empezar, para saber qué más tendrás que tocar.

### 4. Probar

En el repo del servidor:

```bash
pytest -q                                    # tests de humo de las tools
```

Y siempre, con los dos repos levantados en local
([04](04-instalacion-local.md)), la **prueba de humo de punta a punta**:

1. *"¿Qué datasets puedes consultar?"*
2. *"Muéstrame la capa de coberturas"*
3. ***"¿Cuánta cobertura natural hay en Antioquia?"***
4. La pregunta concreta relacionada con tu cambio.

Abre los bloques de tools en el chat y comprueba que el agente usó las tools
que esperabas.

### 5. Documentar y abrir el pull request

- Actualiza el documento de `docs/` afectado (ver la última columna de la
  tabla de impactos).
- Agrega una línea en `CHANGELOG.md` del repo (o de los dos repos).
- `git status`: revisa que no se cuelen `api_keys.txt`, `.env` ni archivos de
  `data/`.
- Commit, push y pull request hacia la rama principal. No hagas push directo a
  `main` ni a `master`.

### 6. Fusionar en orden

Cuando un cambio toca los dos repositorios, **fusiona primero el servidor y
después la app** (ver [Cambios que cruzan repositorios](#cambios-que-cruzan-repositorios)).

---

## Tabla de impactos: si cambio X, ¿qué más cambio?

### Cambios en local-mcp-server

| Si cambias… | También debes revisar… | Documentación |
|---|---|---|
| **Agregas una tool** | `system-prompt.md` (LIB), si el agente debe saber cuándo usarla · `EXPECTED_TOOLS` en `tests/test_tools.py` | Tabla de tools en [02](02-que-es-mcp.md#nuestro-servidor-local-mcp-server) y en el README del MCP |
| **Renombras o eliminas una tool** | `system-prompt.md` (LIB) menciona tools por nombre · `AGENTS.md` (LIB) · tests | [02](02-que-es-mcp.md), [03](03-arquitectura.md), [08](08-solucion-problemas.md) |
| **Cambias los parámetros o la salida de una tool** | `system-prompt.md` (LIB), si describe cómo usarla · tests | README del MCP |
| `query`, su parámetro `sql_query`, `get_stac_details`, o los campos que devuelve `register_hex_tiles` | ⛔ **No los cambies**: la librería geo-agent los llama por nombre. Hacerlo rompe `get_schema`, `filter_by_query` o `add_hex_tile_layer` en el navegador | — |
| **Agregas un dataset** a `data/` | Nombre que empiece por el ID de la colección STAC · `system-prompt.md` (LIB), si tiene particularidades · `welcome.examples` en `layers-input.json` (LIB) · reiniciar el servidor | [06](06-agregar-datos.md) |
| **Renombras o eliminas un dataset** | `system-prompt.md` (LIB) menciona por nombre `coberturas_h6`, `coberturas_antioquia_h8` y `departamentos_h8` | [04](04-instalacion-local.md) si es de los del ejemplo |
| **Cambias columnas o etiquetas de un dataset** (p. ej. `dpto_cnmbr`, las clases de `class_label`) | `system-prompt.md` (LIB) menciona `dpto_cnmbr`, `QUINDIO` y Natural/Secundaria/Transformada · `legend_classes` en `layers-input.json` (LIB) | [06](06-agregar-datos.md) |
| **Cambias el puerto, el host o la ruta `/mcp`** | `mcp_url` en `layers-input.json` (LIB) · `.mcp.json` (LIB) · `PUBLIC_URL` | [04](04-instalacion-local.md), [07](07-despliegue.md) |
| **Cambias la base Postgres** (tablas, vistas) | `pg-guide.md` (MCP) · la sección de Postgres de `system-prompt.md` (LIB) | — |
| **Cambias dependencias de Python** | Regenerar `uv.lock` y `requirements.txt` · CHANGELOG · tabla de versiones del README de LIB si cambia la versión del servidor | README del MCP, sección 6 |
| **Cambias un script de `etl/`** | Regenerar los parquet afectados · si cambia el nombre de columnas, ver la fila de columnas | `etl/README.md`, [06](06-agregar-datos.md) |
| **Cambias una variable de entorno** | `.env.example` · tabla de variables del README del MCP | [04](04-instalacion-local.md), [07](07-despliegue.md) |

### Cambios en geo-agent-LIB

| Si cambias… | También debes revisar… | Documentación |
|---|---|---|
| **Agregas o editas una capa** en `layers-input.json` | Si también debe tener cifras: generar el parquet en el MCP con un nombre que empiece por el `collection_id` | [06](06-agregar-datos.md) |
| **Cambias un `collection_id`** | Renombrar los parquet del MCP que deben emparejarse con él (`get_stac_details` empareja por nombre) · `system-prompt.md`, si lo menciona (p. ej. `Coberturas`) | [01](01-que-es-geoagent.md), [06](06-agregar-datos.md) |
| **Cambias `system-prompt.md`** | Que toda tool, dataset y columna que menciones **exista** en el servidor | [05](05-configuracion.md#system-promptmd) |
| **Cambias `mcp_url` o `catalog`** | Que el servidor o catálogo responda en esa URL (HTTPS si se publica) | [04](04-instalacion-local.md), [07](07-despliegue.md) |
| **Cambias los modelos** (`llm.models`) | Que soporten *tool-calling* · repetir la prueba de humo con cada modelo nuevo | [05](05-configuracion.md#modelos-de-lenguaje-llm) |
| **Actualizas la versión del core** en `index.html` | Notas de la versión de geo-agent: ¿cambió qué tools del MCP llama o cómo? · librerías del `importmap` y sus hashes · prueba de humo completa · tabla de versiones del README | [07](07-despliegue.md#actualizar-la-versión-del-core) |
| **Agregas un campo nuevo** de configuración | — | Tabla de campos en [05](05-configuracion.md) |

### Cambios que vienen de geo-agent (upstream)

No editamos la librería; adoptamos sus versiones de forma deliberada. Al
actualizar, revisa en las notas de la versión si:

- cambió el nombre de alguna tool del mapa que menciona `system-prompt.md`
  (`show_layer`, `hide_layer`, `set_style`, `set_filter`, `list_datasets`,
  `get_schema`);
- cambió qué tools del MCP llama la librería, o con qué parámetros (hoy:
  `query` y `get_stac_details`);
- cambiaron campos de `layers-input.json`.

Si encuentras un error en la librería, repórtalo o propón el arreglo en
[boettiger-lab/geo-agent](https://github.com/boettiger-lab/geo-agent). Para
probarlo antes, ver
[04 — Avanzado](04-instalacion-local.md#avanzado-probar-cambios-en-la-librería-geo-agent).

---

## Cambios que cruzan repositorios

Ejemplo: renombrar el dataset `departamentos_h8` a `departamentos_dane_h8`.
Si se cambia de golpe en los dos repos, cualquiera que tenga solo uno
actualizado ve fallar al agente. El orden seguro es **agregar, adoptar,
retirar**:

```mermaid
flowchart LR
    A["1. MCP: agregar lo nuevo<br/>sin quitar lo viejo<br/>(ambos nombres existen)"] --> B["2. LIB: usar lo nuevo<br/>(prompt, configuración)"]
    B --> C["3. MCP: retirar lo viejo"]
```

1. **local-mcp-server**: genera `departamentos_dane_h8.parquet` y deja el
   anterior. Pull request, revisión, fusión.
2. **geo-agent-LIB**: actualiza `system-prompt.md` (y la documentación) al
   nombre nuevo. Prueba de humo. Pull request, fusión.
3. **local-mcp-server**: elimina el archivo viejo, en un cambio aparte.

Lo mismo aplica a tools: primero se agrega la tool nueva, luego el prompt deja
de mencionar la vieja, y al final se elimina.

Al terminar, anota en la tabla de versiones del
[README](../README.md#versiones) qué versiones de los repos funcionan juntas
y, si es una versión estable, márcala con un tag en cada repo
(`git tag v0.3.0 && git push --tags`).

---

## Lista de comprobación del pull request

- [ ] Trabajé dentro del ambiente `geoagent` (conda o venv)
- [ ] Revisé la tabla de impactos y actualicé el otro repo si hacía falta
- [ ] `pytest -q` pasa (si toqué el servidor)
- [ ] Prueba de humo de punta a punta, incluida la pregunta de Antioquia
- [ ] Documentación actualizada en `docs/` o en el README que corresponda
- [ ] Línea en `CHANGELOG.md`
- [ ] Sin secretos ni datos en el commit (`api_keys.txt`, `.env`, `data/`)
- [ ] `index.html` apunta al CDN con versión fija (no a `_core-app-test/`)
- [ ] Si se cambiaron dependencias: `pyproject.toml`, `uv.lock` y `requirements.txt` juntos

---

**Anterior:** [08 — Solución de problemas](08-solucion-problemas.md) · **Ver también:** [Glosario](glosario.md)
