# 4. Instalación local

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: levantar todo en tu computador hasta que el chat
> responda esa pregunta. Cada paso termina con una verificación ✅.

## 0. Requisitos

| Necesitas | Para qué | Cómo comprobarlo |
|---|---|---|
| [Miniconda](https://docs.conda.io/en/latest/miniconda.html) / [Miniforge](https://github.com/conda-forge/miniforge) (recomendado) **o** Python ≥ 3.11 | Crear el ambiente aislado del proyecto | `conda --version` o `python3 --version` |
| Git | Clonar los repositorios | `git --version` |
| GDAL ≥ 3.8 | Convertir rasters a H3 (solo el paso 3a). Con conda viene incluido | `gdalinfo --version` |
| API key de [OpenRouter](https://openrouter.ai/keys) | Que el agente pueda "pensar" | La creas en su web |
| Un navegador moderno | Usar la app | — |
| Node.js (opcional) | MCP Inspector, para probar el servidor | `npx --version` |

> **Sobre la API key:** se guarda solo en tu navegador (`localStorage`), nunca
> en el repositorio ni en un servidor. Los modelos `:free` de OpenRouter tienen
> límites estrictos y no todos soportan *tool-calling*; para trabajar en serio
> carga algunos créditos.

## 1. Clonar los dos repositorios

Clónalos uno al lado del otro:

```bash
mkdir geo-agent-completo && cd geo-agent-completo
git clone https://github.com/PEM-Humboldt/local-mcp-server.git
git clone https://github.com/paomon5/geo-agent-LIB.git
```

```
geo-agent-completo/
├── geo-agent-LIB/       ← la app
└── local-mcp-server/    ← el servidor de datos
```

## 2. Crear el ambiente e instalar el servidor MCP

### ¿Por qué un ambiente?

Un **ambiente** (conda o venv) es una instalación de Python aislada, con sus
propias librerías. Trabajar siempre dentro de uno:

- evita que las versiones de este proyecto choquen con las de otros (o con el
  Python del sistema);
- garantiza que todo el equipo use **exactamente las mismas versiones**, las
  que están probadas en `requirements.txt`;
- si algo se daña, se borra el ambiente y se crea de nuevo en minutos.

Se usa **un solo ambiente, `geoagent`, para los dos repositorios**: el
servidor MCP y la app (que solo necesita Python para `http.server`).

> No instales nada en el ambiente `base` de conda ni con el `pip` del sistema.

### Opción A — conda (recomendada)

`environment.yml` instala Python 3.13, GDAL y las dependencias exactas en un
solo paso:

```bash
cd local-mcp-server
conda env create -f environment.yml   # una sola vez; tarda unos minutos
conda activate geoagent
```

### Opción B — venv

Usa el Python que ya tienes. El ambiente queda en la carpeta `.venv/` del
repositorio (ignorada por git):

```bash
cd local-mcp-server
python3 -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
pip install -r requirements.txt       # versiones exactas probadas
pip install -e . --no-deps            # el servidor, en modo editable
sudo apt install gdal-bin             # GDAL aparte (solo para rasters)
```

### Uso diario

| | conda | venv |
|---|---|---|
| Activar (en cada terminal nueva) | `conda activate geoagent` | `source local-mcp-server/.venv/bin/activate` |
| Desactivar | `conda deactivate` | `deactivate` |
| Actualizar tras un `git pull` que cambió `requirements.txt` | `conda env update -f environment.yml --prune` | `pip install -r requirements.txt` |
| Empezar de cero | `conda env remove -n geoagent` y crearlo de nuevo | borrar `.venv/` y crearlo de nuevo |

Sabes que el ambiente está activo porque la terminal muestra `(geoagent)` o
`(.venv)` al inicio de la línea. **Todos los comandos de esta guía asumen el
ambiente activado.**

✅ **Verificación:**

```bash
python -c "import geoagent_mcp, duckdb; print('ok', duckdb.__version__)"
gdalinfo --version
pytest -q          # → 7 passed
```

## 3. Generar los datos

El servidor sirve lo que haya en `local-mcp-server/data/`. Para responder la
pregunta guía hacen falta dos datasets: **coberturas** y **departamentos**.

### 3a. Coberturas (raster → H3)

Empieza con resolución h6: tarda pocos minutos y basta para probar.

```bash
python etl/tif_to_h3_parquet.py \
    --stac-item http://172.191.168.255:8082/collections/Coberturas/items/2020 \
    --output data/coberturas_h6.parquet \
    --resolution 6 \
    --labels "1=Natural,2=Secundaria,3=Transformada"
```

Para el análisis definitivo usa h8 (`--resolution 8 --parent-resolutions "6,0"`
y salida `coberturas_h8.parquet`); puede tardar horas a escala nacional.

### 3b. Departamentos (vector → H3)

Pon el GeoJSON de departamentos (por ejemplo, del Marco Geoestadístico Nacional
del DANE) en `data_raw/` y conviértelo. **Usa la misma resolución que las
coberturas** para poder cruzarlos:

```bash
python etl/vector_to_h3_parquet.py \
    --source data_raw/departamentos.geojson \
    --output data/departamentos_h6.parquet \
    --resolution 6 --parent-resolutions "0" \
    --keep-columns dpto_cnmbr,dpto_ccdgo
```

✅ **Verificación:**

```bash
python -c "
import duckdb
print(duckdb.sql(\"SELECT class_label, COUNT(*) FROM 'data/coberturas_h6.parquet' GROUP BY 1\"))"
```

Debe mostrar las tres clases: Natural, Secundaria y Transformada.

Más opciones (humedales, páramos, datos continuos, archivos locales) en el
[README de local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server#2-convertir-datos-a-h3).

## 4. Levantar el servidor MCP

```bash
python -m geoagent_mcp
```

```
DATA_DIR: /…/local-mcp-server/data
TILES_DIR: /…/local-mcp-server/tiles
Datasets encontrados: 2 → ['coberturas_h6', 'departamentos_h6']
Postgres: deshabilitado (PG_DSN no definido)
Sirviendo MCP en http://127.0.0.1:8001/mcp
```

Deja esta terminal abierta.

✅ **Verificación** (en otra terminal): pide la lista de tools como lo haría la app.

```bash
curl -s -X POST http://localhost:8001/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | grep -o '"name":"[a-z_0-9]*"'
```

Deben aparecer `list_local_datasets`, `query`, `compute_area`, etc. Para
explorarlas de forma visual, usa MCP Inspector
(ver [02 — ¿Qué es un MCP?](02-que-es-mcp.md#probar-el-servidor-sin-la-app)).

## 5. Conectar la app al servidor

En `geo-agent-LIB/layers-input.json`:

```json
"mcp_url": "http://localhost:8001/mcp",
```

(Ya viene así en este repositorio.)

## 6. Levantar la app

En una terminal nueva, activa el mismo ambiente:

```bash
conda activate geoagent               # o: source ../local-mcp-server/.venv/bin/activate
cd ../geo-agent-LIB
python -m http.server 8000
```

(La app no tiene dependencias de Python propias: solo usa el servidor web que
trae Python. Usar el mismo ambiente evita depender del Python del sistema.)

> Sirve la carpeta **raíz** del repo: la app carga `layers-input.json`,
> `system-prompt.md` y `coberturas-stac.json` desde ahí. Abrir `index.html`
> con doble clic (`file://`) **no** funciona.

Abre <http://localhost:8000>.

✅ **Verificación:** el mapa aparece centrado en Colombia y el menú de capas
incluye *Coberturas del suelo (2020)*. En la consola del navegador (F12)
deberías ver `[main] MCP URL: http://localhost:8001/mcp` y
`[main] Catalog loaded`.

## 7. Configurar el modelo

1. En el panel del chat, abre ⚙️ **Configuración**.
2. Pega tu API key de OpenRouter. El endpoint por defecto ya es
   `https://openrouter.ai/api/v1/`.
3. Elige un modelo de la lista.

## 8. Hacer la pregunta

Prueba en este orden:

| Pregunta | Qué deberías ver |
|---|---|
| *"¿Qué datasets puedes consultar con SQL?"* | El agente llama `list_local_datasets` y nombra `coberturas_h6` y `departamentos_h6` |
| *"Muéstrame la capa de coberturas"* | Llama `show_layer` (local); la capa se enciende |
| ***"¿Cuánta cobertura natural hay en Antioquia?"*** | Llama `get_local_schema` y luego `summarize_by_category` o `query`; responde con km² y % por clase |

En el chat, cada llamada a una tool aparece como un bloque desplegable: ábrelo
para ver los argumentos y el resultado. Es la mejor forma de entender (y
depurar) lo que hace el agente.

🎉 Si la última pregunta devolvió cifras, el sistema completo funciona.

Si algo falla, ve a [08 — Solución de problemas](08-solucion-problemas.md).

---

## Opcional: base Postgres (Biodiversidad en cifras)

Las preguntas sobre especies y registros biológicos usan una base
PostgreSQL/PostGIS. Para habilitarla, en `local-mcp-server/`:

```bash
cp .env.example .env
# edita .env y define:
# PG_DSN=postgresql://<usuario_solo_lectura>:<contraseña>@<host>:<puerto>/<base>
python -m geoagent_mcp
# → Postgres: conectado, N tablas/vistas legibles
```

Usa **siempre** un rol de solo lectura. Sin `PG_DSN`, el servidor funciona
igual pero sin las tools `*_pg`, y el agente avisa que esos datos no están
disponibles.

## Avanzado: probar cambios en la librería geo-agent

Si modificas el código de la librería (por ejemplo, `agent.js` en un clon de
`geo-agent`), puedes probarlo sin publicarlo:

```bash
cd geo-agent-LIB
ln -s ../geo-agent/app _core-app-test     # _core-app-test está en .gitignore
```

En `index.html`, cambia temporalmente las cuatro URLs de
`cdn.jsdelivr.net/gh/boettiger-lab/geo-agent@<versión>/app/…` por
`_core-app-test/…`. **Revierte ese cambio antes de hacer commit**: con el
symlink, la app publicada no carga.

---

**Anterior:** [03 — Arquitectura](03-arquitectura.md) ·
**Siguiente:** [05 — Configuración](05-configuracion.md)
