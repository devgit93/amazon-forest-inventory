# amazon-forest-inventory
Interactive 3D geospatial visualization of forest inventory plots across the Brazilian Legal Amazon, built with deck.gl and MapLibre GL


🔗 **[ACCESS DEMO (GitHub Pages)](https://devgit93.github.io/amazon-forest-inventory/)**· 🌐 **[Versión en español](#versión-en-español)**

<img width="1357" height="730" alt="Captura de tela 2026-12-26 000354" src="https://github.com/user-attachments/assets/d653e850-a735-42c7-a93a-4a0af99c8326" />

<img width="1357" height="730" alt="Captura de tela 2026-12-26 001302" src="https://github.com/user-attachments/assets/2c367a92-64a6-457a-ae4f-7087c063db85" />

<img width="1357" height="730" alt="Captura de tela 2026-12-26 000458" src="https://github.com/user-attachments/assets/fd1486df-6939-4419-aca6-27c79d99307b" />

## Objective
Provide an accessible, client-side web cartographic viewer to explore spatial patterns of forest structure—**DBH (DAP)**, **Total Height (HT)**, and **Volume**—across Legal Amazon states without requiring heavy desktop GIS software.

## Data & Methodology
- **Data Sources:** National Forest Inventory (IFN - Serviço Florestal Brasileiro) plot-level metrics and Legal Amazon official boundary (INPE).
- **Preprocessing (Python / GeoPandas):** Coordinate validation (WGS84 / EPSG:4326), attribute filtering, and GeoJSON optimization for web rendering.

Volume data were calculated based on the Schumacher & Hall equation fitted by Cysneiros _et al_. (2017). For this introductory project, it is intended solely for demonstration and tool visualization purposes.

## Use Cases
This tool is a solid alternative for visualizing and monitoring environmental and population variables geographically linked to a location, enabling accurate assessments and informed decision-making regarding scenarios and productivity gradients (including commercial/productive regions).

## Tech Stack
- **Data Processing:** Python (GeoPandas / Pandas), QGIS
- **WebGIS & 3D Rendering:** deck.gl (`ColumnLayer`, `GeoJsonLayer`), MapLibre GL JS
- **Deployment:** GitHub Pages (static, serverless)
  
## Reference
- Cysneiros, V. C., Pelissari, A. L., Machado, S. A., Filho, A. F., Souza, L. General and specific models for estimating commercial volume in a forest under concession in Amazon. Sci. For., Piracicaba, v. 45, n. 114, p. 295-304, jun. 2017. DOI: dx.doi.org/10.18671/scifor.v45n114.06
- **IFN**: [dados.florestal.gov.br](https://dados.florestal.gov.br/dataset/?tags=IFN)
- **INPE**: [terrabrasilis.dpi.inpe.br](https://terrabrasilis.dpi.inpe.br/downloads/)

---

## Versión en español

Visualización geoespacial 3D interactiva de parcelas del inventario forestal en la Amazonía Legal brasileña, desarrollada con deck.gl y MapLibre GL.

🔗 **[ACCEDER A LA DEMO (GitHub Pages)](https://devgit93.github.io/amazon-forest-inventory/)**

### Objetivo
Ofrecer un visor cartográfico web accesible, del lado del cliente, para explorar patrones espaciales de la estructura forestal —**DAP**, **Altura total (HT)** y **Volumen**— en los estados de la Amazonía Legal sin necesidad de software SIG de escritorio pesado.

### Datos y metodología
- **Fuentes de datos:** Métricas a nivel de parcela del Inventario Forestal Nacional (IFN - Serviço Florestal Brasileiro) y límite oficial de la Amazonía Legal (INPE).
- **Preprocesamiento (Python / GeoPandas):** Validación de coordenadas (WGS84 / EPSG:4326), filtrado de atributos y optimización de GeoJSON para renderizado web.

Los datos de volumen se calcularon a partir de la ecuación de Schumacher & Hall ajustada por Cysneiros _et al_. (2017). Para este proyecto introductorio, se utilizan únicamente con fines de demostración y visualización de la herramienta.

### Utilidades
Esta herramienta es una buena alternativa para visualizar y monitorear variables ambientales y poblacionales asociadas geográficamente al territorio, facilitando evaluaciones precisas y la toma de decisiones sobre escenarios y gradientes de productividad (incluidas regiones productivas empresariales).

### Stack tecnológico
- **Procesamiento de datos:** Python (GeoPandas / Pandas), QGIS
- **WebGIS y renderizado 3D:** deck.gl (`ColumnLayer`, `GeoJsonLayer`), MapLibre GL JS
- **Despliegue:** GitHub Pages (estático, sin servidor)

### Referencia
- Cysneiros, V. C., Pelissari, A. L., Machado, S. A., Filho, A. F., Souza, L. General and specific models for estimating commercial volume in a forest under concession in Amazon. Sci. For., Piracicaba, v. 45, n. 114, p. 295-304, jun. 2017. DOI: [dx.doi.org/10.18671/scifor.v45n114.06](https://dx.doi.org/10.18671/scifor.v45n114.06)
- **IFN**: [dados.florestal.gov.br](https://dados.florestal.gov.br/dataset/?tags=IFN)
- **INPE**: [terrabrasilis.dpi.inpe.br](https://terrabrasilis.dpi.inpe.br/downloads/)
