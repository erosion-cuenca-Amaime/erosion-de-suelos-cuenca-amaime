# Erosión de suelos en la cuenca del río Amaime

Estimación de la pérdida de suelo y de la susceptibilidad a la erosión en la cuenca del río Amaime (Valle del Cauca, Colombia) con el modelo **RUSLE** (*Revised Universal Soil Loss Equation*). El análisis combina información de 117 parcelas de campo con series mensuales de **Sentinel-2** (NDVI/EVI) y **CHIRPS** (precipitación) para 2021–2025.

**Geovisor interactivo:** [`docs/mapa-deslizamientos.html`](docs/mapa-deslizamientos.html), publicado con GitHub Pages (ver [Geovisor](#geovisor)).

---

## Contenido

- [Modelo](#modelo)
- [Datos](#datos)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Resultados](#resultados)
- [Geovisor](#geovisor)
- [Cómo reproducir el análisis](#cómo-reproducir-el-análisis)
- [Limitaciones](#limitaciones)

---

## Modelo

La pérdida de suelo se calcula como:

```
A = R × K × LS × C × P
```

| Factor | Significado | Fuente en este proyecto |
|---|---|---|
| **R** | Erosividad de la lluvia | Precipitación mensual CHIRPS (2021–2025) |
| **K** | Erodabilidad del suelo | 117 parcelas de campo, interpoladas |
| **LS** | Longitud y grado de la pendiente | DEM Copernicus GLO-30, método de Mitasova; clasificado según Lu et al. (2020) |
| **C** | Cobertura vegetal | NDVI/EVI mensual de Sentinel-2: `C = clip((1 − índice) / 2, 0, 1)` (Durigon et al., 2014) |
| **P** | Prácticas de conservación | 117 parcelas de campo, interpoladas |

`A` se calcula para cada uno de los 60 meses, en dos variantes: con el factor C derivado del **NDVI** y con el derivado del **EVI**. Los rásteres de pérdida de suelo son el **promedio de los 60 valores mensuales** y están en **t/ha/mes**, no son totales anuales.

### Índices de vegetación (Sentinel-2)

- Colección `COPERNICUS/S2_SR_HARMONIZED` de Google Earth Engine (reflectancia de superficie, nivel 2A).
- Las bandas B2 (azul), B4 (rojo) y B8 (NIR) se multiplican por el **factor de escala 0.0001** antes de calcular los índices, para pasar a reflectancia (0–1). La versión *harmonized* ya corrige el desplazamiento radiométrico (`BOA_ADD_OFFSET`) que ESA introdujo en 2022.
- Máscara de nubes con `QA60` y `SCL` (se excluyen sombras, nubes y cirros: clases 3, 8, 9, 10 y 11).
- Compuesto mensual: mediana de hasta 10 escenas con menor nubosidad.
- EVI = 2.5 · (NIR − Rojo) / (NIR + 6·Rojo − 7.5·Azul + 1). Se descartan los píxeles con denominador menor que 0.20 en valor absoluto.

### Sistema de referencia

- Cálculos en **EPSG:3115** (MAGNA-SIRGAS / Colombia Bogotá), con celdas de **30 m**.
- LS, CHIRPS y Sentinel-2 comparten la misma grilla nativa y se combinan sin remuestreo.
- Área de estudio: polígono de la cuenca (HydroBASINS nivel 12), ~1 510 km².

---

## Datos

| Insumo | Origen | ¿Incluido en el repositorio? |
|---|---|---|
| Sentinel-2 SR harmonized | Google Earth Engine | No. Se descarga con el notebook |
| CHIRPS diario | Google Earth Engine (`UCSB-CHG/CHIRPS/DAILY`) | No. Se descarga con el notebook |
| DEM Copernicus GLO-30 | Google Earth Engine | No. Se descarga con el notebook |
| Datos de las 117 parcelas | Trabajo de campo y tesis de grado | **No.** Son datos de terceros; deben ubicarse manualmente en `Entrada/` |
| Polígono de la cuenca | HydroBASINS | No; va en `Entrada/` |

---

## Estructura del repositorio

```
.
├── notebooks/
│   └── RUSLE_PIPELINE_COMPLETO.ipynb    # Flujo completo: descarga, factores, RUSLE, validación, mapas
├── RESULTADOS/
│   ├── 01_FACTORES_RUSLE/                # Factores K, LS, C y P (tablas, estadísticas, ráster)
│   ├── 02_PERDIDA_SUELO_RUSLE/           # Pérdida de suelo A (NDVI y EVI), t/ha/mes
│   ├── 03_SUSCEPTIBILIDAD/               # Índice de susceptibilidad (NDVI y EVI)
│   ├── 04_CHIRPS/                        # Precipitación mensual y cobertura en la cuenca
│   ├── 05_BASE_DATOS_PROCESADA/          # Identificación de parcelas y trazabilidad de variables
│   ├── 06_VALIDACION/                    # Comparaciones, validación de rásteres e informes
│   └── 07_KRIGING_FACTOR_C_Y_CORRELACIONES/  # Kriging del factor C y correlaciones anuales
└── docs/
    ├── index.html                        # Entrada del geovisor (GitHub Pages)
    └── mapa-deslizamientos.html          # Geovisor interactivo
```

Cada carpeta de `RESULTADOS/` se organiza en `RASTER/` (GeoTIFF), `MAPAS/` (PNG), `TABLAS/` (CSV) y `ESTADISTICAS/` (CSV). El índice completo de archivos generados está en [`RESULTADOS/06_VALIDACION/INFORMES/Resumen_archivos_generados.csv`](RESULTADOS/06_VALIDACION/INFORMES/Resumen_archivos_generados.csv).

---

## Resultados

| | |
|---|---|
| ![Factor LS](RESULTADOS/01_FACTORES_RUSLE/FACTOR_LS/MAPAS/Factor_LS.png) | ![Pérdida de suelo (NDVI)](RESULTADOS/02_PERDIDA_SUELO_RUSLE/MAPAS/A_USLE_promedio_NDVI.png) |
| **Factor LS** | **Pérdida de suelo promedio mensual (variante NDVI)** |
| ![Susceptibilidad](RESULTADOS/03_SUSCEPTIBILIDAD/MAPAS/Susceptibilidad_promedio_NDVI.png) | ![CHIRPS](RESULTADOS/04_CHIRPS/MAPAS/CHIRPS_promedio.png) |
| **Susceptibilidad promedio (variante NDVI)** | **Precipitación promedio mensual (CHIRPS)** |

### Principales salidas

| Producto | Archivo |
|---|---|
| Pérdida de suelo, variante NDVI | `RESULTADOS/02_PERDIDA_SUELO_RUSLE/RASTER/A_USLE_promedio_mensual_NDVI_ton_ha_mes.tif` |
| Pérdida de suelo, variante EVI | `RESULTADOS/02_PERDIDA_SUELO_RUSLE/RASTER/A_USLE_promedio_mensual_EVI_ton_ha_mes.tif` |
| Serie mensual de pérdida de suelo | `RESULTADOS/02_PERDIDA_SUELO_RUSLE/TABLAS/A_USLE_mensual_2021_2025.csv` |
| Susceptibilidad (NDVI / EVI) | `RESULTADOS/03_SUSCEPTIBILIDAD/RASTER/` |
| Factor LS (continuo y clasificado) | `RESULTADOS/01_FACTORES_RUSLE/FACTOR_LS/RASTER/` |
| Precipitación promedio mensual | `RESULTADOS/04_CHIRPS/RASTER/CHIRPS_promedio_mensual_mm.tif` |
| Factor C por kriging (10 m) y su varianza | `RESULTADOS/07_KRIGING_FACTOR_C_Y_CORRELACIONES/RASTER/` |

### Validación

- **Factor LS:** el ráster reproduce los valores de LS de las parcelas de referencia, con una correlación de 0.999 y una razón mediana de 1.00 en los 117 puntos.
- **CHIRPS:** cobertura del 100 % dentro de la cuenca en los 60 meses.
- **Correlaciones (carpeta 07):** Shapiro-Wilk para normalidad y Spearman para correlación; Friedman y Wilcoxon con corrección de Holm para comparar años.

---

## Geovisor

`docs/mapa-deslizamientos.html` es un visor web autónomo, con las capas incrustadas, que muestra la erosividad, la pérdida de suelo y la susceptibilidad sobre la cuenca.

Para publicarlo como página web: **Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, carpeta `/docs`**. Queda disponible en
`https://erosion-cuenca-amaime.github.io/erosion-de-suelos-cuenca-amaime/`.

> El archivo pesa ~90 MB, por lo que puede tardar en cargar con conexiones lentas.

---

## Cómo reproducir el análisis

1. **Entorno (Python 3.10 o superior):**
   ```bash
   pip install earthengine-api numpy pandas geopandas rasterio matplotlib scipy openpyxl
   ```
2. **Google Earth Engine:** autentíquese con `earthengine authenticate` y, en la sección 1B del notebook, cambie `EE_PROJECT` por el ID de su proyecto.
3. **Insumos:** cree la carpeta `Entrada/` en la raíz del repositorio y copie allí los datos de las parcelas y el polígono `Cuenca_Amaime.geojson`.
4. **Ejecución:** abra `notebooks/RUSLE_PIPELINE_COMPLETO.ipynb` **desde la carpeta `notebooks/`** y ejecútelo en orden. Las imágenes que ya estén en `Salida/` no se vuelven a descargar.

Las carpetas `Entrada/` y `Salida/` están excluidas en `.gitignore`: contienen datos de terceros y archivos intermedios de más de 100 MB.

---

## Limitaciones

- **K y P** provienen de 117 parcelas y se interpolan al resto de la cuenca, así que su incertidumbre aumenta lejos de los puntos de muestreo.
- **Kriging del factor C:** la estructura espacial es débil (efecto pepita ~83 % del *sill*; r de validación cruzada = 0.38). La superficie interpolada es casi plana (0.057–0.114) y no reproduce los valores extremos de las parcelas. La varianza del kriging se entrega como medida de incertidumbre.
- **Nubosidad:** en meses muy nublados, el compuesto de Sentinel-2 puede tener píxeles sin dato. El enfoque B de la carpeta 07 (umbral ≤ 10 % de nubes) conserva entre 36 y 117 parcelas, según el año.
