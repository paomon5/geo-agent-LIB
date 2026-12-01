# geo-agent-LIB

**Un mapa de Colombia con el que se conversa.** Escribes una pregunta en
lenguaje natural —*"¿cuánta cobertura natural hay en Antioquia?"*— y un agente
de inteligencia artificial decide qué datos consultar, ejecuta el análisis
(SQL sobre datos geoespaciales) y te responde con cifras y con capas en el mapa.

```
Tú:      ¿Cuánta cobertura natural hay en Antioquia?
Agente:  [consulta los datasets disponibles → cruza coberturas con departamentos]
         En Antioquia (~63.020 km²) la cobertura es:
           Transformada  36.933 km²  (58,7 %)
           Secundaria    20.190 km²  (32,0 %)
           Natural        5.887 km²  ( 9,4 %)
```

Este repositorio es la **app configurada** y el **punto de entrada a toda la
documentación**. Está construida sobre
[geo-agent](https://github.com/boettiger-lab/geo-agent) (boettiger-lab), una
librería de código abierto que aporta el mapa, el chat y el agente, y se
complementa con nuestro servidor MCP,
[local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server), que se
alimenta con nuestros datos propios.

## Las tres piezas

```mermaid
flowchart LR
    U(("Persona"))
    subgraph Navegador
        APP["<b>geo-agent-LIB</b> (este repo)<br/>configuración: capas, prompt, modelos"]
        CORE["<b>geo-agent</b> (librería, vía CDN)<br/>mapa + chat + agente"]
    end
    LLM[["Modelo de lenguaje<br/>(OpenRouter)"]]
    MCP["<b>local-mcp-server</b><br/>SQL sobre datos H3<br/>(+ Postgres opcional)"]
    STAC[("Catálogo STAC<br/>capas visuales")]

    U <--> CORE
    APP -->|configura| CORE
    CORE <-->|razonamiento| LLM
    CORE <-->|MCP: consultas| MCP
    CORE -->|capas del mapa| STAC
```

| Pieza | Qué aporta | Dónde vive |
|---|---|---|
| **geo-agent-LIB** | *Qué* datos se muestran, *cómo* se comporta el agente, qué modelos se ofrecen. Solo configuración: no hay JavaScript propio. | Este repositorio |
| **geo-agent** | El *motor*: mapa MapLibre, interfaz de chat, ciclo del agente, cliente MCP. | [boettiger-lab/geo-agent](https://github.com/boettiger-lab/geo-agent), cargado desde CDN |
| **local-mcp-server** | Los *datos consultables*: ejecuta SQL (DuckDB) sobre nuestros datasets indexados en hexágonos H3. | [PEM-Humboldt/local-mcp-server](https://github.com/PEM-Humboldt/local-mcp-server) |

## Inicio rápido (≈ 15 minutos)

Necesitas [conda](https://docs.conda.io/en/latest/miniconda.html) (o Python
≥ 3.11 para usar venv), Git y una API key de [OpenRouter](https://openrouter.ai/keys).
Todo se instala dentro de **un ambiente aislado** llamado `geoagent`, que
sirve para los dos repositorios.

```bash
# 1. Servidor de datos (terminal 1)
git clone https://github.com/PEM-Humboldt/local-mcp-server.git
cd local-mcp-server
conda env create -f environment.yml    # una sola vez (incluye GDAL)
conda activate geoagent
# ...genera al menos un dataset en data/ (ver docs/04-instalacion-local.md, paso 3)
python -m geoagent_mcp                 # → http://127.0.0.1:8001/mcp

# 2. La app (terminal 2)
git clone https://github.com/paomon5/geo-agent-LIB.git
cd geo-agent-LIB
conda activate geoagent
python -m http.server 8000             # → http://localhost:8000
```

¿Prefieres venv en vez de conda? Ver
[docs/04 — paso 2](docs/04-instalacion-local.md#2-crear-el-ambiente-e-instalar-el-servidor-mcp).

Abre <http://localhost:8000>, pega tu API key en ⚙️ **Configuración** del chat
y pregunta algo. La guía completa, con verificaciones en cada paso, está en
[docs/04-instalacion-local.md](docs/04-instalacion-local.md).

## Documentación

Léela en orden si es tu primera vez: cada documento sigue la misma pregunta de
ejemplo (*"¿cuánta cobertura natural hay en Antioquia?"*) desde un ángulo
distinto.

| # | Documento | Responde a |
|---|---|---|
| 1 | [¿Qué es geo-agent?](docs/01-que-es-geoagent.md) | ¿Qué problema resuelve? ¿Qué es un agente? ¿Qué son STAC y H3? |
| 2 | [¿Qué es un MCP?](docs/02-que-es-mcp.md) | ¿Cómo consulta datos el agente? ¿Qué es una *tool*? |
| 3 | [Arquitectura](docs/03-arquitectura.md) | ¿Qué pasa, paso a paso, cuando hago una pregunta? |
| 4 | [Instalación local](docs/04-instalacion-local.md) | ¿Cómo lo levanto en mi computador y verifico que funciona? |
| 5 | [Configuración](docs/05-configuracion.md) | ¿Qué significa cada campo de `layers-input.json`? ¿Cómo escribo el prompt? |
| 6 | [Agregar datos](docs/06-agregar-datos.md) | ¿Cómo agrego una capa al mapa? ¿Y un dataset consultable por SQL? |
| 7 | [Despliegue](docs/07-despliegue.md) | ¿Cómo lo publico para otras personas? |
| 8 | [Solución de problemas](docs/08-solucion-problemas.md) | No carga, no responde, responde mal… |
| 9 | [Cómo editar los repositorios](docs/09-como-editar-los-repositorios.md) | ¿Cómo hago un cambio? ¿Si cambio algo aquí, qué más tengo que cambiar allá? |
| — | [Glosario](docs/glosario.md) | STAC, COG, PMTiles, H3, MCP, DuckDB, BYOK… |

## Estructura del repositorio

```
geo-agent-LIB/
├── index.html            ← página: carga el core de geo-agent desde CDN (versión fijada)
├── layers-input.json     ← capas del mapa, URL del MCP, modelos LLM, vista inicial
├── system-prompt.md      ← instrucciones del agente: dominio, reglas, estilo
├── coberturas-stac.json  ← colección STAC local de Coberturas (servida por la misma app)
├── docs/                 ← documentación (empieza por la tabla de arriba)
├── examples/             ← configuraciones de referencia
├── k8s/                  ← manifiestos de Kubernetes (heredados de la plantilla, ver docs/07)
├── .github/workflows/    ← despliegue a GitHub Pages
├── AGENTS.md / CLAUDE.md ← contexto para asistentes de IA que editen este repo
└── CHANGELOG.md
```

## Versiones

| Componente | Versión | Dónde se define |
|---|---|---|
| geo-agent (core) | commit `24020ac1` | `index.html` (4 URLs de jsDelivr) |
| local-mcp-server | 0.2.0 | `pyproject.toml` de ese repo |
| MapLibre GL JS | 5.22.0 | `index.html` |
| MCP SDK (JS) | 1.12.0 | `index.html` (importmap) |

Cambia la versión del core de forma deliberada y probando: ver
[docs/07-despliegue.md](docs/07-despliegue.md#actualizar-la-versión-del-core).

## Créditos y licencia

Creado a partir de la plantilla
[geo-agent-template](https://github.com/boettiger-lab/geo-agent-template) de
boettiger-lab; el core [geo-agent](https://github.com/boettiger-lab/geo-agent)
se distribuye bajo Apache 2.0. Este repositorio se distribuye bajo licencia
MIT (ver [LICENSE](LICENSE)).

La documentación completa de la librería original (en inglés) está en
<https://boettiger-lab.github.io/geo-agent/>.
