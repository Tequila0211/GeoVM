# PLAN CIENTÍFICO Y METODOLÓGICO: PROYECTO GeoVM
**Global Shallow Geothermal and Thermo-Active Geostructures Data & AI Framework**

---

## 1. Resumen Ejecutivo y Motivación Científica

La descarbonización de la demanda térmica urbana (calefacción, refrigeración y agua caliente sanitaria) requiere la integración masiva de sistemas geotérmicos someros (*Ground Source Heat Pumps - GSHP*) y geoestructuras termoactivas (*Energy Geostructures*, como pilotes energéticos, muros pantalla y túneles térmicos). 

A pesar de décadas de investigación, la literatura científica presenta una marcada fragmentación:
1. Los estudios primarios se encuentran dispersos en cientos de publicaciones con reportes incompletos de variables.
2. Existe una notable brecha entre los rendimientos predichos por modelos numéricos/simulaciones y el comportamiento térmico y operacional real (*in-situ*).
3. La evaluación integral que enlace **Geotecnia + Rendimiento Energético + Análisis de Ciclo de Vida (LCA) + Madurez de Gemelo Digital (Digital Twin)** apenas ha sido abordada a nivel de meta-análisis global.

El proyecto **GeoVM** nace para consolidar la mayor base de datos global estructurada en esta materia (1.564 casos / 773 estudios) y resolver sus vacíos mediante la integración sistemática con repositorios satelitales, climáticos, geológicos y energéticos de acceso abierto (**Open-Access**).

---

## 2. Diagnóstico Cuantitativo del Dataset Base

La base de datos original (`Geo_Final_CORREGIDO.xlsx`, 6.6 MB) ha sido analizada y catalogada en 8 dimensiones clave:

### Resumen de Dimensiones y Métricas
* **Total de Filas/Casos:** 1.564 registros.
* **Artículos Primarios Únicos:** 773 publicaciones indexadas.
* **Cobertura Geográfica:** >30 países (China: 340, EE. UU.: 136, Irán: 117, Italia: 105, Canadá: 69, España y resto de Europa: 250+).

```mermaid
pie title Distribución de Casos por Geografía Principal
    "China" : 340
    "Estados Unidos" : 136
    "Irán" : 117
    "Italia" : 105
    "Canadá" : 69
    "Otros países" : 797
```

### Inventario de Hojas y Estado de Completitud

| Hoja | Filas | Columnas | Completitud Alta (>70%) | Completitud Media (40-70%) | Variables Clave Contenidas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Original`** | 773 | 7 | 100% | 0% | Autores, Título, Revista, Año, DOI, Abstract. |
| **`0. Case index`** | 1.564 | 27 | 89% | 4% | ID de caso, país, ciudad, ubicación, tipo de infraestructura, uso principal. |
| **`1. Context & source`** | 1.564 | 64 | 41% | 6% | Zona climática, Köppen-Geiger, temperaturas mensuales, estacionalidad. |
| **`2. System & ground`** | 1.564 | 76 | 36% | 20% | Tipo de captador (BHE, pilote, túnel), número, profundidad, TRT, litología, conductividad. |
| **`3. Energy & perf.`** | 1.564 | 235 | 11% | 9% | Superficie, demandas térmicas (kWh/m²a), potencias pico, COP estacional, cobertura. |
| **`4. Carbon, LCA, cost`** | 1.564 | 100 | 20% | 1% | Límites del sistema, factores de emisión, ahorro de CO2, payback y costes. |
| **`5. Monitoring BIM DT`** | 1.564 | 91 | 35% | 29% | Sensores, variables monitorizadas, frecuencia, modelo BIM, nivel DTRL (1-5). |
| **`6. Quality & meta-an.`** | 1.564 | 85 | 96% | 1% | Tipo de dato (medido/simulado), riesgo de sesgo, aplicabilidad regional (Madrid). |

---

## 3. Protocolo de Enriquecimiento Geoespacial con Fuentes Open-Access

Aprovechando que el **98,5% de las filas cuenta con geolocalización administrativa (País + Ciudad)**, se implementa un pipeline de enriquecimiento determinista:

```mermaid
flowchart LR
    subgraph GeoVM["GeoVM Core Data"]
        A["1.564 Casos Georreferenciados<br/>(Lat / Lon / Año)"]
    end

    subgraph OpenAccess["Fuentes Abiertas Científicas"]
        B["Copernicus ERA5-Land & NASA POWER"]
        C["Köppen-Geiger 1-km Rasters"]
        D["ISRIC SoilGrids & GLiM"]
        E["Ember Climate & Electricity Maps"]
        F["EU Building Stock Observatory"]
    end

    subgraph Enriched["Dataset Enriquecido"]
        G["Series T(t), HDD18, CDD10"]
        H["Clasificación Climática Homogénea"]
        I["Litología y Conductividad Base"]
        J["Intensidad Carbono Red (gCO2/kWh)"]
        K["Líneas Base de Demanda (kWh/m2)"]
    end

    A --> B --> G
    A --> C --> H
    A --> D --> I
    A --> E --> J
    A --> F --> K
```

### Fórmulas de Imputación y Cálculo Directo:
1. **Grados-Día de Calefacción y Refrigeración:**
   $$\text{HDD}_{18} = \sum_{d=1}^{365} \max(0, 18 - T_{d}), \quad \text{CDD}_{10} = \sum_{d=1}^{365} \max(0, T_{d} - 10)$$
2. **Mitigación Operacional de Carbono ($\Delta\text{CO}_2$ anual):**
   $$\Delta\text{CO}_2 = Q_{th} \cdot \left[ \frac{EF_{fossil}}{\eta_{conv}} - \frac{EF_{grid}(country, year)}{\text{SPF}_{GSHP}} \right]$$
   Donde $Q_{th}$ es la demanda térmica anual, $EF_{fossil}$ el factor del combustible convencional de referencia (gas natural: $0.202\,\text{kg CO}_2/\text{kWh}$), $\eta_{conv}$ la eficiencia convencional (0.90) y $EF_{grid}$ la intensidad de la red eléctrica nacional extraída de Ember Climate.

---

## 4. Portafolio de Productos Científicos

```mermaid
graph TD
    Data["Base de Datos GeoVM Enriquecida"] --> P1["1. Data Paper (FAIR Benchmark)"]
    Data --> P2["2. Paper Q1 Meta-Regresión & ML"]
    Data --> P3["3. Web-GIS DSS Tool"]
    Data --> P4["4. Estudio Transferabilidad Urbana"]

    P1 --> J1["Nature Scientific Data / ESSD / Data in Brief"]
    P2 --> J2["Applied Energy / RSER / Energy & Buildings"]
    P3 --> J3["Streamlit / Mapbox Open App"]
    P4 --> J4["Sustainable Cities & Society / TUST"]
```

### Producto 1: *Data Paper* & Repositorio Benchmark FAIR
* **Título sugerido:** *A Global Open-Access Benchmark Dataset of 1,560+ Shallow Geothermal and Energy Geostructure Systems for BIM, LCA, and Digital Twin Meta-Analyses.*
* **Público:** Comunidad investigadora en geoenergía, edificación sostenible e ingeniería civil.
* **Componentes:** Publicación del dataset en Zenodo con metadatos JSON-LD, diccionario ontológico de variables y scripts de validación reproducibles.

### Producto 2: Artículo Q1 de Meta-Regresión y Modelado Machine Learning
* **Título sugerido:** *Predicting Seasonal Performance and Carbon Abatement of Shallow Geothermal Systems: A Global Meta-Analysis and Machine Learning Synthesis under Sparse Data Regimes.*
* **Modelos:** Gradient Boosting (XGBoost, LightGBM), Random Forest y Regresión Jerárquica Bayesiana para modelar $SPF$ y potencia específica ($W/m$) cuantificando la incertidumbre predictiva.

### Producto 3: Herramienta Web-GIS & Sistema de Soporte a la Decisión
* **Funcionalidad:**
  * **Explorador Interactivo:** Filtrado multicriterio de proyectos mundiales según tipología geotérmica y madurez digital.
  * **Predimensionador Geotérmico:** Introducción de coordenadas y tipo de edificio $\rightarrow$ descarga de datos ERA5 y factor de red $\rightarrow$ estimación de longitud de captadores, COP y retorno de inversión.
  * **Índice DTRL (Digital Twin Readiness Level):** Diagnóstico automático de la idoneidad de sensorización de nuevos proyectos.

### Producto 4: Estudio de Transferabilidad Regional a Climas Mediterráneos (Madrid)
* **Objetivo:** Analizar cómo los sistemas probados mayoritariamente en climas fríos/templados pueden adaptarse a climas semiáridos con alta carga de refrigeración, mitigando el sobrecalentamiento del subsuelo.

---

## 5. Cronograma de Ejecución y Tareas

| Fase | Hito / Entregable | Duración Estimada | Herramientas / Stack |
| :--- | :--- | :--- | :--- |
| **Fase 1** | Normalización, geocodificación (Lat/Lon) y exportación limpia en Parquet/CSV. | Mes 1 | Python, Pandas, GeoPy, OpenPyXL. |
| **Fase 2** | Pipeline de integración automática con APIs de Copernicus ERA5 y Ember. | Mes 2 | CDS API, NASA POWER API, Requests. |
| **Fase 3** | Entrenamiento de modelos de Machine Learning y meta-análisis estadístico. | Mes 3 | Scikit-learn, XGBoost, SHAP, Statsmodels. |
| **Fase 4** | Desarrollo del dashboard interactivo Web-GIS y redacción de artículos. | Mes 4 | Streamlit / Dash, Leaflet, LaTeX. |
