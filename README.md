# Geoportal Mapbox JS — Visualización de Rasters Meteorológicos

**Universidad San Francisco de Quito · Colegio de Posgrados**
**Maestría en Ciencia de Datos · Programación Avanzada**

> **Trabajo Final — Parte 2 de 2**
> *Desarrollo de un Pipeline en Python para el Downscaling de Imágenes Satelitales e Implementación de un Geoportal en Mapbox JS para la Representación de Rasters Meteorológicos con Adquisición de Datos en Google Earth Engine (Python API)*

---

## Descripción

Esta parte implementa la interfaz web interactiva (**frontend**) para visualizar los resultados del proceso de downscaling desarrollado en la Parte 1. El geoportal renderiza capas vectoriales (puntos de muestreo y polígonos de estudio) y rasters de temperatura procesados como teselas XYZ, usando **Mapbox GL JS** como motor de renderizado.

> **Nota:** Los tiles generados (`processed/tiles/`) **no se incluyen en este repositorio** por su volumen. Deben generarse localmente ejecutando el notebook `scripts/tiles_raster.ipynb` antes de levantar el servidor.

---

## Estructura del Repositorio

```
geoportal-mapbox/
│
├── raw/                          # Datos de entrada (no se modifican)
│   ├── colors/                   # Paletas de color para GDAL
│   │   ├── raster_referencia.txt
│   │   ├── temperatura_cruda_11km.txt
│   │   └── temperatura_downscaled_final.txt
│   ├── raster/                   # GeoTIFFs originales
│   │   ├── raster_referencia.tif
│   │   ├── temperatura_cruda_11km.tif
│   │   └── temperatura_downscaled_final.tif
│   └── vector/                   # Shapefiles de entrada
│
├── processed/                    # Salidas generadas localmente (ignoradas en git)
│   ├── tiles/                    # ⚠️ Generado por tiles_raster.ipynb — NO en git
│   │   ├── raster_referencia/
│   │   ├── temperatura_cruda_11km/
│   │   └── temperatura_downscaled_final/
│   ├── poligono.geojson          # Generado por prepare_data.ipynb
│   ├── puntos_1.geojson
│   └── puntos_2.geojson
│
├── scripts/                      # Notebooks de procesamiento
│   ├── prepare_data.ipynb        # 1. Vectores SHP → GeoJSON
│   ├── colors.ipynb              # 2. Genera paletas de color
│   └── tiles_raster.ipynb        # 3. GeoTIFFs → Tiles XYZ (gdal2tiles)
│
├── capas.json                    # Configuración centralizada de capas del mapa
├── index.html                    # Aplicación web (SPA con Mapbox GL JS)
├── environment.yml               # Entorno Conda reproducible
├── .gitignore
└── README.md
```

---

## Flujo de Trabajo

Los notebooks deben ejecutarse **en orden estricto** antes de levantar el servidor.

```
raw/vector/*.shp  ──►  [1. prepare_data]  ──►  processed/*.geojson
                                                        │
raw/raster/*.tif  ──►  [2. colors]        ──►  raw/colors/*.txt
                  │                                     │
                  └──►  [3. tiles_raster] ──►  processed/tiles/
                                                        │
                              capas.json ───────────────┴──►  index.html
```

### 1. Preparación de Vectores — `prepare_data.ipynb`

Convierte Shapefiles a GeoJSON reproyectado a **EPSG:4326** (requerido por Mapbox).

| Entrada | Salida |
|---------|--------|
| `raw/vector/*.shp` | `processed/*.geojson` |

### 2. Definición de Estilos — `colors.ipynb`

Genera archivos de texto que mapean valores de temperatura a colores (paletas Viridis, Magma, etc.) para ser consumidos por GDAL.

| Entrada | Salida |
|---------|--------|
| Rangos de temperatura definidos en el notebook | `raw/colors/*.txt` |

### 3. Generación de Teselas — `tiles_raster.ipynb`

Usa `gdal2tiles` para recortar los rasters en teselas PNG en estructura XYZ, optimizadas para carga web.

| Entrada | Salida |
|---------|--------|
| `raw/raster/*.tif` + `raw/colors/*.txt` | `processed/tiles/{capa}/{z}/{x}/{y}.png` |

> ⚠️ Este paso es el más costoso en tiempo y espacio en disco. Los tiles **no se suben a GitHub**.

---

## Configuración del Entorno

```bash
conda env create -f environment.yml
conda activate geoportal
```

**Dependencias principales:** `gdal`, `geopandas`, `jupyter`, `matplotlib`

---

## Configuración del Geoportal — `capas.json`

El comportamiento del mapa está controlado completamente por `capas.json`, sin valores hardcodeados en el HTML. Cada entrada define:

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único de la capa en Mapbox |
| `tipo` | `raster_tiles` \| `geojson_puntos` \| `geojson_poligono` |
| `ruta` | Ruta relativa al archivo GeoJSON o carpeta de tiles |
| `visible` | `true` \| `false` — visibilidad inicial al cargar |
| `estilo` | Objeto con colores, opacidad u otros parámetros visuales |
| `orden` | Entero que determina el orden de renderizado (mayor = encima) |

---

## Visualización

### Requisito: Token de Mapbox

El archivo `index.html` usa un token de acceso personal (`pk....`) para cargar los mapas base (Satélite, Calles, Relieve 3D). Si el repositorio se clona, debe reemplazarse por un token propio obtenido en [mapbox.com](https://mapbox.com).

### Levantar servidor local

Debido a restricciones CORS del navegador, `index.html` **no puede abrirse con doble clic**. Debe servirse desde un servidor local:

```bash
# Desde la raíz del proyecto
python -m http.server 8000
```

Luego abrir: **http://localhost:8000**

---

## .gitignore recomendado

```
# Tiles (volumen alto, se generan localmente)
processed/tiles/

# Archivos GeoJSON procesados (se regeneran con prepare_data.ipynb)
processed/*.geojson

# Entornos y caché
__pycache__/
.ipynb_checkpoints/
*.pyc
.env
```

---

## Relación con la Parte 1

| | Parte 1 (Pipeline Python + GEE) | Parte 2 (Geoportal) |
|---|---|---|
| **Objetivo** | Adquisición y downscaling de imágenes satelitales | Visualización web interactiva |
| **Tecnologías** | Python, Google Earth Engine API, NumPy, rasterio | Mapbox GL JS, GDAL, HTML/CSS/JS |
| **Salidas** | `temperatura_downscaled_final.tif` | Geoportal interactivo en el navegador |
| **Repositorio** | `pipeline-downscaling/` | `geoportal-mapbox/` *(este repo)* |

---

*Maestría en Ciencia de Datos — USFQ · 2025*