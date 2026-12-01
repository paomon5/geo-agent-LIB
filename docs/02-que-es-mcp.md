# 2. ¿Qué es un MCP?

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: cómo hace el agente, que vive en el navegador, para
> calcular esa cifra con datos que están en otro lado.

## El problema que resuelve

El agente necesita herramientas para consultar datos. Se podrían programar
directamente dentro de la app, pero entonces:

- cada app tendría que reimplementar el acceso a los datos;
- los datos tendrían que estar al alcance del navegador;
- cambiar una herramienta obligaría a cambiar la app.

**MCP** (*Model Context Protocol*) es un estándar abierto que separa las dos
cosas: el agente vive en una aplicación (el **cliente**) y las herramientas
viven en un programa aparte (el **servidor**). Se comunican por un protocolo
común, así que cualquier cliente MCP puede usar cualquier servidor MCP.

Una analogía útil: **MCP es a las herramientas de un agente lo que USB es a
los periféricos de un computador**. El computador no necesita saber cómo
funciona por dentro la impresora; solo habla USB.

## Las piezas

```mermaid
flowchart LR
    subgraph Cliente["Cliente MCP (geo-agent, en el navegador)"]
        A["Agente"] --> C["Cliente MCP"]
    end
    subgraph Servidor["Servidor MCP (local-mcp-server)"]
        T1["tool: list_local_datasets"]
        T2["tool: get_local_schema"]
        T3["tool: query"]
        T4["…"]
    end
    C <-->|"HTTP · JSON-RPC<br/>http://localhost:8001/mcp"| Servidor
```

Un servidor MCP puede ofrecer tres tipos de cosas:

| Tipo | Qué es | En nuestro servidor |
|---|---|---|
| **Tools** | Funciones que el agente puede pedir ejecutar | `query`, `compute_area`, `register_hex_tiles`… |
| **Prompts** | Instrucciones reutilizables | `geospatial-analyst` |
| **Resources** | Documentos de solo lectura | (no usamos) |

Cada tool se publica con un **nombre**, una **descripción** en lenguaje
natural y la lista de **parámetros**. La descripción no es un detalle: es lo
que el LLM lee para decidir *cuándo* y *cómo* usar la tool. Por eso las
descripciones de nuestras tools son largas y explícitas ("llama esto antes de
escribir SQL", "nunca sumes columnas de área").

## Cómo se ve una conversación MCP

El cliente y el servidor intercambian mensajes JSON-RPC por HTTP (el
transporte se llama *Streamable HTTP*). Simplificado:

**1. Al arrancar, el cliente pregunta qué tools hay:**

```json
→ {"method": "tools/list"}
← {"tools": [
     {"name": "list_local_datasets", "description": "Lista los datasets (.parquet) disponibles…"},
     {"name": "query", "description": "Ejecuta SQL DuckDB sobre los datasets locales…",
      "inputSchema": {"properties": {"sql_query": {"type": "string"}}}},
     …
   ]}
```

geo-agent agrega esas tools a la lista que le muestra al LLM, junto a las
tools del mapa.

**2. Cuando el LLM pide una tool remota, el cliente la invoca:**

```json
→ {"method": "tools/call",
   "params": {"name": "summarize_by_category",
              "arguments": {"dataset_id": "coberturas_h8", "category_col": "class_label",
                            "resolution_col": "h8", "mask_dataset_id": "departamentos_h8",
                            "mask_filter_sql": "dpto_cnmbr = 'ANTIOQUIA'"}}}
← {"content": [{"type": "text",
                "text": "| class_label | celdas | area_km2 | pct |\n| Transformada | 48950 | 36932.7 | 58.7 | …"}]}
```

**3. El texto devuelto vuelve al LLM**, que lo redacta como respuesta.

## Nuestro servidor: local-mcp-server

[local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server) es un
servidor MCP escrito en Python con la librería oficial
[`mcp`](https://github.com/modelcontextprotocol/python-sdk) (FastMCP). Sus tools:

| Tool | Qué hace |
|---|---|
| `list_local_datasets` | Lista los `.parquet` disponibles en `data/` |
| `get_local_schema` | Ruta exacta y columnas de un dataset |
| `get_stac_details` | Traduce un ID del catálogo STAC (p. ej. `Coberturas`) a los parquet correspondientes |
| `query` | SQL DuckDB libre sobre una base en memoria (devuelve una vista previa de 50 filas) |
| `compute_area` | Área correcta en km² o acres, deduplicando hexágonos |
| `summarize_by_category` | Conteo, área y % por categoría, opcionalmente recortado a una región |
| `join_datasets_by_h3` | Cruza dos datasets eligiendo la resolución H3 común |
| `register_hex_tiles` | Convierte un resultado SQL en hexágonos dibujables en el mapa |
| `get_hex_tile_status` | Estado de lo anterior (compatibilidad) |
| `list_pg_tables`, `get_pg_schema`, `query_pg` | Solo si se configura Postgres (`PG_DSN`) |

> `get_stac_details` existe porque la tool del mapa `get_schema` de geo-agent
> la llama por MCP para describir una capa. Sin ella, `get_schema` fallaría.

### Por qué el servidor corre aparte

- **Los datos no salen al navegador**: el navegador recibe tablas pequeñas de
  resultados, no archivos de cientos de MB.
- **Se puede reutilizar**: el mismo servidor sirve a la app, a Claude Code, a
  MCP Inspector o a cualquier otro cliente MCP.
- **Se puede cambiar sin tocar la app**: agregar un dataset es dejar un
  `.parquet` en `data/` y reiniciar el servidor.

## Cómo se enlazan la app y el servidor

Con una sola línea en [`layers-input.json`](../layers-input.json):

```json
"mcp_url": "http://localhost:8001/mcp"
```

Al cargar la página, geo-agent se conecta a esa URL, pide `tools/list` y
desde ese momento el agente puede usar las tools del servidor.

Si `mcp_url` no está definido, geo-agent usa por defecto el servidor público
de boettiger-lab (`https://duckdb-mcp.nrp-nautilus.io/mcp`), que **no** tiene
nuestros datos.

### Aprobación de tools remotas

Con `"auto_approve": true` (nuestra configuración) el agente ejecuta las tools
remotas sin preguntar. Con `false`, el chat muestra cada llamada y espera a que
la persona la apruebe; es útil para depurar o para entender qué está haciendo
el agente.

## Probar el servidor sin la app

[MCP Inspector](https://github.com/modelcontextprotocol/inspector) es una
interfaz web para conectarse a cualquier servidor MCP, ver sus tools y
ejecutarlas a mano. Es la mejor forma de *ver* un MCP:

```bash
npx @modelcontextprotocol/inspector
# Transport Type: Streamable HTTP
# URL:            http://localhost:8001/mcp
# → Connect → Tools → List Tools → elige una → Run Tool
```

También se puede conectar a asistentes de programación. Por ejemplo, el
archivo [`.mcp.json`](../.mcp.json) de este repo le dice a Claude Code qué
servidores MCP usar; para usar el local, agrega:

```json
"geo-local": { "type": "http", "url": "http://localhost:8001/mcp" }
```

---

**Anterior:** [01 — ¿Qué es geo-agent?](01-que-es-geoagent.md) ·
**Siguiente:** [03 — Arquitectura](03-arquitectura.md)
