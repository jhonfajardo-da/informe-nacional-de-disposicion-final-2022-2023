# informe-nacional-de-disposicion-final-2022-2023

# 📊 Análisis de datos de disposición final de residuos en Colombia (2022-2023)

## 📌 Descripción del proyecto

Este proyecto consiste en un proceso de limpieza, transformación, validación y análisis de datos relacionados con la disposición final de residuos sólidos en Colombia durante los años 2022 y 2023.

El objetivo principal es mejorar la calidad de la información original y desarrollar un dashboard interactivo en Power BI que permita analizar los sitios de disposición final, operadores, ubicación geográfica y cantidades de residuos reportadas.

## 🎯 Objetivos

- Explorar y comprender la estructura de la base de datos original.
- Identificar inconsistencias, valores faltantes y posibles duplicados.
- Estandarizar nombres de columnas y valores categóricos.
- Corregir problemas de codificación de caracteres especiales.
- Normalizar códigos DANE para conservar los ceros iniciales.
- Validar y transformar variables de fecha.
- Analizar la consistencia de las variables numéricas.
- Construir un dashboard interactivo en Power BI.

## 🛠️ Herramientas utilizadas

| Herramienta | Aplicación |
|---|---|
| Python | Limpieza y transformación de datos |
| Google Colab | Entorno de desarrollo |
| Pandas | Manipulación y análisis de datos |
| NumPy | Operaciones y validaciones numéricas |
| Excel | Almacenamiento de datos procesados |
| Power BI | Visualización y análisis de información |
| Git y GitHub | Control de versiones y publicación |

## 🔎 Proceso de limpieza de datos

### 1. Exploración inicial
- Revisión de dimensiones y estructura de la base.
- Identificación de tipos de datos.
- Análisis de valores nulos y valores únicos.
- Exploración de variables categóricas y numéricas.

### 2. Estandarización de columnas
- Conversión de nombres de columnas a mayúsculas.
- Eliminación de tildes y caracteres especiales.
- Sustitución de espacios por guiones bajos.
- Corrección de nombres inconsistentes.

### 3. Limpieza de variables categóricas
- Eliminación de espacios innecesarios.
- Corrección de problemas de codificación de caracteres.
- Estandarización de nombres de municipios y operadores cuando existía evidencia suficiente.

### 4. Normalización de códigos DANE
- Conversión de códigos a formato texto.
- Recuperación de ceros iniciales mediante relleno a cinco caracteres.
- Validación de consistencia entre códigos DANE, municipios y departamentos.

### 5. Tratamiento de fechas
- Conversión de fechas almacenadas como números seriales de Excel.
- Normalización de valores como `SIN INFORMACIÓN` y `NO POSEE`.
- Identificación de fechas faltantes.
- Detección de fechas futuras pendientes de validación.

### 6. Validación de operadores
- Identificación de diferencias ortográficas y errores de codificación.
- Creación de la variable `OPERADOR_SITIO_DE_DF_LIMPIO`.
- Identificación de registros con el identificador `NO REGISTRA`.
- Conservación de los nombres originales para garantizar la trazabilidad.

### 7. Detección de duplicados
- Identificación de duplicados exactos.
- Revisión de posibles duplicados mediante año, códigos DANE y nombre del sitio.
- Conservación de registros que requieren validación adicional con la fuente original.

### 8. Validación de variables numéricas
- Revisión de valores mínimos, máximos y promedios.
- Identificación de valores negativos y ceros.
- Análisis de la relación entre toneladas promedio por día y total anual reportado.

## 📈 Resultados del proceso

| Indicador | Resultado |
|---|---:|
| Registros originales | 2.674 |
| Registros finales | 2.674 |
| Variables originales | 18 |
| Variables finales | 20 |
| Duplicados exactos | 0 |
| Nombres de operadores originales | 284 |
| Nombres de operadores estandarizados | 265 |
| Registros con identificador `NO REGISTRA` | 4 |
| Registros con fecha final de vida útil faltante | 173 |
| Registros con fuente de vida útil faltante | 177 |
| Registros involucrados en posibles duplicados | 46 |

## 💡 Hallazgos relevantes

- Se conservaron los 2.674 registros originales.
- Se identificaron 184 registros afectados por valores faltantes en las variables relacionadas con la vida útil de los sitios.
- Se encontraron 46 registros distribuidos en 23 grupos con coincidencias en determinadas variables. No se eliminaron porque requieren validación con la fuente original.
- Se identificaron cuatro registros sin identificador de operador.
- El 82,20 % de los registros presentó una relación equivalente a 360 días entre el total anual y el promedio diario reportado.

## 📊 Dashboard en Power BI

Se desarrolló un dashboard interactivo para facilitar la exploración de la información relacionada con la disposición final de residuos sólidos en Colombia.

El informe incluye:

- Indicadores de toneladas promedio por día.
- Análisis de toneladas anuales por departamento.
- Distribución porcentual de la información.
- Mapa geográfico de los sitios de disposición final.
- Filtros por departamento, municipio, año y operador.
- Información sobre la fecha final de vida útil de los sitios.

## 📁 Estructura del repositorio

```text
Disposicion-Final-Residuos-Colombia/
│
├── README.md
│
├── data/
│   └── Base_Datos_Disposicion_Final_Limpia.xlsx
│
├── notebooks/
│   └── Limpieza_D
