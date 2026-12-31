<picture>
  <source media="(prefers-color-scheme: dark)" srcset="retrato_oscuro.svg">
  <source media="(prefers-color-scheme: light)" srcset="retrato_claro.svg">
  <img align="left" alt="Retrato dibujado con notas sobre un pentagrama" src="retrato_claro.svg" width="340">
</picture>

# Julián Mendelewicz

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/julian-mendelewicz/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jmendelewicz02@gmail.com)

Soy licenciado en Ciencias Antropológicas por la Facultad de Filosofía y Letras de la Universidad de Buenos Aires y me formé en ciencia de datos en la diplomatura de [Humai](https://humai.lat).

En el equipo de investigación Niñez Plural (UBA / CONICET) desarrollé un [modelo basado en agentes](https://github.com/jmendelewicz/adulto-centrismo-ABM) que simula el adultocentrismo y la agencia de las niñeces. Para el trabajo final de Humai comparé un modelo causal bayesiano con XGBoost para predecir incendios en la Pampa argentina, con las reglas de evaluación escritas antes de ver los resultados.

Trabajo con inferencia causal y bayesiana, pipelines de datos en la nube y análisis de datos públicos, en temas como la justicia civil, la demografía escolar y las lenguas indígenas.

<br clear="left">

## Proyectos

### Modelos y predicción

**AlertaFuego** · ¿Cuándo un modelo causal explícito iguala a XGBoost? Predicción diaria de detecciones de fuego en la Pampa argentina y dos regiones vecinas, sobre una grilla de 10 km. Con todos los años de datos gana XGBoost. El modelo causal solo le gana cuando tiene que extrapolar a una estación que no vio al entrenar. Reglas escritas antes de mirar los resultados, pipeline en Databricks y paper de 23 páginas.
<br><sub>Python · PyMC · XGBoost · Databricks · DuckDB</sub>

**La generación que viene** · Los próximos alumnos ya nacieron. Con la caída de nacimientos, −46,8 % entre 2014 y 2024, anticipa el ingreso a primer grado en 486 departamentos con un error mediano de 5,5 %. Incluye un explorador interactivo por departamento.
<br><sub>Python · series de tiempo · visualización</sub>

### Análisis de datos públicos

**Indemnizaciones civiles según el sexo de la víctima** · ¿Los montos que fija la justicia civil nacional difieren según el sexo de la víctima? 31.826 sentencias de la base pública de cuantificación de daños, con descarga automática, base DuckDB por capas y regresiones con controles por incapacidad, edad, capacitación y tipo de hecho. Informe de 13 páginas.
<br><sub>Python · scraping · DuckDB · statsmodels · LaTeX</sub>

**Acá se habla** · Quién habla hoy una lengua indígena en Argentina según el Censo 2022. El promedio nacional esconde pueblos donde los jóvenes hablan treinta puntos más que sus abuelos y otros donde hablan treinta y cinco menos. Mapa interactivo por departamento.
<br><sub>Python · datos censales · mapas</sub>

**[adulto-centrismo-ABM](https://github.com/jmendelewicz/adulto-centrismo-ABM)** · Modelo basado en agentes para simular el adultocentrismo y la agencia de las niñeces. Desarrollado en el equipo Niñez Plural (UBA / CONICET).
<br><sub>NetLogo · modelado basado en agentes</sub>

### Ingeniería de datos y BI

**Reino Analytics** · Pipeline diario de métricas de YouTube en Google Cloud. Un job en Cloud Run consulta la API y deja la copia cruda en Cloud Storage, BigQuery la carga y Dataform la convierte en una tabla semanal con controles de calidad. CI/CD con GitHub Actions.
<br><sub>Python · Cloud Run · BigQuery · Dataform · GitHub Actions</sub>

**Ventas frente a objetivos en Power BI** · Caso de estudio de una prueba técnica de BI. Modelo estrella, medidas DAX de pacing y cumplimiento a la fecha para comparar una venta diaria con un objetivo mensual sin hacer trampa con las fechas, y un tablero en dos niveles. Con datos sintéticos.
<br><sub>Power BI · DAX · Power Query</sub>

**PlayInsights** · Convierte miles de reseñas de Google Play en decisiones de producto. Sentimiento con BERT multilingüe, análisis con Gemini, dashboard en Streamlit y API en FastAPI. [Demo](https://jmendel19-playinsights.streamlit.app/)
<br><sub>Python · Transformers · Gemini · Streamlit · FastAPI</sub>

## Con qué trabajo

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![PyMC](https://img.shields.io/badge/PyMC-0F4C81?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

Inferencia causal y bayesiana · machine learning · ingeniería de datos · scraping · visualización · modelado basado en agentes
