# 5. Configuración

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: los tres archivos que deciden qué capas hay, a qué datos
> llega el agente y cómo razona para responder esa pregunta.

| Archivo | Qué controla | Frecuencia de cambio |
|---|---|---|
| [`layers-input.json`](#layers-inputjson) | Capas, servidor MCP, modelos, interfaz | Cada vez que se agregan datos |
| [`system-prompt.md`](#system-promptmd) | Comportamiento del agente | Cuando el agente se equivoca de forma recurrente |
| [`index.html`](#indexhtml) | Versión de la librería | Rara vez, de forma deliberada |

La referencia completa de la librería (en inglés) está en
<https://boettiger-lab.github.io/geo-agent/docs/guide/configuration>. Aquí se
documenta lo que usa esta app.

---

## `layers-input.json`

### Campos generales

| Campo | Valor actual | Qué hace |
|---|---|---|
| `catalog` | `http://172.191.168.255:8082/` | Raíz del catálogo STAC. **Se descarga siempre al arrancar**; si falla, la app no carga. |
| `titiler_url` | `https://titiler.nrp-nautilus.io` | Servicio que convierte los COG en imágenes del mapa. Debe poder leer la URL del COG. |
| `mcp_url` | `http://localhost:8001/mcp` | Servidor MCP. Ver [02 — ¿Qué es un MCP?](02-que-es-mcp.md). Si se omite, se usa el servidor público de boettiger-lab. |
| `auto_approve` | `true` | `true`: las tools remotas se ejecutan sin pedir permiso. `false`: el chat pide aprobación para cada una (útil para depurar). |
| `view` | `{"center": [-75, 4], "zoom": 4}` | Vista inicial del mapa: `[longitud, latitud]` y zoom. |
| `geocoder` | `{"provider": "nominatim", "search_box": true}` | Buscador de lugares en el mapa (OpenStreetMap Nominatim). |
| `geolocate` | `{"button": true, "agent_tool": true}` | Botón "mi ubicación" y tool del agente para usarla. |
| `sidebar` | `{"enabled": true, "chat_title": "Chat"}` | Chat en panel lateral (en vez de flotante) y su título. |
| `welcome` | mensaje + ejemplos | Mensaje inicial del chat. Los ejemplos se pueden pulsar. |
| `links` | `github`, `docs`, `carbon` | Enlaces en el encabezado y el pie del chat. `carbon` enlaza al tablero de energía de la infraestructura NRP de boettiger-lab. |
| `llm` | ver abajo | Modelos de lenguaje ofrecidos. |
| `collections` | ver abajo | Capas del mapa. |

Campos opcionales que no usamos pero pueden ser útiles:

| Campo | Default | Qué hace |
|---|---|---|
| `max_tool_calls` | `15` | Cada cuántas llamadas remotas el agente se detiene a pedir confirmación para seguir (`0` lo desactiva). |
| `default_basemap` | `natgeo` | Mapa base. |
| `view.pitch`, `view.bearing`, `view.globe` | `0`, `0`, `false` | Inclinación, rotación, vista de globo. |

### Ejemplos de bienvenida

Conviene que los ejemplos sean preguntas que la app **sí** puede responder con
los datos cargados. Por ejemplo:

```json
"welcome": {
    "message": "¡Hola! Puedo ayudarte a explorar ecosistemas y biodiversidad de Colombia. Prueba:",
    "examples": [
        "¿Cuánta cobertura natural hay en Antioquia?",
        "Muéstrame la capa de coberturas del suelo",
        "¿Cuáles son los 5 departamentos con mayor porcentaje de cobertura transformada?",
        "¿Qué datasets puedes consultar?"
    ]
}
```

### Modelos de lenguaje (`llm`)

```json
"llm": {
    "user_provided": true,
    "default_endpoint": "https://openrouter.ai/api/v1/",
    "transcription_model": { "value": "gemma" },
    "models": [
        { "value": "qwen/qwen3-235b-a22b", "label": "Qwen3 235B (créditos)" },
        { "value": "google/gemini-2.5-flash", "label": "Gemini Flash (créditos)" }
    ]
}
```

| Campo | Qué hace |
|---|---|
| `user_provided` | `true`: cada persona ingresa su propia API key en ⚙️ (modo *BYOK*, "trae tu propia llave"). La clave se guarda solo en su navegador. |
| `default_endpoint` | API compatible con OpenAI a la que se envían las peticiones. |
| `models[].value` | ID exacto del modelo en ese proveedor (en OpenRouter, el que aparece en la página del modelo). |
| `models[].label` | Nombre que ve la persona en el selector. |
| `transcription_model` | Modelo para dictar por voz. Si se omite, no aparece el botón de micrófono. |

**Cómo elegir modelos:**

- **Deben soportar *tool-calling*.** Sin eso, el agente no puede usar ninguna
  tool. En OpenRouter, filtra por *Tools* en el listado de modelos.
- Los modelos grandes siguen mejor las reglas del prompt (por ejemplo,
  "llama `get_local_schema` antes de escribir SQL"). Los pequeños tienden a
  inventar nombres de columnas.
- Los modelos `:free` y `-exp` cambian o desaparecen con frecuencia: revisa
  que los IDs de la lista sigan existiendo.
- Mantén pocos modelos, probados, y documenta en el `label` cuáles requieren
  créditos.

En Kubernetes los modelos se definen del lado del servidor (`config.json`); ver
[07 — Despliegue](07-despliegue.md).

### Capas (`collections`)

Cada entrada de `collections` apunta a una colección STAC y elige qué *assets*
mostrar:

```json
{
    "collection_id": "Coberturas",
    "collection_url": "./coberturas-stac.json",
    "assets": [
        {
            "id": "2020",
            "display_name": "Coberturas del suelo (2020)",
            "group": "Ecosistemas Colombia",
            "visible": true,
            "colormap": "rdylgn",
            "rescale": "1,3",
            "nodata": 0,
            "legend_type": "categorical",
            "legend_label": "Grado de conservación",
            "legend_classes": [
                { "label": "Natural", "color": "#1B7A8A" },
                { "label": "Secundaria", "color": "#E8B21C" },
                { "label": "Transformada", "color": "#6B2D3E" }
            ]
        }
    ]
}
```

#### Nivel colección

| Campo | Qué hace |
|---|---|
| `collection_id` | **Debe coincidir exactamente con el `"id"` del JSON de la colección STAC.** Si no coincide, la capa no aparece y no hay error visible. |
| `collection_url` | URL directa al JSON de la colección (puede ser relativa, como `./coberturas-stac.json`). Evita buscarla en el catálogo raíz. |
| `group` | Grupo del menú de capas: texto, u objeto `{"name": "...", "collapsed": true}`. |
| `assets` | Qué assets mostrar. Si se omite, se cargan todos los visuales. |

#### Nivel asset — raster (COG)

| Campo | Qué hace |
|---|---|
| `id` | **Obligatorio.** Clave del asset dentro de la colección STAC (en Coberturas: `"2020"`). |
| `display_name` | Nombre en el menú de capas. |
| `visible` | Si arranca encendida (default `false`). |
| `colormap` | Paleta de TiTiler (`viridis`, `reds`, `rdylgn`…). |
| `rescale` | Rango `"min,max"` de valores para la paleta. |
| `nodata` | Valor que se dibuja transparente. |
| `legend_type` | `"categorical"` para clases; si se omite, leyenda continua. |
| `legend_label` | Título de la leyenda. |
| `legend_classes` | Lista `{label, color}` para la leyenda categórica. |

#### Nivel asset — vector (PMTiles)

| Campo | Qué hace |
|---|---|
| `id`, `display_name`, `visible`, `group` | Igual que en raster. |
| `default_style` | Propiedades de pintura de MapLibre (`fill-color`, `fill-opacity`…). |
| `outline_style` | Pintura de una capa de contorno automática (`line-color`, `line-width`…). |
| `default_filter` | Filtro de MapLibre aplicado al cargar. |
| `tooltip_fields` | Atributos que se muestran al pasar el cursor. |
| `layer_type` | Solo `"line"` (para líneas) o `"circle"` (para puntos). Ver advertencia abajo. |
| `versions`, `default_version` | Varias versiones de una misma capa con un selector. |

> ⚠️ **Nunca uses `"layer_type": "line"` para dibujar el contorno de
> polígonos:** MapLibre no dibuja nada y no muestra error. Para ver solo el
> borde usa `outline_style` y pon `"fill-opacity": 0` en `default_style`.

> ⚠️ **Filtros de MapLibre:** usa la forma moderna
> `["match", ["get", "campo"], ["v1", "v2"], true, false]`. La forma antigua
> `["in", "campo", "v1", "v2"]` se ignora en silencio.

En [`examples/`](../examples/) hay una configuración con muchos ejemplos de
capas vectoriales (estilos por categoría, filtros, líneas, tooltips).

---

## `system-prompt.md`

Es el texto que el agente recibe como instrucciones permanentes. geo-agent le
agrega automáticamente un resumen del catálogo de capas, así que el prompt no
necesita listar los datasets.

### Qué sí va en el prompt

- **Contexto de dominio que las tools no dan.** Ejemplo nuestro: *"Ningún
  dataset de coberturas tiene columna `departamento`: el departamento vive en
  `departamentos_h8`; cruza por la columna `hN`"*.
- **La regla de los catálogos.** Cuál es el catálogo STAC (capas), cuál el SQL
  (parquet H3) y cuál el de Postgres, y que sus IDs no coinciden.
- **Cuándo usar mapa y cuándo SQL.** Por ejemplo: *"las preguntas de cantidad
  siempre van por SQL, nunca por `set_filter`"* (los rasters no se pueden
  filtrar).
- **Trampas entre datasets.** Por ejemplo: nombres de departamento en
  MAYÚSCULAS y sin tildes (`QUINDIO`).
- **Estilo y límites.** Por ejemplo: *"eres una herramienta de datos, no una
  asesora de política pública"*.

### Qué no va en el prompt

- **Listas de columnas o rutas de archivos.** Se desactualizan y contradicen a
  las tools. En su lugar, indica *"llama `get_local_schema` antes de escribir SQL"*.
- **Muchos ejemplos de SQL con rutas fijas.** El modelo los copia literalmente
  aunque ya no existan.
- **Descripciones de datasets** que ya están en el catálogo STAC.

### Estructura actual

| Sección | Para qué |
|---|---|
| *Descubrir los datos* | Los tres catálogos y la regla dura "no inventes rutas" |
| *Qué herramienta usar* | Tabla intención → tool |
| *Guías de SQL* | Filtros, mayúsculas, resoluciones H3, reportar por clase |
| *Estilo* | Tono y límites |

**Cuándo editarlo:** cuando el agente se equivoca *de la misma forma* varias
veces. Agrega una regla concreta, en positivo cuando se pueda, y prueba con la
misma pregunta. Revisa en el bloque desplegable de cada tool qué hizo el agente
antes de culpar al prompt.

---

## `index.html`

Carga la librería y sus dependencias desde CDN. Normalmente no se edita, salvo:

- **`<title>`**: el título de la pestaña del navegador.
- **La versión del core**: las cuatro URLs
  `https://cdn.jsdelivr.net/gh/boettiger-lab/geo-agent@<versión>/app/…`
  (tres CSS y `main.js`) deben tener **la misma** versión. Ver
  [07 — Despliegue](07-despliegue.md#actualizar-la-versión-del-core).

Las librerías de terceros (MapLibre, PMTiles, h3-js, marked, DOMPurify,
highlight.js) tienen hashes de integridad (`integrity="sha384-…"`). **No los
edites a mano**: si el hash no coincide, el navegador bloquea el script. Solo
cambian cuando se cambia la versión de esa librería, y en ese caso se copian
del `index.html` de la versión correspondiente de geo-agent.

---

**Anterior:** [04 — Instalación local](04-instalacion-local.md) ·
**Siguiente:** [06 — Agregar datos](06-agregar-datos.md)
