# Solución de Business Intelligence para el monitoreo de los Fondos de Servicios Educativos (FSE)

## Trabajo Fin de Máster

**Máster Universitario en Análisis y Visualización de Datos Masivos / Visual Analytics and Big Data**

**Universidad Internacional de La Rioja (UNIR)**

---

## Descripción

Este repositorio contiene el desarrollo realizado por **Adriano Gómez** y **Ximena Isabel Pérez Palomino** como parte del Trabajo Fin de Máster del Máster Universitario en Análisis y Visualización de Datos Masivos / Visual Analytics and Big Data de la Universidad Internacional de La Rioja (UNIR).

El proyecto tuvo como propósito diseñar e implementar una solución de Business Intelligence para integrar, depurar, analizar y visualizar la información financiera de los Fondos de Servicios Educativos (FSE) del departamento de Bolívar (Colombia), mediante procesos ETL desarrollados en Python, análisis exploratorio, construcción de indicadores, aplicación de técnicas de analítica avanzada y desarrollo de dashboards interactivos en Microsoft Power BI.

---

## Objetivo general

Diseñar e implementar una solución de Business Intelligence para la integración, depuración, análisis y visualización de la información del Fondo de Servicios Educativos (FSE), a partir del año 2020, que permita identificar desviaciones en la ejecución de los recursos, generar alertas y clasificar las instituciones educativas según su nivel de ejecución presupuestal, fortaleciendo los procesos de seguimiento, control y toma de decisiones basadas en evidencias en la Secretaría de Educación del departamento de Bolívar.

---

## Principales funcionalidades

- Integración automática de información histórica del sistema SIFSE.
- Proceso ETL desarrollado en Python.
- Limpieza, transformación y normalización de datos.
- Construcción de indicadores financieros.
- Generación automática de alertas presupuestales.
- Segmentación de instituciones mediante K-Means.
- Reducción de dimensionalidad mediante PCA.
- Clasificación automática de alertas utilizando Random Forest.
- Desarrollo de dashboards interactivos en Power BI.

---

## Tecnologías utilizadas

| Tecnología | Propósito |
|------------|-----------|
| Python | Integración, limpieza y transformación de datos |
| Pandas | Manipulación de datos |
| NumPy | Procesamiento numérico |
| Matplotlib | Visualización exploratoria |
| Seaborn | Análisis gráfico |
| Scikit-learn | Machine Learning |
| Power BI | Dashboards interactivos |
| GitHub | Repositorio y documentación |

---

## Metodología

El desarrollo del proyecto siguió la metodología **CRISP-DM**, organizada en las siguientes fases:

1. Comprensión del problema.
2. Comprensión de los datos.
3. Preparación de los datos.
4. Modelado analítico.
5. Evaluación de resultados.
6. Despliegue mediante dashboards interactivos.

---

# Arquitectura de la solución

La solución de Business Intelligence implementada sigue un flujo metodológico basado en la integración, preparación, análisis y visualización de datos, permitiendo transformar la información operacional del Sistema de Información de Fondos de Servicios Educativos (SIFSE) en conocimiento útil para la toma de decisiones.

<p align="center">
  <img src="imagenes/Arquitectura BI.png" width="900">
</p>

El proceso comprende las siguientes etapas:

- Extracción e integración de información histórica (2020–2025).
- Perfilamiento y evaluación de la calidad de los datos.
- Limpieza, transformación y normalización de la información.
- Construcción de datasets analíticos.
- Desarrollo de dashboards interactivos en Power BI.
- Aplicación de técnicas de analítica avanzada y Machine Learning.

---

# Estructura del repositorio

```text
TFM-BI-FSE-BOLIVAR
│
├── notebooks
├── datasets
├── powerbi
├── imagenes
├── documentacion
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

### Contenido de las carpetas

| Carpeta | Descripción |
|----------|-------------|
| **notebooks** | Notebooks desarrollados en Python para la integración, preparación de datos, análisis exploratorio y modelos analíticos. |
| **datasets** | Conjuntos de datos analíticos utilizados durante la investigación. |
| **powerbi** | Archivo Power BI (.pbix) con los dashboards desarrollados. |
| **imagenes** | Diagramas de arquitectura, flujo metodológico y capturas de dashboards. |
| **documentacion** | Documentación técnica y recursos complementarios del proyecto. |

---

# Flujo metodológico

La solución fue desarrollada siguiendo la metodología CRISP-DM, adaptada al contexto de Business Intelligence para el monitoreo de la ejecución presupuestal.

```text
SIFSE
   │
   ▼
Integración de datos
   │
   ▼
Preparación y limpieza
   │
   ▼
Análisis exploratorio (EDA)
   │
   ▼
Construcción de indicadores
   │
   ▼
Modelado analítico
   │
   ├── Random Forest
   ├── PCA
   └── K-Means
   │
   ▼
Power BI
   │
   ▼
Dashboards
```
---

# 📊 Dashboards desarrollados

La solución de Business Intelligence incorpora cinco dashboards interactivos desarrollados en **Microsoft Power BI**, diseñados para facilitar el monitoreo, análisis y seguimiento de la ejecución presupuestal de los Fondos de Servicios Educativos (FSE) del departamento de Bolívar.

Cada dashboard responde a una necesidad específica de análisis y permite explorar la información mediante filtros dinámicos por vigencia, municipio e institución educativa.

## 1. Seguimiento Estrategico

Presenta una visión consolidada del comportamiento financiero de las instituciones educativas, mediante indicadores clave de desempeño (KPI), gráficos comparativos y visualizaciones interactivas que facilitan el seguimiento de la ejecución presupuestal.

> **Objetivo:** supervisar el estado general de la ejecución financiera de los Fondos de Servicios Educativos.

Este dashboard proporciona una visión consolidada del comportamiento financiero...

<p align="center">
    <img src="imagenes/Dashboard_Seguimiento Estratégico.png" width="950">
</p

---

## 2. Moniterio Operacional

Permite analizar la evolución de los principales indicadores financieros entre las vigencias 2020–2025, identificando tendencias, variaciones y cambios en el comportamiento de la ejecución presupuestal.

> **Objetivo:** identificar patrones temporales y evaluar la evolución de la ejecución financiera.

Permite analizar la evolución del índice de Ejecución por trimestres

<p align="center">
    <img src="imagenes/Dashboard_Operacional.png" width="950">
</p>

---

## 3. Sistema de Alertas Presupuestales

Dashboard diseñado para visualizar automáticamente las alertas generadas mediante reglas analíticas, facilitando la identificación de instituciones con comportamientos financieros que requieren seguimiento.

Tipos de alertas implementadas:

- Baja ejecución
- Estancamiento
- Reversión
- Aceleración
- Alta ejecución

> **Objetivo:** apoyar el monitoreo preventivo y la priorización de acciones de seguimiento.

<p align="center">
    <img src="imagenes/Dashboard_Alertas.png" width="950">
</p>

---

## 4. Segmentación de Instituciones

Presenta los resultados obtenidos mediante el algoritmo **K-Means**, agrupando las instituciones educativas según características similares de ejecución presupuestal.

Cada segmento representa un perfil financiero diferente que facilita el análisis comparativo entre instituciones.

> **Objetivo:** identificar perfiles de comportamiento y apoyar procesos de focalización institucional.

<p align="center">
    <img src="imagenes/Dashboard_Segmentación.png" width="950">
</p>

---

## 5. Analítica Predictiva

Dashboard orientado a presentar los resultados obtenidos mediante el modelo supervisado **Random Forest**, permitiendo visualizar la clasificación automática de alertas presupuestales y el desempeño del modelo analítico.

Incluye información relacionada con:

- Clasificación de alertas.
- Importancia de variables.
- Resultados del modelo supervisado.

> **Objetivo:** automatizar la clasificación de alertas presupuestales y fortalecer el monitoreo basado en evidencia.

<p align="center">
    <img src="imagenes/Dashboard_Predictivo.png" width="950">
</p>

---

# 🤖 Modelos analíticos

Además de la construcción de dashboards interactivos, la solución incorpora técnicas de analítica avanzada que permiten identificar patrones, segmentar instituciones educativas y automatizar la clasificación de alertas presupuestales.

## 🌲 Random Forest

Se implementó un modelo supervisado **Random Forest** para automatizar la clasificación de las alertas presupuestales previamente definidas mediante reglas analíticas.

### Características

- Clasificación automática de alertas presupuestales.
- Balanceo de clases mediante `class_weight="balanced"`.
- 200 árboles de decisión (`n_estimators = 200`).
- Profundidad máxima de 10 niveles (`max_depth = 10`).
- Semilla fija (`random_state = 42`) para garantizar la reproducibilidad.

### Variables utilizadas

- IND_EJECUCION
- IND_COMPROMISO
- VAR_EJECUCION
- PAGOS
- PRESP_DEFINITIVO
- ANNO
- TRIMESTRE

### Resultados

- Clasificación automática de cinco tipos de alertas.
- Identificación de la importancia relativa de cada variable predictora.
- Validación adicional del modelo excluyendo la variable **VAR_EJECUCION** para evaluar su estabilidad y capacidad de generalización.

---

## 📉 Análisis de Componentes Principales (PCA)

Se utilizó el algoritmo **Principal Component Analysis (PCA)** con el propósito de reducir la dimensionalidad del conjunto de datos y analizar las relaciones estructurales existentes entre los indicadores financieros.

### Objetivos

- Reducir la complejidad del conjunto de datos.
- Identificar componentes con mayor capacidad explicativa.
- Facilitar la interpretación de los patrones financieros.

### Resultados

- Reducción de la dimensionalidad conservando la mayor parte de la variabilidad de los datos.
- Identificación de relaciones entre los indicadores de ejecución, compromiso y recaudo.

---

## 🎯 Segmentación mediante K-Means

Se implementó el algoritmo **K-Means** para agrupar instituciones educativas con comportamientos financieros similares.

### Objetivos

- Identificar perfiles homogéneos de ejecución presupuestal.
- Facilitar la focalización institucional.
- Apoyar la priorización de acciones de seguimiento.

### Resultados

- Identificación de seis segmentos financieros.
- Caracterización de los perfiles de ejecución presupuestal.
- Integración de los resultados dentro del dashboard de segmentación desarrollado en Power BI.

---

# 📈 Principales resultados

Durante el desarrollo de la solución de Business Intelligence se obtuvieron los siguientes resultados:

| Indicador | Resultado |
|-----------|----------:|
| Periodo analizado | 2020–2025 |
| Instituciones educativas analizadas | 1.216 |
| Registros procesados | 99.726 |
| Variables del dataset operacional | 18 |
| Registros del dataset T4 | 25.488 |
| Alertas presupuestales generadas | 43.058 |
| Tipos de alerta | 5 |
| Dashboards desarrollados | 5 |
| Algoritmos implementados | Random Forest, PCA y K-Means |
| Plataforma de visualización | Microsoft Power BI |

---

# ⚙️ Instalación y ejecución

## Requisitos

Para reproducir los principales resultados del proyecto se recomienda disponer del siguiente entorno:

| Software | Versión recomendada |
|----------|---------------------|
| Python | 3.11 o superior |
| Jupyter Notebook / JupyterLab | Última versión |
| Microsoft Power BI Desktop | Junio 2025 o superior |
| Git | Última versión |

---

## Instalación de dependencias

Instale las librerías necesarias mediante:

```bash
pip install -r requirements.txt
```

---

## Ejecución del proyecto

Los notebooks deben ejecutarse siguiendo el orden en que fueron desarrollados durante la investigación:

### 1. Integración de datos

```
01_Integracion_Datos_SIFSE.ipynb
```

Realiza la consolidación de la información histórica del sistema SIFSE correspondiente a las vigencias 2020–2025.

---

### 2. Preparación y análisis exploratorio

```
02_EDA_Preparacion_Datos.ipynb
```

Incluye:

- Limpieza de datos.
- Normalización.
- Perfilamiento.
- Construcción de indicadores.
- Análisis exploratorio.

---

### 3. Modelado analítico

```
03_Modelos_Analiticos.ipynb
```

Implementa:

- Random Forest.
- PCA.
- K-Means.
- Construcción de datasets analíticos.
- Exportación de resultados.

---

## Visualización

El archivo

```
Dashboard_FSE.pbix
```

contiene los cinco dashboards desarrollados durante la investigación y permite explorar de manera interactiva los indicadores financieros, las alertas presupuestales, la segmentación institucional y los resultados del modelo supervisado.

---

# 📂 Reproducibilidad

Con el propósito de favorecer la transparencia y la reproducibilidad de la investigación, este repositorio reúne el código fuente, los notebooks de análisis, los conjuntos de datos analíticos y el dashboard desarrollado en Power BI.

La estructura del proyecto permite reproducir las principales etapas metodológicas desarrolladas durante el Trabajo Fin de Máster:

- Integración de datos.
- Preparación y transformación.
- Análisis exploratorio.
- Construcción de indicadores.
- Modelado analítico.
- Visualización interactiva.

Los conjuntos de datos incluidos corresponden a versiones analíticas derivadas del proceso de preparación de datos. La información original del Sistema de Información de Fondos de Servicios Educativos (SIFSE) no se distribuye debido a restricciones institucionales relacionadas con el uso de información administrativa.

---

# 📜 Licencia

Este proyecto se distribuye bajo la licencia MIT.

Consulte el archivo **LICENSE** para obtener información detallada sobre los permisos y condiciones de uso.

---

# Solución de Business Intelligence para el monitoreo de los Fondos de Servicios Educativos (FSE)

## Trabajo Fin de Máster

**Máster Universitario en Análisis y Visualización de Datos Masivos / Visual Analytics and Big Data**

**Universidad Internacional de La Rioja (UNIR)**

### 👥 Autores

- **Adriano Gómez**
- **Ximena Isabel Pérez Palomino**

**Año:** 2026

---

# 📚 Cómo citar este proyecto

Si utiliza este repositorio con fines académicos o de investigación, cite el proyecto de la siguiente manera:

> Gómez, A., & Pérez Palomino, X. I. (2026). *Solución de Business Intelligence para el monitoreo de los Fondos de Servicios Educativos (FSE) del departamento de Bolívar*. Repositorio de GitHub. https://github.com/aagomezs/TFM-BI-FSE-BOLIVAR

---

# 🙏 Agradecimientos

Este proyecto fue desarrollado por **Adriano Gómez** y **Ximena Isabel Pérez Palomino** como parte del Trabajo Fin de Máster del Máster Universitario en Análisis y Visualización de Datos Masivos / Visual Analytics and Big Data de la Universidad Internacional de La Rioja (UNIR).

Los autores agradecen a la Secretaría de Educación del departamento de Bolívar por facilitar el acceso a la información utilizada durante el desarrollo de la investigación, así como a todas las personas que contribuyeron con sus observaciones y recomendaciones durante la elaboración del proyecto.

---

# 🎯 Contribución del proyecto

La principal contribución de este trabajo consiste en el diseño e implementación de una solución integral de Business Intelligence aplicada al monitoreo de los Fondos de Servicios Educativos del departamento de Bolívar.

La solución integra procesos ETL, análisis exploratorio, modelado analítico y visualización interactiva para transformar datos administrativos en información útil para la toma de decisiones, fortaleciendo los procesos de seguimiento, control y gestión financiera dentro de la Secretaría de Educación.

Adicionalmente, el proyecto incorpora técnicas de analítica avanzada como Random Forest, Análisis de Componentes Principales (PCA) y K-Means, demostrando el potencial de estas metodologías para apoyar la identificación temprana de desviaciones presupuestales, la segmentación institucional y la generación de alertas basadas en evidencia.