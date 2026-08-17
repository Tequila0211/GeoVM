# GeoVM: Global Shallow Geothermal & Thermo-Active Geostructures Scientific Data Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Data-Standard: FAIR](https://img.shields.io/badge/Data-FAIR%20Compliant-green.svg)](https://www.go-fair.org/fair-principles/)

**GeoVM** es una plataforma científica y metodológica diseñada para armonizar, enriquecer con datos abiertos (*Open-Access*) y modelar mediante *Machine Learning* la mayor base de datos global de sistemas geotérmicos someros y geoestructuras energéticas (*Energy Geostructures*).

---

## 📌 1. Diagnóstico y Estructura del Dataset Base (`Geo_Final_CORREGIDO.xlsx`)

El archivo base contiene una revisión sistemática exhaustiva de literatura científica internacional:
* **Escala:** **1.564 casos/proyectos individuales** extraídos de **773 artículos científicos** publicados a nivel global (liderados por China, Estados Unidos, Irán, Italia, Canadá, España, etc.).
* **8 Dimensiones Estructuradas en Hojas Temáticas:**
  1. `Original`: Metadatos bibliográficos primarios (Autores, Título, Revista, Año, DOI, Abstract).
  2. `0. Case index`: Clasificación de proyectos, tipología edilicia/infraestructura, uso principal y decisiones de inclusión.
  3. `1. Context and source data`: Régimen climático, temperaturas mensuales, estacionalidad y clasificación Köppen-Geiger.
  4. `2. System and ground data`: Configuración de captadores (pozos BHE, pilotes energéticos, muros pantalla, túneles), profundidad, espaciamiento, TRT, litología y conductividad del terreno.
  5. `3. Energy and performance data`: Demandas térmicas de calefacción/refrigeración/ACS, potencia instalada, regímenes de operación y factores de rendimiento estacional (**COP / EER / SPF**).
  6. `4. Carbon, LCA and cost data`: Análisis de ciclo de vida (LCA), límites del sistema, factor de emisión eléctrica, ahorro de emisiones de $\text{CO}_2$ y periodo de retorno (*payback*).
  7. `5. Monitoring BIM DT readiness`: Nivel de madurez para Gemelo Digital (**Digital Twin Readiness Level - DTRL**), sensores instalados, variables monitorizadas y modelado BIM.
  8. `6. Quality and meta-analysis re`: Tipología de datos (medidos vs. simulados vs. estimados), evaluación de riesgo de sesgo, comparabilidad y aplicabilidad regional específica (ej. aplicabilidad a Madrid/climas mediterráneos).

### 🔍 Reto de Completitud y Dispersión
* **Completitud Alta (>70-98%):** Metadatos bibliográficos, país, ciudad, tipología de sistema geotérmico, software de simulación y auditoría de calidad.
* **Completitud Media/Baja (15-50%):** Grados-día (**HDD/CDD**), series térmicas mensuales, factor de emisión de red, desglose de COP de bomba vs. sistema y costes de inversión.
* **La Solución:** Enriquecimiento determinista y espacial mediante fuentes científicas **Open-Access**.

---

## 🌐 2. Estrategia de Enriquecimiento con Datos *Open-Access*

Al disponer de **País y Ciudad en el 98,5% de las filas**, se cruzan geoespacialmente las siguientes fuentes abiertas para imputar y densificar los datos faltantes:

| Dimensión | Fuente Open-Access | Variables Extraídas / Imputadas |
| :--- | :--- | :--- |
| **Clima & Meteorología** | **Copernicus ERA5-Land** & **NASA POWER** | Series horarias/mensuales de $T_{amb}$, radiación solar, humedad y cálculo estandarizado de **HDD / CDD** (base 18°C / 10°C). |
| **Zonificación Climática** | **Köppen-Geiger 1-km GIS Rasters (Beck et al.)** | Asignación exacta de grupo principal y subclase climática para el 100% de ubicaciones. |
| **Geología & Terreno** | **ISRIC SoilGrids**, **GLiM** & **Global Heat Flow** | Litología regional, textura de suelo, conductividad térmica de referencia y flujo geotérmico base. |
| **Descarbonización de Red** | **Ember Climate** & **Electricity Maps** / **IEA** | Intensidad de carbono histórica de la red ($g\,\text{CO}_2\text{-eq}/\text{kWh}$) por país y año del estudio. Permite calcular el ahorro de $\text{CO}_2$ evitado en el 100% de casos. |
| **Líneas Base de Demanda** | **EU Building Stock Observatory** & **ASHRAE 90.1** | Demandas energéticas de referencia ($kWh/m^2\cdot año$) según tipología de edificio y zona climática cuando solo se reporta área construida. |

---

## 🚀 3. Productos Científicos Realistas y de Alto Impacto

### 📄 Producto 1: *Data Paper* & Repositorio Benchmark FAIR
* **Publicación Objetivo:** *Nature Scientific Data*, *Earth System Science Data (ESSD)*, o *Data in Brief* (Elsevier).
* **Repositorio:** Zenodo / Figshare con DOI permanente y esquema ontológico estandarizado.
* **Aporte:** El primer benchmark global abierto de 1.500+ casos de geotermia somera y geoestructuras con enlace directo a capas climáticas, de descarbonización y niveles de madurez BIM/Digital Twin.

### 🧠 Producto 2: Artículo Q1 de Meta-Regresión & Modelo Predictivo Machine Learning
* **Publicación Objetivo:** *Applied Energy*, *Renewable and Sustainable Energy Reviews (RSER)*, o *Energy and Buildings*.
* **Metodología:** Modelos de aprendizaje automático (**XGBoost, LightGBM, Random Forest**) y Meta-Regresión con imputación robusta (*MICE / KNN*) para predecir:
  1. Rendimiento estacional (*Seasonal COP / SPF*) a partir de clima + configuración geométrica + terreno.
  2. Tasa específica de intercambio térmico ($W/m$ en pozos o $W/m^2$ en pilotes/muros).
  3. Cuantificación de la discrepancia de rendimiento entre **datos medidos in-situ vs. simulaciones numéricas**.

### 💻 Producto 3: Aplicación Web Interactiva & Sistema de Soporte a la Decisión (Web-GIS DSS)
* **Tecnología:** Streamlit / Dash / Next.js + Leaflet / Mapbox.
* **Módulos:**
  * **Global Case Explorer:** Filtrado dinámico por tipología de captador, país, clima y nivel de completitud de datos.
  * **Calculadora de Predimensionamiento & Transferibilidad:** El usuario pincha en cualquier punto del mapa $\rightarrow$ la app obtiene automáticamente clima (ERA5) y factor de red local $\rightarrow$ predice COP esperado, potencia instalable y ahorro de $\text{CO}_2$.
  * **Evaluador de Madurez Digital (DTRL Index):** Autodiagnóstico del nivel de sensorización y preparación para Gemelo Digital frente al estado del arte internacional.

### 🏙️ Producto 4: Estudio de Transferabilidad Regional & Descarbonización Urbana (Enfoque Madrid / Sur de Europa)
* **Publicación Objetivo:** *Sustainable Cities and Society* o *Tunnelling and Underground Space Technology*.
* **Aporte:** Explotación de los campos específicos de *"Applicability to Madrid"* y similitud de infraestructuras para evaluar la viabilidad de transferir experiencias internacionales a climas mediterráneos/semiáridos dominados por refrigeración, evaluando el desbalance térmico del terreno en túneles de metro y cimentaciones termoactivas.

---

## 🗺️ 4. Hoja de Ruta Metodológica (Roadmap)

```mermaid
flowchart TD
    A["Dataset Excel (1.564 casos / 773 papers)"] --> B["Fase 1: Normalización, Limpieza & Geocodificación"]
    B --> C["Fase 2: Pipeline de Enriquecimiento Open-Access"]
    
    C1["Copernicus / ERA5-Land (Clima, HDD, CDD)"] --> C
    C2["ISRIC SoilGrids & GLiM (Litología & Conductividad)"] --> C
    C3["Ember / Electricity Maps (Factor gCO2/kWh)"] --> C
    
    C --> D["Dataset Enriquecido & Armonizado (GeoVM-Benchmark)"]
    
    D --> E1["1. Data Paper (Scientific Data / ESSD)"]
    D --> E2["2. Meta-análisis & ML Predictor (Applied Energy)"]
    D --> E3["3. Web-GIS DSS Tool (GeoVM Explorer App)"]
    D --> E4["4. Estudio Transferabilidad Madrid / Clima Mediterráneo"]
```

### Fases de Ejecución:
1. **Fase 1 — Extracción y Normalización:**
   * Script en Python para geolocalizar (latitud/longitud) todas las ciudades/municipios.
   * Estandarización de variables categóricas (tipos de pilote, BHE, fluidos, régimen de operación).
2. **Fase 2 — Enriquecimiento Geoespacial Automático:**
   * Conexión con APIs abiertas de Copernicus ERA5-Land y Ember Climate.
   * Cálculo de HDD, CDD y ahorro anual de $\text{CO}_2$ corregido por factor de red nacional.
3. **Fase 3 — Modelado y Meta-Regresión:**
   * Entrenamiento de modelos predictivos y análisis de sensibilidad de parámetros de diseño.
   * Evaluación de sesgo y calidad de la evidencia (estudios empíricos vs. simulaciones).
4. **Fase 4 — Despliegue de Productos:**
   * Generación de la aplicación interactiva Web-GIS.
   * Redacción de manuscritos científicos y liberación de datos bajo principios FAIR.

---

## 📂 5. Estructura del Repositorio

```text
GeoVM/
├── data/
│   ├── raw/                   # Dataset original (Geo_Final_CORREGIDO.xlsx)
│   └── processed/             # Datasets limpios y enriquecidos con Open-Access
├── docs/
│   └── PLAN_CIENTIFICO_GeoVM.md # Plan de investigación detallado y especificaciones
├── src/
│   ├── ingestion/             # Scripts de lectura y parseo del Excel
│   ├── geocoding/             # Georreferenciación de ciudades/países
│   ├── open_access_enrichment/# Conectores ERA5, Köppen, SoilGrids, Ember
│   ├── ml_models/             # Modelos de meta-regresión (COP, Potencia, CO2)
│   └── app/                   # Aplicación interactiva Web-GIS (Streamlit / Dash)
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## 📜 Licencia y Cita
Este proyecto se distribuye bajo la licencia **MIT**. Para referencias académicas y citación, consultar los metadatos en [`docs/PLAN_CIENTIFICO_GeoVM.md`](file:///c:/Users/cmejia/Desktop/GeoAmo/docs/PLAN_CIENTIFICO_GeoVM.md).
