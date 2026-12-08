# Improvado · Executive Summary Dashboard

Dashboard de marketing estilo Improvado que consolida métricas de 12 campañas en 4 canales (Programmatic, Paid Search, Paid Social, Organic), con 7 fuentes de datos simuladas. Incluye KPIs con sparklines, gráficas interactivas, tablas ordenables y un reporte ejecutivo de una sola hoja en PDF.

> **Datos sintéticos.** Este proyecto no se conecta a plataformas reales. Los datos se generan en el navegador con una semilla fija para que sean reproducibles.

---

## Características

- **8 KPIs** con sparkline y variación contra el periodo anterior: inversión, CPM, CTR, CPC, clics, impresiones, conversiones y tasa de conversión.
- **Gráfica de líneas por canal** con selector de métrica (impresiones, conversiones, CTR, CPC) y línea punteada del periodo anterior.
- **6 gráficas analíticas**: dispersión inversión vs. conversiones, CPA por canal, distribución del presupuesto, CTR y CPC en el tiempo, y rankings de conversiones por canal y por fuente.
- **3 tablas ordenables**: rendimiento por canal, por fuente de datos y por campaña.
- **Filtros superiores**: fuente, canal, campaña y periodo (30, 90, 160 días o todo 2026).
- **Navegación lateral** con vistas predefinidas (Executive Summary, Channel Performance, Paid Search, Paid Social, etc.).
- **Reporte ejecutivo en PDF de una hoja** con seis secciones: cómo vamos, qué tan bien gastamos, por qué ocurrió, dónde exactamente, qué hacemos y conclusiones.
- **Diseño responsive** con dos breakpoints (1150 px y 760 px).

---

## Cómo usarlo

1. Abre `dashboard.html` en cualquier navegador moderno.
2. Usa los filtros superiores o el menú lateral para explorar los datos.
3. Haz clic en **Executive report** para descargar el PDF con los filtros activos.

No requiere instalación ni servidor. Solo necesita conexión a internet la primera vez para cargar las librerías desde CDN y la fuente Quicksand.
<img width="1594" height="732" alt="image" src="https://github.com/user-attachments/assets/37d02208-970b-41d2-9e35-388b88d265d2" />

### Requisitos

- Navegador con soporte para ES2020 (Chrome, Edge, Firefox o Safari recientes).
- Conexión a internet para:
  - jsPDF 2.5.1
  - jsPDF-AutoTable 3.8.2
  - Google Fonts (Quicksand)

Si necesitas funcionamiento offline, descarga esas tres dependencias y sírvelas localmente.

---

## Estructura del código

El proyecto es un solo archivo HTML con tres bloques:

| Bloque | Contenido |
|---|---|
| `<style>` | Variables CSS, layout de dos columnas, componentes (`.card`, `.kpi`, `.sc`, `table`), media queries. |
| `<body>` | Sidebar (`#nav`), barra de filtros (`.top`), área principal (`#body`), contenedor vacío (`#empty`) y tooltip (`#tip`). |
| `<script>` | Configuración, generación de datos, agregación, análisis, render, eventos y generación de PDF. |

### Bloques principales del JavaScript

```text
CFG + CAMP          → configuración y definición de las 12 campañas
Generador LCG       → construye ROWS[] con 4,092 registros
A(rows)             → agrega filas y deriva métricas (CTR, CPC, CPA, etc.)
compute()           → aplica filtros y agrupa por canal, fuente y campaña
analyze()           → genera insights, recomendaciones y conclusiones
render()            → dibuja KPIs, gráficas, tablas y leyendas
buildPDF()          → produce el reporte ejecutivo de una hoja
save()              → descarga el PDF (usa window.claude si existe, si no Blob)
