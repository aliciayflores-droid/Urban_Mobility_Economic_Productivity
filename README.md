# Proyect Title: | Título del Proyecto: 
*Urban Mobility and Economic Productiviy Assessment| Evaluación de Movilidad Urbana y Productividad Económica*
## Problem Context: | Contexto del Problema:
EN:Assess how urban mobility relates to economic productivity across major Latin American cities to identify which cities represent the best opportunities for transportation infrastructure investment.

ES:Evaluar cómo la movilidad urbana se relaciona con la productividad económica en las principales ciudades latinoamericanas, para identificar en qué ciudades conviene invertir en infraestructura de transporte.

## Tools used: | Herramientas Utilizadas: 
**Python:** Pandas, Numpy, Matplotlib, Seaborn.

## Methodology & Process: | Metodología y Proceso:
EN:

**Data Cleaning & Preprocessing:** Standardized data types, renamed columns for better dataset readability, and corrected number and date formats (replacing commas with periods) to prevent errors during analysis and dataset merging.

**Data Aggregation & Merging:** Aggregated records by city and year to calculate the average traffic delay per city for 2024. The resulting data was then merged with a GDP per capita dataset covering each country with recorded traffic data in 2024.

 **Exploratory Data Analysis (EDA):** Created validation charts, including a boxplot to analyze traffic distribution, a histogram to examine GDP per capita distribution for that year, and a scatter plot comparing GDP per capita against traffic volume for all cities with available 2024 data.

 
 ES:
**Limpieza de datos y procesamiento:** Se realizó limpieza de datos y cambio de data type para poder realizar el análisis, se cambió el nombre de las columnas para una mejor comprensión del data set, igualmente se corrigieron formatos de números y fechas, cambio de comas por puntos para evitar errores dentro del análisis y al unir ambos data sets.

**Agregación y unión de datos:** Mediante la agregación por ciudad-año, se resumieron los registros calculando el promedio de los retrasos por ciudad para el año 2024 una vez teniendo éstos datos se unieron con el data set que incluía datos de PIB per cápita con la información para cada país con un registro de tráfico durante el 2024.

**Análisis exploratior de datos:** Se realizaron gráficos de validación, bloxpot para la distribución del tráfico, histograma para conocer la distribución del PIB durante ése año y finalmente la gráfica dónde analizamos el PIB per cápta y la cantidad de tráfico para cada ciudad con datos disponibles para el 2024.*

 ## Key findings: | Principales Hallazgos:
 EN: The analysis revealed the following patterns between traffic indices and GDP per capita:
 
 **High Congestion + High GDP:** 
 
  **Mexico City:** ~$21,000 GDP per capita | ~3,000 min of delay
  
  **São Paulo:** ~$15,000 GDP per capita | ~2,000 min of delay
  
 **High GDP + Low Congestion:** 
 
  **Montevideo:** ~$26,000 GDP per capita | ~200 min of delay
  
  **Buenos Aires:** ~$18,000 GDP per capita | ~500 min of delay
  
  **Brasília:** ~$16,500 GDP per capita | ~1,500 min of delay
  
  **Low GDP + Low Congestion:** 
  
  **Salvador:** ~$9,000 GDP per capita | ~200 min of delay
  
  **Fortaleza:** ~$9,000 GDP per capita | ~500 min of delay
  
  **High Congestion + Low GDP:** 
  
  **Santiago:** ~$2,000 GDP per capita | ~500 min of delay
  
**Conclusion:** There is no clear linear correlation between GDP per capita and traffic levels across the analyzed cities. Future analysis should take a closer look at outliers with low GDP per capita and high traffic—such as Santiago—as well as expand the timeframe to include multi-year data.

 ES: Se encontraron los siguientes patrones entre los índices de tráfico y el PIB per cápita: 
 
 **Alta congestión + alto PIB:** 
 
 **México City:** ~21,000 PIB + ~3,000 min de retraso 
 
 **São Paulo:** ~15,000 PIB + ~2,000 min de retraso
 
 **Alto PIB+ baja congestión:** 
 
 **Montevideo:** ~26,000 PIB per cápita + solo ~200 min de retraso
 
 **Buenos Aires:** ~18,000 PIB + ~500 min de retraso 
 
 **Brasilia:** ~16,500 PIB + ~1,500 min de retraso 
 
 **Bajo PIB+ baja congestión:** 
 
 **Salvador:** ~9,000 PIB + ~200 min de retraso 
 
 **Fortaleza:** ~9,000 PIB + ~500 min de retraso 
 
 **Alta congestion+ bajo PIB:**
 
 **Santiago:** con un PIB cercano a ~2000 y ~500 min de retraso
 
**Conclusión:** No existe una relación clara entre el PIB per cápita y el tráfico de las ciudades analizadas, sería importante revisar aquellas ciudades con un PIB per cápita bajo y un tráfico alto, como lo es el caso de, por lo que valdría la pena analizar éste caso particular, así como ampliar el estudio a otros años. 

## Visualization & Files
The Jupyter Notebook, datasets, and generated charts for this project are available directly within this repository.

## Visualización: 
*El proyecto se encuentra disponible dentro de éste repositorio.*
