# Evaluación financiera de un proyecto de inversión para Grupo Bimbo

## 1. Descripción del proyecto

Este proyecto consiste en la evaluación financiera de una inversión hipotética en modernización de equipo de producción para Grupo Bimbo, S.A.B. de C.V.

El análisis considera una inversión inicial de 50 millones de pesos en 2026 y una proyección de flujos de efectivo para el periodo 2027–2031. A partir de estos datos se calculan indicadores financieros que permiten analizar la rentabilidad y recuperación de la inversión.

Los datos de inversión, ahorros y demás parámetros utilizados corresponden a supuestos académicos y no representan una inversión anunciada ni una proyección oficial de Grupo Bimbo.

## 2. Objetivo

Evaluar la viabilidad financiera de un proyecto hipotético de inversión mediante la proyección de flujos de efectivo y el cálculo de indicadores financieros, utilizando Microsoft Excel y Python en Google Colab.

## 3. Herramientas y tecnologías utilizadas

- **Python:** lenguaje de programación utilizado para procesar los datos y realizar los cálculos.
- **Google Colab:** entorno en la nube para ejecutar los archivos de Python.
- **Microsoft Excel:** herramienta utilizada para elaborar el modelo financiero y organizar los datos.
- **GitHub:** plataforma para almacenar y compartir los archivos del proyecto.

### Bibliotecas de Python

| Biblioteca | Función |
|---|---|
| pandas | Lectura y organización de datos. |
| numpy | Operaciones numéricas. |
| numpy-financial | Cálculo de indicadores financieros, como el VAN y la TIR. |
| matplotlib | Elaboración de gráficos, cuando se requiere. |
| openpyxl | Lectura de archivos de Excel. |

## 4. Requisitos del entorno

Para ejecutar el proyecto se requiere:

- Una cuenta de Google para utilizar Google Colab.
- Conexión a internet.
- El archivo de Excel `Evaluacion_Inversion_Grupo_Bimbo_2027_2031.xlsx`.
- Los archivos de código fuente `.ipynb` y `.py`.
- Las bibliotecas de Python mencionadas anteriormente.

Google Colab proporciona el entorno de Python y varias bibliotecas preinstaladas. Para instalar la biblioteca financiera utilizada en el proyecto, ejecutar la siguiente instrucción en una celda:

```python
!pip install numpy-financial
```

No se requiere instalar Python ni configurar rutas locales en una computadora, ya que la ejecución se realiza desde Google Colab.

## 5. Estructura del proyecto

```text
Proyecto_3_Evaluacion_Proyectos_Inversion/
│
├── 01_Fuentes_Informacion/
│
├── 02_Datos_Procesados/
│   ├── Supuestos_Inversion.xlsx
│   ├── Desglose_Inversion_Inicial.xlsx
│   └── Ahorros_Proyectados.xlsx
│
├── 03_Excel/
│   └── Evaluacion_Inversion_Grupo_Bimbo_2027_2031.xlsx
│
├── 04_Python/
│   ├── Evaluacion_Inversion_Grupo_Bimbo_2027_2031.ipynb
│   └── Evaluacion_Inversion_Grupo_Bimbo_2027_2031.py
│
├── 05_Documentacion/
│   └── Documento_Teorico_Metodologico_Evaluacion_Inversion.pdf
│
├── 06_Resultados_Graficos/
│
└── README.md
```

## 6. Ejecución del proyecto

El proyecto cuenta con dos archivos de Python que pueden ejecutarse en Google Colab.

### A. Notebook documentado (.ipynb)

Este archivo contiene el desarrollo del código organizado por secciones, con títulos y explicaciones breves de cada procedimiento.

**Pasos para ejecutarlo:**

1. Descargar el archivo `.ipynb` de la carpeta `04_Python`.
2. Ingresar a [Google Colab](https://colab.research.google.com/).
3. Seleccionar la opción **Archivo → Subir notebook**.
4. Seleccionar el archivo descargado.
5. Ejecutar la celda de instalación de bibliotecas, si es necesario.
6. Ejecutar las celdas en orden, desde el inicio hasta el final.
7. Cuando se solicite, cargar el archivo `Evaluacion_Inversion_Grupo_Bimbo_2027_2031.xlsx`.
8. Revisar los resultados obtenidos en las diferentes secciones del notebook.

### B. Script de Python (.py)

Este archivo contiene el código de manera continua, sin las explicaciones del notebook.

**Pasos para ejecutarlo:**

1. Descargar el archivo `.py` de la carpeta `04_Python`.
2. Ingresar a [Google Colab](https://colab.research.google.com/).
3. Crear un nuevo notebook.
4. Cargar el archivo `.py` y el libro de Excel cuando el programa lo solicite.
5. Ejecutar el script desde el entorno de Colab.
6. Consultar los resultados generados.

## 7. Metodología

El procedimiento realizado comprende las siguientes etapas:

1. Organización de los supuestos y datos de la inversión.
2. Lectura del modelo financiero elaborado en Excel.
3. Identificación de los flujos de efectivo del proyecto.
4. Cálculo del Valor Actual Neto (VAN).
5. Cálculo de la Tasa Interna de Retorno (TIR).
6. Determinación del periodo de recuperación de la inversión.
7. Análisis de sensibilidad mediante diferentes niveles de ahorro anual.
8. Organización e interpretación de los resultados.

## 8. Indicadores financieros obtenidos

Los principales resultados del escenario base son:

| Indicador | Resultado |
|---|---:|
| Inversión inicial | 50.00 MDP |
| Tasa de descuento | 12.00% |
| Valor Actual Neto (VAN) | 0.4202 MDP |
| Tasa Interna de Retorno (TIR) | 12.3240% |
| Periodo de recuperación | 3.79 años |

Los resultados corresponden a los supuestos establecidos para el ejercicio académico.

## 9. Resultados y archivos generados

El proyecto integra los resultados del modelo financiero, los cálculos realizados en Python y las gráficas elaboradas en Excel.

Entre los principales productos se encuentran:

- Modelo financiero en Excel.
- Notebook documentado de Python.
- Script de Python.
- Gráficas de flujos de efectivo, recuperación de la inversión, sensibilidad del VAN y comparación entre la TIR y la tasa de descuento.
- Documento teórico y metodológico en formato PDF.

## 10. Consideraciones

La evaluación se desarrolla con fines académicos. Los resultados dependen de los supuestos establecidos y no constituyen una recomendación de inversión ni una evaluación oficial de Grupo Bimbo.

El modelo utiliza una metodología simplificada y no incorpora elementos como inflación, capital de trabajo ni financiamiento adicional. Por ello, los resultados deben interpretarse considerando estas limitaciones.

## 11. Autoría

Proyecto elaborado como parte del portafolio académico de la asignatura **Cálculo Actuarial I**, correspondiente a la carrera de Actuaría y Ciencia de Datos de la Universidad Michoacana de San Nicolás de Hidalgo.
