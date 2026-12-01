# 1. ¿Qué es geo-agent?

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: qué tipo de sistema puede responder esa pregunta y con qué ingredientes.

## El problema

Responder *"¿cuánta cobertura natural hay en Antioquia?"* normalmente exige:

1. Encontrar el raster de coberturas y el límite del departamento.
2. Abrirlos en un SIG, recortar uno con el otro.
3. Calcular áreas por clase y armar una tabla.

Es trabajo de una persona experta en SIG. **geo-agent** permite que cualquier
persona haga esa pregunta en un chat y reciba la respuesta (y el mapa) en
segundos, porque un **agente de IA** hace esos pasos por ella.

## ¿Qué es un agente?

Un **modelo de lenguaje** (LLM, como GPT, Gemini, Llama o Claude) solo sabe
producir texto. Por sí mismo no puede abrir archivos ni calcular áreas, y si se
le pregunta una cifra, la inventa.

Un **agente** es un LLM al que se le dan **herramientas** (*tools*): funciones
que puede pedir que se ejecuten, como "muestra esta capa" o "ejecuta este SQL".
El agente trabaja en un ciclo:

```mermaid
flowchart LR
    P["Pregunta"] --> L["El LLM decide<br/>qué hacer"]
    L -->|"pide una tool"| T["La app ejecuta<br/>la tool"]
    T -->|"resultado"| L
    L -->|"ya tiene la respuesta"| R["Respuesta"]
```

El LLM **no ejecuta nada**: solo *pide*. La app ejecuta la tool, le devuelve el
resultado y el LLM decide el siguiente paso, hasta que puede responder. Así las
cifras salen de los datos, no de la "memoria" del modelo.

## Las dos clases de tools

En geo-agent hay dos familias de herramientas, y entender la diferencia es
clave para todo lo demás:

| | Tools **del mapa** (locales) | Tools **de datos** (remotas, vía MCP) |
|---|---|---|
| Dónde se ejecutan | En el navegador | En el servidor MCP |
| Para qué | Controlar lo que se **ve** | Calcular **cifras** |
| Ejemplos | `show_layer`, `set_style`, `set_filter`, `fly_to` | `query`, `compute_area`, `summarize_by_category` |
| Las aporta | La librería geo-agent | local-mcp-server |

Cómo llegan las tools remotas al agente se explica en
[02 — ¿Qué es un MCP?](02-que-es-mcp.md).

## Los ingredientes de datos

geo-agent combina tres ideas de la comunidad geoespacial "cloud-native". No
necesitas dominarlas para usar la app, pero sí para entender cómo se agregan
datos.

### STAC: el catálogo de lo que se ve

[STAC](https://stacspec.org) (*SpatioTemporal Asset Catalog*) es un estándar
para describir datos geoespaciales en archivos JSON: título, descripción,
extensión, fechas y, sobre todo, **dónde están los archivos** (los *assets*).

La app lee colecciones STAC para saber qué capas puede dibujar. Por ejemplo,
[`coberturas-stac.json`](../coberturas-stac.json) describe la colección
`Coberturas` y apunta a un GeoTIFF en la nube.

### COG y PMTiles: datos que se leen por partes

- **COG** (*Cloud-Optimized GeoTIFF*): un raster organizado para que se pueda
  leer solo el pedazo que se está mirando, sin descargar el archivo entero. Un
  servicio llamado TiTiler lo convierte en imágenes para el mapa.
- **PMTiles**: lo mismo, pero para datos vectoriales (polígonos, líneas, puntos).

### H3: los datos que se pueden contar

Calcular áreas sobre rasters o polígonos es costoso y propenso a errores.
[H3](https://h3geo.org) divide el planeta en **hexágonos** de tamaños fijos
(resoluciones 0 a 15). Si cada dataset se convierte a "una fila por hexágono",
cruzar dos datasets se vuelve un simple `JOIN` por el identificador del
hexágono, y el área es la suma de las áreas de los hexágonos.

| Resolución | Área por hexágono | Uso típico |
|---|---|---|
| h6 | ~36 km² | Pruebas rápidas, nivel nacional |
| h8 | ~0,74 km² | Análisis estándar |

Por eso nuestro servidor guarda los datos como archivos `.parquet` indexados en
H3 y los consulta con **DuckDB**, una base de datos analítica que lee esos
archivos directamente.

## La idea más importante: dos catálogos distintos

> ⚠️ Es la fuente de confusión número uno.

| | Catálogo **STAC** | Catálogo **SQL** (parquet H3) |
|---|---|---|
| Para qué | Dibujar capas | Calcular cifras |
| Ejemplo de ID | `Coberturas` | `coberturas_h8` |
| Tools para explorarlo | `list_datasets`, `get_schema` | `list_local_datasets`, `get_local_schema` |
| Lo define | `layers-input.json` + colecciones STAC | Los archivos en `data/` del servidor MCP |

**La misma información existe dos veces, en dos formatos, para dos propósitos.**
La capa `Coberturas` que ves en el mapa es un COG; las cifras salen del archivo
`coberturas_h8.parquet`, que se generó a partir de ese mismo COG. Los IDs no
coinciden y no tienen por qué coincidir.

Opcionalmente existe un **tercer catálogo**: una base PostgreSQL/PostGIS (la
de Biodiversidad en cifras), con sus propias tools (`list_pg_tables`,
`get_pg_schema`, `query_pg`). Ver la sección 3b del
[README de local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server#3b-opcional-base-postgresqlpostgis-junto-a-los-parquet).

## ¿Y qué es geo-agent-LIB, entonces?

La librería **geo-agent** es genérica: sirve para cualquier región y cualquier
dato. Una "app" de geo-agent es un repositorio con tres archivos de
configuración que la librería lee al arrancar:

| Archivo | Define |
|---|---|
| `index.html` | Qué versión de la librería se carga |
| `layers-input.json` | Qué capas, qué servidor MCP, qué modelos, qué vista inicial |
| `system-prompt.md` | Quién es el agente, qué reglas sigue, qué no debe hacer |

**geo-agent-LIB es nuestra app**: la configuración para ecosistemas y
biodiversidad de Colombia. No contiene JavaScript propio.

---

**Siguiente:** [02 — ¿Qué es un MCP?](02-que-es-mcp.md)
