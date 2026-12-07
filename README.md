# Urban Mobility and Economic Productivity Assessment

## Problem Context
Assess how urban mobility relates to economic productivity across major Latin American cities to identify which cities represent the best opportunities for transportation infrastructure investment.

## Tools & Technologies
* **Python:** Pandas, NumPy, Matplotlib, Seaborn

## Methodology & Process
* **Data Cleaning & Preprocessing:** Standardized data types, renamed columns for better dataset readability, and corrected number and date formats (replacing commas with periods) to prevent errors during analysis and dataset merging.
* **Data Aggregation & Merging:** Aggregated records by city and year to calculate the average traffic delay per city for 2024. The resulting data was then merged with a GDP per capita dataset covering each country with recorded traffic data in 2024.
* **Exploratory Data Analysis (EDA):** Created validation charts, including a boxplot to analyze traffic distribution, a histogram to examine GDP per capita distribution for that year, and a scatter plot comparing GDP per capita against traffic volume for all cities with available 2024 data.

## Key Findings
The analysis revealed the following patterns between traffic indices and GDP per capita:

* **High Congestion + High GDP:** 
  * **Mexico City:** ~$21,000 GDP per capita | ~3,000 min of delay
  * **São Paulo:** ~$15,000 GDP per capita | ~2,000 min of delay
* **High GDP + Low Congestion:** 
  * **Montevideo:** ~$26,000 GDP per capita | ~200 min of delay
  * **Buenos Aires:** ~$18,000 GDP per capita | ~500 min of delay
  * **Brasília:** ~$16,500 GDP per capita | ~1,500 min of delay
* **Low GDP + Low Congestion:** 
  * **Salvador:** ~$9,000 GDP per capita | ~200 min of delay
  * **Fortaleza:** ~$9,000 GDP per capita | ~500 min of delay
* **High Congestion + Low GDP:** 
  * **Santiago:** ~$2,000 GDP per capita | ~500 min of delay

**Conclusion:** There is no clear linear correlation between GDP per capita and traffic levels across the analyzed cities. Future analysis should take a closer look at outliers with low GDP per capita and high traffic—such as Santiago—as well as expand the timeframe to include multi-year data.

## Visualization & Files
The Jupyter Notebook, datasets, and generated charts for this project are available directly within this repository.

# Evaluación de Movilidad Urbana y Productividad Económica

## Contexto del Problema
Evaluar cómo se relaciona la movilidad urbana con la productividad económica en las principales ciudades de Latinoamérica para identificar qué ciudades representan las mejores oportunidades de inversión en infraestructura de transporte.

## Herramientas y Tecnologías
* **Python:** Pandas, NumPy, Matplotlib, Seaborn

## Metodología y Proceso
* **Limpieza y preprocesamiento de datos:** Se estandarizaron los tipos de datos, se renombraron columnas para mejorar la legibilidad del dataset y se corrigieron formatos de números y fechas (reemplazando comas por puntos) para evitar errores durante el análisis y la unión de datasets.
* **Agregación y cruce de datos:** Se agruparon los registros por ciudad y año para calcular el promedio de retrasos viales por ciudad en 2024. Los datos resultantes se unieron con un dataset de PIB per cápita correspondiente a cada país con registros de tráfico en 2024.
* **Análisis exploratorio de datos (EDA):** Se elaboraron gráficos de validación, incluyendo un diagrama de caja (*boxplot*) para analizar la distribución del tráfico, un histograma para examinar la distribución del PIB per cápita en ese año y un gráfico de dispersión para comparar el PIB per cápita frente al nivel de tráfico en todas las ciudades con datos disponibles para 2024.

## Principales Hallazgos
El análisis mostró los siguientes patrones entre los índices de tráfico y el PIB per cápita:

* **Alta congestión + PIB alto:** 
  * **Ciudad de México:** ~$21,000 de PIB per cápita | ~3,000 min de retraso
  * **São Paulo:** ~$15,000 de PIB per cápita | ~2,000 min de retraso
* **PIB alto + Baja congestión:** 
  * **Montevideo:** ~$26,000 de PIB per cápita | ~200 min de retraso
  * **Buenos Aires:** ~$18,000 de PIB per cápita | ~500 min de retraso
  * **Brasilia:** ~$16,500 de PIB per cápita | ~1,500 min de retraso
* **PIB bajo + Baja congestión:** 
  * **Salvador:** ~$9,000 de PIB per cápita | ~200 min de retraso
  * **Fortaleza:** ~$9,000 de PIB per cápita | ~500 min de retraso
* **Alta congestión + PIB bajo:** 
  * **Santiago:** ~$2,000 de PIB per cápita | ~500 min de retraso

**Conclusión:** No existe una correlación lineal clara entre el PIB per cápita y los niveles de tráfico en las ciudades analizadas. En análisis futuros conviene revisar con mayor detalle los casos atípicos con PIB per cápita bajo y alto tráfico —como Santiago—, así como ampliar el horizonte temporal para incluir datos de varios años.

## Visualización y Archivos
El Jupyter Notebook, los datasets y los gráficos generados para este proyecto están disponibles directamente en este repositorio.
