#Dashboard y Análisis Productivo de Vacas Lecheras

Este proyecto analiza datos productivos de una finca lechera para evaluar la relación entre **consumo de alimento (Feed_kg)** y **producción de leche (Milk_Liters)**, aplicando análisis estadístico, visualización de datos y un modelo predictivo.

---

## Contenido del proyecto

- **`analisis_productivo_lechero.ipynb`** → Notebook principal con:
  - Limpieza y exploración de datos.
  - Agrupación semanal.
  - Análisis de correlaciones.
  - Visualizaciones (histogramas, dispersión, series temporales).
  - Modelo de regresión lineal simple.
- **`farm_milk_production.csv`** → Dataset base (registros diarios o semanales).
- **`resumen_semanal_productivo.csv`** → Archivo generado con promedios y eficiencia semanal.
- **`app_dash.py`** → Dashboard interactivo en Dash/Plotly para visualizar métricas en tiempo real.
