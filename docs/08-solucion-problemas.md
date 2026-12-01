# 8. Solución de problemas

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: qué revisar cuando esa pregunta no recibe respuesta, o
> recibe una respuesta incorrecta.

**Primera regla:** abre la consola del navegador (F12 → *Console*) y los
bloques desplegables de las tools en el chat. Casi todos los problemas se ven
ahí.

## La app no carga

| Síntoma | Causa probable | Solución |
|---|---|---|
| Página en blanco, error de `main.js` en consola | Abriste `index.html` con doble clic (`file://`) | Sirve la carpeta: `python -m http.server 8000` |
| Se queda cargando; en consola `Failed to fetch` hacia la URL de `catalog` | El catálogo STAC raíz no responde. La app **siempre** lo descarga. | Verifica la URL de `catalog` con `curl`; revisa VPN o red |
| En consola: `Mixed Content … was loaded over HTTPS, but requested an insecure resource` | Página en HTTPS pidiendo algo por HTTP (catálogo, MCP) | Todo debe ser HTTPS al publicar ([07](07-despliegue.md)) |
| En consola: `Failed to find a valid digest in the 'integrity' attribute` | Se editó a mano una etiqueta `<script>` con hash SRI | Restaura `index.html` (`git restore index.html`) |
| En consola: 404 en `_core-app-test/…` | `index.html` quedó apuntando al symlink de prueba | Vuelve a las URLs de jsDelivr ([04](04-instalacion-local.md#avanzado-probar-cambios-en-la-librería-geo-agent)) |

## Una capa no aparece o no se ve

| Síntoma | Causa probable | Solución |
|---|---|---|
| No está en el menú de capas | `collection_id` distinto del `"id"` del JSON STAC (no da error) | Verifica con el comando de [06 — A3](06-agregar-datos.md#a3-verificar-los-ids-no-adivinar) |
| Está en el menú pero no se dibuja (vector) | `vector:layers` falta o está mal en el asset STAC | Corrige la colección STAC |
| Polígonos invisibles | Se usó `"layer_type": "line"` para contornos | Usa `outline_style` ([05](05-configuracion.md#nivel-asset--vector-pmtiles)) |
| Raster gris o vacío | `rescale` no corresponde al rango de valores, o TiTiler no alcanza el COG | Ajusta `rescale`; prueba la URL del COG desde fuera de tu red |
| El filtro no hace nada | Sintaxis antigua `["in", …]` | Usa `["match", ["get", "campo"], [...], true, false]` |

## El agente no responde

| Síntoma | Causa probable | Solución |
|---|---|---|
| Error 401 / *invalid API key* | Clave mal copiada o sin saldo | Revisa en ⚙️ y en tu cuenta de OpenRouter |
| Error 404 / *model not found* | El ID del modelo ya no existe en el proveedor | Actualiza `llm.models` ([05](05-configuracion.md#modelos-de-lenguaje-llm)) |
| Error 429 / *rate limit* | Límite de modelos `:free` | Espera, o usa un modelo con créditos |
| Responde sin usar ninguna tool, o "no puedo acceder a datos" | El modelo no soporta *tool-calling* | Cambia a un modelo con soporte de tools |
| Se detiene y pide confirmación para continuar | Llegó a `max_tool_calls` (15 por defecto) | Continúa; si pasa a menudo, el prompt quizá no guía bien |

## El agente no llega a los datos

| Síntoma | Causa probable | Solución |
|---|---|---|
| Tools remotas fallan; en consola `MCP connect failed` | Servidor MCP apagado, o `mcp_url` incorrecta | `python -m geoagent_mcp` y revisa `mcp_url` |
| Error de CORS hacia `localhost:8001` | Se está usando otro servidor, o un proxy quita las cabeceras | Usa el servidor de este repo (habilita CORS) |
| `list_local_datasets` dice "No hay archivos .parquet" | `data/` vacío o `DATA_DIR` apunta a otra carpeta | Revisa la línea `DATA_DIR:` al arrancar el servidor |
| Habla de datasets de EE. UU. (PAD-US, CalEnviroScreen…) | Está conectado al servidor público de boettiger-lab | Falta `mcp_url` o apunta a `nrp-nautilus.io` |
| "Los datos de Biodiversidad en cifras no están disponibles" | El servidor arrancó sin `PG_DSN` | Configura `.env` ([04](04-instalacion-local.md#opcional-base-postgres-biodiversidad-en-cifras)) |
| Postgres: `NO disponible (…)` al arrancar | Base caída, red o credenciales | Prueba la conexión con `psql "$PG_DSN"` |
| La capa de hexágonos no aparece | `PUBLIC_URL` no es alcanzable por el navegador | Ajusta `PUBLIC_URL` ([07](07-despliegue.md#publicar-el-servidor-mcp)) |

## El agente responde, pero mal

Abre los bloques de las tools en el chat y busca el paso donde se equivocó.

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Dataset desconocido: 'Coberturas'` | Usó el ID STAC como dataset SQL | Normal si luego se corrige; si no, refuerza la regla de los catálogos en el prompt |
| `Error SQL: … column "departamento" not found` | Inventó una columna | Debe llamar `get_local_schema` antes; los modelos grandes lo respetan mejor |
| Áreas absurdamente grandes | Sumó una columna de área del dato fuente en vez de áreas de hexágonos | Debe usar `compute_area` / `summarize_by_category` |
| Clases invertidas (Natural ↔ Secundaria) | El parquet se generó con `--labels` mal escritos | Regenera con `--labels "1=Natural,2=Secundaria,3=Transformada"` |
| No encuentra "Quindío" | Los nombres están en MAYÚSCULAS y sin tildes (`QUINDIO`) | Ya está en el prompt; si persiste, usa un modelo más capaz |
| Intenta `set_filter` sobre coberturas | Las capas raster no se filtran | Ya está en el prompt; las cifras van por SQL |
| Responde con un "conteo de hexágonos" | No convirtió a área | Pide km²; el prompt exige reportar por clase y en área |

Si un error se repite con varios modelos, agrega una regla concreta a
`system-prompt.md` ([05](05-configuracion.md#system-promptmd)). Si se repite
solo con un modelo, el problema es el modelo.

## El ambiente de Python

| Síntoma | Causa probable | Solución |
|---|---|---|
| `ModuleNotFoundError: No module named 'geoagent_mcp'` (o `duckdb`, `mcp`…) | El ambiente no está activado, o se instaló en otro | `conda activate geoagent` (o `source .venv/bin/activate`); la terminal debe mostrar `(geoagent)` o `(.venv)` |
| Funcionaba y después de un `git pull` falla al importar | Cambiaron las dependencias (`requirements.txt`) | `conda env update -f environment.yml --prune` o `pip install -r requirements.txt` |
| `conda env create` dice que el ambiente ya existe | Ya lo habías creado | `conda env update -f environment.yml --prune`, o bórralo con `conda env remove -n geoagent` |
| Versiones distintas a las de tus compañeros | Se instaló con `pip install` suelto, fuera de `requirements.txt` | Recrea el ambiente desde cero ([04](04-instalacion-local.md#uso-diario)) |

## El ETL falla

| Síntoma | Causa probable | Solución |
|---|---|---|
| `gdalinfo: command not found` | Falta GDAL (solo para rasters) | `sudo apt install gdal-bin` o `conda install -c conda-forge gdal` |
| Error al instalar la extensión `h3` de DuckDB | Sin internet la primera vez, o versión de DuckDB sin extensión publicada | Conéctate; usa la versión de DuckDB de `uv.lock` |
| La conversión h8 nacional tarda horas | Es normal (~mil millones de píxeles) | Prueba con h6; corre h8 en segundo plano |
| Memoria insuficiente | Ventana de lectura muy grande | Reduce `--window` (default 4096) |

## Cómo pedir ayuda

Incluye: la pregunta exacta, el modelo, la versión del core (de `index.html`),
la salida de arranque del servidor MCP y el contenido de los bloques de tools
(o una captura de la consola).

---

**Anterior:** [07 — Despliegue](07-despliegue.md) ·
**Siguiente:** [09 — Cómo editar los repositorios](09-como-editar-los-repositorios.md)
