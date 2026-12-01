# 6. Agregar datos

> **Pregunta guía:** *"¿Cuánta cobertura natural hay en Antioquia?"*
> En este documento: cómo se agregaron los datos que responden esa pregunta,
> para repetir el proceso con un dataset nuevo (páramos, humedales, áreas
> protegidas…).

Recuerda la regla de [01](01-que-es-geoagent.md#la-idea-más-importante-dos-catálogos-distintos):
**ver** un dato y **calcular** con él son dos caminos distintos. Decide cuáles
necesitas:

| Quiero que la persona pueda… | Camino | Repositorio |
|---|---|---|
| Ver el dato en el mapa | **A. Capa visual** (STAC) | geo-agent-LIB |
| Obtener cifras del dato (áreas, %, rankings, cruces) | **B. Dataset SQL** (parquet H3) | local-mcp-server |
| Ambas cosas (lo normal) | A + B, con nombres coherentes | ambos |

---

## A. Capa visual

### A1. Publicar el archivo

El mapa lee los datos directamente desde una URL pública, por partes:

- **Raster** → Cloud-Optimized GeoTIFF (COG). Si tienes un GeoTIFF normal:
  `gdal_translate entrada.tif salida_cog.tif -of COG -co COMPRESS=DEFLATE`
- **Vector** → PMTiles (se genera, por ejemplo, con
  [tippecanoe](https://github.com/felt/tippecanoe)).

Súbelo a un almacenamiento accesible por HTTPS (p. ej. Azure Blob Storage,
como el COG de Coberturas). Para rasters, el servicio TiTiler (`titiler_url`)
también debe poder leer esa URL.

### A2. Describirlo en una colección STAC

Dos opciones:

- **En el catálogo STAC institucional** (recomendado): la colección queda
  disponible para cualquier app.
- **Como archivo JSON en este repo**, como
  [`coberturas-stac.json`](../coberturas-stac.json). Es útil para pruebas o
  datos que solo usa esta app.

Lo mínimo que necesita la colección:

```json
{
    "id": "Paramos",
    "type": "Collection",
    "stac_version": "1.0.0",
    "title": "Complejos de páramo de Colombia",
    "description": "…",
    "license": "other",
    "extent": { "spatial": { "bbox": [[-79, -4.2, -66.8, 12.5]] },
                "temporal": { "interval": [["2020-01-01T00:00:00Z", null]] } },
    "assets": {
        "pmtiles": {
            "href": "https://…/paramos.pmtiles",
            "type": "application/vnd.pmtiles",
            "roles": ["data"],
            "vector:layers": ["paramos"]
        }
    },
    "links": []
}
```

Para PMTiles, `vector:layers` debe tener el nombre de la capa interna del
archivo; si falta o está mal, la capa no se dibuja.

### A3. Verificar los IDs (no adivinar)

```bash
curl -s <URL_DE_LA_COLECCION> | python3 -c "
import json, sys
d = json.load(sys.stdin)
print('collection_id:', d['id'])
for k, v in d.get('assets', {}).items():
    print(f'  asset: {k}  type: {v.get(\"type\",\"\")}  vector:layers: {v.get(\"vector:layers\",\"-\")}')
"
```

### A4. Agregarla a `layers-input.json`

```json
{
    "collection_id": "Paramos",
    "collection_url": "https://…/paramos/collection.json",
    "assets": [
        {
            "id": "pmtiles",
            "display_name": "Complejos de páramo",
            "group": "Ecosistemas Colombia",
            "default_style": { "fill-color": "#2E7D32", "fill-opacity": 0.4 },
            "outline_style": { "line-color": "#1B5E20", "line-width": 1 },
            "tooltip_fields": ["NM_UA"]
        }
    ]
}
```

Todos los campos están en [05 — Configuración](05-configuracion.md#capas-collections).

✅ **Verificación:** recarga la app. La capa aparece en el menú y se dibuja al
encenderla. Pregunta al chat *"muéstrame los páramos"*: debe usar `show_layer`.

---

## B. Dataset SQL

### B1. Convertir a H3

Con los scripts de `local-mcp-server/etl/` (detalle en su
[README](https://github.com/PEM-Humboldt/local-mcp-server/blob/master/etl/README.md)):

```bash
cd local-mcp-server

# Raster categórico → una fila por hexágono con la clase mayoritaria
python etl/tif_to_h3_parquet.py --stac-item <URL_ITEM_STAC> \
    --output data/humedales_h8.parquet \
    --resolution 8 --parent-resolutions "6,0" --labels "1=Humedal"

# Vector → una fila por (polígono, hexágono), conservando atributos
python etl/vector_to_h3_parquet.py --source data_raw/paramos.geojson \
    --output data/paramos_h8.parquet \
    --resolution 8 --parent-resolutions "6,0" \
    --keep-columns NM_UA,COD_CMPLJ
```

Recomendaciones:

- **Raster categórico → usa siempre `--labels`.** El parquet tendrá una columna
  de texto `class_label`, y el agente no dependerá de códigos numéricos que
  puede malinterpretar.
- **Raster continuo** (elevación, temperatura…) → `--agg avg`, sin `--labels`.
- **Incluye resoluciones padre** (`--parent-resolutions "6,0"`): permiten
  cruzar con datasets de otra resolución sin recalcular.
- **Prueba primero en h6**: es rápido. Deja h8 para la versión definitiva.

### B2. Nombrar bien el archivo

El nombre del archivo sin `.parquet` es el `dataset_id` que ve el agente.
Convención: `<tema>[_<recorte>]_h<resolución>.parquet`.

**Empieza el nombre con el ID de la colección STAC** (sin distinguir
mayúsculas ni signos): la tool `get_stac_details` empareja por nombre, así que
`coberturas_h8.parquet` queda vinculado a la capa `Coberturas` y `paramos_h8`
a la capa `Paramos`. Así, cuando el agente pregunta por el esquema de una capa
del mapa, recibe directamente el dataset SQL correspondiente.

### B3. Reiniciar el servidor

```bash
python -m geoagent_mcp
# Datasets encontrados: 3 → ['coberturas_h8', 'departamentos_h8', 'paramos_h8']
```

`list_local_datasets` detecta archivos nuevos sin reiniciar, pero la
descripción de la tool `query` (que el agente lee) lista los datasets
disponibles al arrancar. Reinicia para que quede al día.

✅ **Verificación:** pregunta al chat *"¿qué datasets puedes consultar?"* y
luego una pregunta con cifras sobre el nuevo dato, por ejemplo *"¿cuántos km²
de páramo hay en Boyacá?"*. Abre el bloque de cada tool en el chat para ver
el SQL que generó.

### B4. Documentar lo que el agente no puede adivinar

Si el dato tiene particularidades (códigos con significado especial, unidades,
una fila por evento y no por lugar…), agrégalas a
[`system-prompt.md`](../system-prompt.md) siguiendo
[05 — Configuración](05-configuracion.md#system-promptmd). No listes columnas:
eso lo resuelve `get_local_schema`.

---

## C. Datos en Postgres

Si el dato ya vive en la base PostgreSQL/PostGIS, no hace falta convertirlo: el
agente lo consulta con `query_pg`. Lo que sí conviene es describirlo en
`local-mcp-server/pg-guide.md` (qué tabla usar para cada tipo de pregunta,
cómo se unen las tablas, valores codificados), porque esas notas se le
entregan al agente junto con la lista de tablas.

---

## Lista de comprobación

- [ ] Archivo publicado (COG o PMTiles) y accesible por HTTPS
- [ ] Colección STAC con `id` y claves de asset verificadas
- [ ] Entrada en `layers-input.json` con `collection_id` idéntico al `id` STAC
- [ ] Parquet H3 en `data/`, con `class_label` si es categórico
- [ ] Nombre del parquet empieza por el ID de la colección STAC
- [ ] Servidor MCP reiniciado
- [ ] Probado: una pregunta visual y una pregunta con cifras
- [ ] Particularidades del dato documentadas en `system-prompt.md` (si aplica)
- [ ] Ejemplo de bienvenida actualizado (si aplica)

---

**Anterior:** [05 — Configuración](05-configuracion.md) ·
**Siguiente:** [07 — Despliegue](07-despliegue.md)
