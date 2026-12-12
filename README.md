# CDMX Connectivity Knowledge Graph (`cdmx-connectivity-kg`)

Proyecto de **Interoperabilidad de Datos (UTPL)** orientado a construir, publicar y consultar un **Grafo de Conocimiento (Knowledge Graph) en RDF** sobre la conectividad pública y espacios de trabajo en la **Ciudad de México (CDMX)**, integrando tres fuentes heterogéneas:

1. **ADIP CDMX** — Puntos de acceso Wi-Fi gratuito (`35,350` puntos y `11` programas de conectividad).
2. **OpenStreetMap (Overpass API)** — Espacios de trabajo y cafés con Wi-Fi (`152` espacios: `145` `vocab:WifiCafe` y `7` `vocab:CoworkingSpace`).
3. **INEGI Censo 2020** — Indicadores demográficos y de acceso a internet en las `16` alcaldías (`vocab:Borough` + `schema:Observation`).

---

## Estructura del repositorio

```text
cdmx-connectivity-kg/
├── Entregable_1_CDMX/
│   └── ENTREGABLE 1.docx                         # Especificación, fuentes y preguntas de competencia
├── Entregable_2_CDMX/
│   ├── datos_extraidos_csv/                      # 3 CSV limpios usados como entrada del Entregable 3
│   ├── figuras/                                  # Gráficas exploratorias y diagrama del modelo RDF
│   ├── modelo_datos/
│   │   └── modelo_ontologico_cdmx.ttl            # TBox / vocabulario ontológico (prefijo vocab:)
│   ├── 00-2025-wifi_gratuito_en_cdmx.xlsx        # Insumo crudo ADIP Wi-Fi
│   ├── iter_09_2020_csv.zip                      # Insumo crudo INEGI 2020
│   ├── Entregable_2_Extraccion_Modelado_CDMX.ipynb
│   └── Entregable_2_Extraccion_Modelado_CDMX.html
└── Entregable_3_CDMX/
    ├── rdf_generados/                            # Archivos Turtle (.ttl) listos para GraphDB
    │   ├── 01_tbox_ontology_cdmx.ttl             # Ontología / TBox (vocab:)
    │   ├── 02_boroughs_inegi_2020.ttl            # 16 alcaldías + observaciones censales 2020
    │   ├── 03_wifi_adip_cdmx.ttl                 # 35,350 puntos Wi-Fi + 11 programas
    │   └── 04_workspaces_osm_cdmx.ttl            # 152 espacios OSM + enlaces espaciales nearWifiPoint
    ├── capturas_graphdb/                         # Evidencias del repositorio en GraphDB
    ├── Entregable_3_Generacion_RDF_CDMX.ipynb
    ├── Entregable_3_Generacion_RDF_CDMX.html
    └── Informe_Final_3_Fases_CDMX.docx           # Informe consolidado de las 3 fases
```

---

## Cómo cargar el grafo en GraphDB

1. Abrir **GraphDB Workbench** (`http://localhost:7200/`).
2. Crear un repositorio (por ejemplo `cdmx_connectivity_kg`) con el ruleset **RDFS-Plus (Optimized)**.
3. Ir a **Import → User data → Upload RDF files** y cargar los 4 archivos de `Entregable_3_CDMX/rdf_generados/` en orden:
   - `01_tbox_ontology_cdmx.ttl`
   - `02_boroughs_inegi_2020.ttl`
   - `03_wifi_adip_cdmx.ttl`
   - `04_workspaces_osm_cdmx.ttl`
4. Verificar los conteos esperados en el repositorio:
   - **Tripletas explícitas:** `285,995`
   - **Tripletas inferidas (RDFS-Plus):** `71,323`
   - **Total:** `357,318`

---

## Cómo reproducir los notebooks

> **Importante:** Mantener el nombre de la carpeta `Entregable_2_CDMX/`, ya que `Entregable_3_Generacion_RDF_CDMX.ipynb` lee automáticamente los CSV limpios, el TBox y la Figura 4 desde `../Entregable_2_CDMX/`.

```bash
pip install pandas openpyxl rdflib matplotlib requests jupyter
```

1. Ejecutar `Entregable_2_CDMX/Entregable_2_Extraccion_Modelado_CDMX.ipynb`.
2. Ejecutar `Entregable_3_CDMX/Entregable_3_Generacion_RDF_CDMX.ipynb`.

---

## Prefijos principales del grafo

```turtle
@prefix vocab:  <http://datos.utpl.edu.ec/cdmx/ontology#> .
@prefix data:   <http://datos.utpl.edu.ec/cdmx/resource/> .
@prefix schema: <https://schema.org/> .
@prefix rdfs:   <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:    <http://www.w3.org/2001/XMLSchema#> .
```
