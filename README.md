# Reclamos Sanitarios, Vulnerabilidad Socioeconómica y Mortalidad Provincial en el Perú (2022–2024): Modelamiento por Mínimos Cuadrados

**Curso:** Programación para Análisis y Gestión de Datos II — Ciclo IV (UPC)  
**Autor:** Juan Deyvis Carlos Geronimo (`u20251e976@upc.edu.pe`)  
**Ventana analítica:** Enero de 2022 – Abril de 2024 (28 meses completos disponibles en SINADEF)

---

## 1. Descripción y objetivo del proyecto

Este repositorio contiene el desarrollo completo del proyecto final orientado a evaluar, mediante **Álgebra Lineal Aplicada** (sistemas sobredeterminados, estandarización y número de condición, Ecuaciones Normales, Descomposición en Valores Singulares `SVD` / pseudoinversa de Moore-Penrose y proyección ortogonal en $\operatorname{Col}(A)$), si las variaciones mensuales provinciales en los reclamos sanitarios (**SUSALUD**) explican o anticipan los cambios mensuales en la mortalidad (**MINSA SINADEF**).

Para controlar posibles factores de confusión institucionales y sociales, el sistema integra la expansión de establecimientos reportantes (**RENIPRESS**) y microdatos departamentales ponderados de vulnerabilidad económica, ruralidad y aseguramiento de la **Encuesta Demográfica y de Salud Familiar (`ENDES 2022–2024`)** del **INEI**.

---

## 2. Fuentes de datos oficiales

| Fuente | Institución | Cobertura utilizada | Variables clave | Acceso oficial |
| :--- | :--- | :--- | :--- | :--- |
| **Reclamos en IPRESS** | SUSALUD | `2022-01` a `2024-04` (`793,513` registros iniciales; `275,251` reclamos únicos en ventana) | `CO_ADMIN_SUCE`, `CO_UNICO_RECLAMO`, `FE_PRESEN_RECLA`, `DE_SERVICIO` | [Datos Abiertos SUSALUD](http://datos.susalud.gob.pe/dataset) |
| **RENIPRESS** | SUSALUD | Catálogo nacional (`36,246` IPRESS registradas, `0` UBIGEO inválidos) | `COD_IPRESS`, `UBIGEO`, `DEPARTAMENTO`, `PROVINCIA`, `CATEGORIA` | [Datos Abiertos SUSALUD](http://datos.susalud.gob.pe/dataset) |
| **Fallecidos SINADEF** | MINSA | `2022-01` a `2024-04` (`307,723` registros en ventana; `306,910` georreferenciados, `99.74 %`) | `FECHA`, `AÑO`, `DEPARTAMENTO DOMICILIO`, `PROVINCIA DOMICILIO`, `TIPO LUGAR` | [Datos Abiertos SINADEF](https://www.datosabiertos.gob.pe/dataset/informaci%C3%B3n-de-fallecidos-del-sistema-inform%C3%A1tico-nacional-de-defunciones-sinadef-ministerio) |
| **ENDES (`RECH0`, `RECH4`, `RECH23`)** | INEI | `2022–2024` (`112,226` hogares / `102,855` completos / `413,941` personas; `75` celdas depto × año) | `HV015`, `HV025`, `HV005`, `UBIGEO`, `SH11A`, `SH11C`, `SH11Z`, `HV270` | Descarga automática en el notebook desde `datosabiertos.gob.pe` (`2022_4.zip`, `2023_2.zip`, `2024.zip`) |

> **Nota metodológica sobre cobertura:** SUSALUD publica registros homogéneos desde 2021 y el archivo abierto de SINADEF registra defunciones confirmadas hasta el 5 de mayo de 2024, por lo que `2022-01` a `2024-04` constituye el máximo periodo común completo. Asimismo, siguiendo los lineamientos muestrales del INEI (inferencia válida hasta nivel departamental), los indicadores de **ENDES** se ponderan por departamento y año mediante `HV005 / 1,000,000`.

---

## 3. Estructura del repositorio y flujo del notebook

- **[`Proyecto_5_Juan_Carlos_Geronimo_Final.ipynb`](./Proyecto_5_Juan_Carlos_Geronimo_Final.ipynb):** cuaderno principal reproducido secuencialmente de principio a fin en Google Colab (**85 celdas totales**: `38` de código ejecutadas `[1..38]` sin errores y `47` celdas Markdown documentadas).
- **`.gitignore`:** excluye bases crudas locales (`fallecidos_sinadef.csv` de 365+ MB, `RECLAMOS_*.xlsx`, `RENIPRESS_2026_v8.csv`, `*.zip` de ENDES y carpeta `Datos_ENDES/`) para respetar el límite de tamaño por archivo de GitHub.
- **Diccionarios oficiales de referencia (en `Proyecto/`):** `Diccionario_de_Datos-Rec.xlsx`, `Diccionario_Datos_RENIPRESS.xlsx` y `Capas_Diccionario_Datos_SINADEF.xlsx`.

### Etapas implementadas en el cuaderno

1. **Preparación del entorno:** detección automática de ejecución en **Google Colab** (montando Google Drive) o en entorno local/GitHub.
2. **Carga multifuente (`SUSALUD + RENIPRESS + SINADEF + INEI ENDES`):** lectura textual estricta (`dtype=str`) para conservar ceros iniciales en `UBIGEO` y `COD_IPRESS`, más descarga automática de archivos ZIP de la ENDES si no existen en la ruta de datos.
3. **Auditoría temporal:** verificación de fechas y corte estricto en meses completos (`2022-01` a `2024-04`), excluyendo mayo de 2024 por cobertura truncada al día 5 (`1,209` registros parciales).
4. **Limpieza, georreferenciación y ponderación:** filtrado institucional (`IPRESS`), deduplicación anual de reclamos, enlace territorial de 196 provincias (`100 %` en SUSALUD y `99.74 %` en SINADEF) y ponderación de hogares completos ENDES (`0` valores nulos en `75` celdas).
5. **Construcción del panel y Análisis Exploratorio (`EDA 1` a `EDA 5`):**
   - `EDA 1`: expansión mensual de IPRESS reportantes (`24 → 247`) y cobertura nacional (`40.4 % → 82.5 %` promedio en cierre).
   - `EDA 2`: contraste entre niveles brutos (`r = 0.8745`) y variaciones mensuales (`r = 0.2231`, cayendo a `0.0912` sin Lima `1501`).
   - `EDA 3`: análisis *Leave-One-Province-Out* y perfil de servicios reclamados frente a lugares de fallecimiento.
   - `EDA 4`: auditoría de nulos (`0`), atípicos (`1.5 × IQR`), media, mediana, varianza muestral, desviación estándar, matriz de covarianza, mapa de calor e histogramas empíricos.
   - `EDA 5`: cruce territorial **ENDES × SUSALUD × SINADEF** por estratos socioeconómicos y acceso hospitalario (`EESS`).
6. **Modelamiento matricial ($A \in \mathbb{R}^{987 \times 9}$):** estandarización $z$-score, comparación de grados polinomiales (1–3), resolución mediante **Ecuaciones Normales** y **SVD / Pseudoinversa de Moore-Penrose**, verificación de ortogonalidad ($\|A^Te\|_2$), proyector $P = UU^T$ e Identidad Pitagórica.
7. **Pruebas de sensibilidad y validación (`2024`):** comparación del modelo base (`7` cols) frente al ampliado (`9` cols), exclusión de Lima (`1501`), mortalidad intrahospitalaria (`EESS`), deduplicación estricta, rezago ($t-1 \rightarrow t$), estratos ENDES y validación fuera de muestra sobre enero–abril de 2024.
8. **Resumen ejecutivo y conclusiones técnicas finales.**

---

## 4. Resultados principales verificados

| Indicador / Escenario | Resultado verificado |
| :--- | :--- |
| Panel analítico consecutivo (`m × n`) | **`987 × 9`** en **`74`** provincias (`1,126` pares comparables; `4,284` ausencias no imputadas con cero) |
| Rango y estabilidad numérica ($\kappa$) | Rango completo **`9 / 9`** \| $\kappa(A)$ baja de `6,148,035.46` a **`47.03`** (base 7 cols: `47.01`) |
| Equivalencia Ecuaciones Normales vs. SVD vs. `pinv` | Diferencia máx. **`4.015 × 10⁻¹³`** / **`1.776 × 10⁻¹⁵`** |
| Validación geométrica en $\operatorname{Col}(A)$ | $\|A^Te\|_2 = 4.022 \times 10^{-9}$ \| $\|P - P^T\|_F = 0.000$ \| $\|P^2 - P\|_F = 2.797 \times 10^{-15}$ \| $\operatorname{traza}(P) = 9.0$ \| Pitágoras: `4.609 × 10⁻¹⁶` |
| Ajuste nacional (Base 7 cols vs. +ENDES 9 cols) | `R² = 0.1912` (`RMSE = 70.37`) vs. **`R² = 0.1919`** (`RMSE = 70.34`) |
| Sensibilidad excluyendo **Lima (`1501`)** (`m = 960`) | **`R² = 0.0308`** (`RMSE = 26.52`, $\kappa = 12.92$) \| En `EESS` sin Lima: `R² = 0.0281` |
| Efecto rezagado ($\Delta\text{Reclamos}_{t-1} \to \Delta\text{Defunciones}_t$) | `R² = 0.0486` (`m = 894`) \| Correlación sin Lima: **`r = 0.0010`** |
| Validación fuera de muestra `2024` (Todas vs. Sin Lima) | `R² = 0.1561` (`RMSE = 32.10`) vs. **`R² = -0.0139`** (`RMSE = 18.61`) |
| Estratos ENDES sin Lima (Alta vs. Baja vulnerabilidad) | `R² = 0.0334` (`m = 487`) vs. `R² = 0.0387` (`m = 473`) |
| Brecha territorial ENDES × SINADEF | Sin seguro cayó de `13.67 %` a `8.95 %` (`SIS: 63.74 % → 68.01 %`); **Huancavelica** (`85.20 %` vulnerable, `32.70 %` muertes en `EESS`) vs. **Callao** (`14.72 %`, `58.09 %` en `EESS`) |

**Conclusión central:** El aparente poder explicativo del modelo nacional (`R² = 0.1919`) no proviene de una relación causal ni anticipatoria en las regiones, sino del **apalancamiento extremo de Lima Metropolitana (`1501`)** y del **crecimiento progresivo de IPRESS reportantes (`24 → 247`)**. Al aislar Lima, la señal cae por debajo del `4 %` y se anula en la validación `2024` (`-0.0139`), evidenciando que los tableros de gestión pública deben separar reclamos clínicos críticos de quejas administrativas y reforzar la capacidad hospitalaria rural.

---

## 5. Instrucciones de reproducción

### Opción A: En Google Colab (entorno recomendado)
1. Abrir [`Proyecto_5_Juan_Carlos_Geronimo_Final.ipynb`](./Proyecto_5_Juan_Carlos_Geronimo_Final.ipynb) en **Google Colab**.
2. Colocar los cinco archivos fuente principales (`RECLAMOS_2022_v3.xlsx`, `RECLAMOS_2023_v3.xlsx`, `RECLAMOS_2024_v2_0.xlsx`, `RENIPRESS_2026_v8.csv`, `fallecidos_sinadef.csv`) en tu carpeta de Google Drive:
   ```text
   /content/drive/MyDrive/CICLO 4 UPC/Programación Para Análisis Y Gestión De Datos II/Proyecto/Datos/
   ```
3. Ejecutar todo el cuaderno (`Entorno de ejecución > Ejecutar todas`). Los tres archivos ZIP oficiales de la **ENDES (2022–2024)** se descargarán automáticamente desde `datosabiertos.gob.pe` dentro de esa misma carpeta si aún no están presentes.

### Opción B: Ejecución local (Jupyter / VS Code)
1. Clonar el repositorio e ingresar a la carpeta del proyecto:
   ```bash
   git clone <URL-del-repositorio>
   cd <nombre-del-repositorio>
   ```
2. Instalar las dependencias mínimas de Python (`3.10+`):
   ```bash
   pip install numpy pandas matplotlib openpyxl jupyter
   ```
3. Colocar `RENIPRESS_2026_v8.csv`, `fallecidos_sinadef.csv` y los `RECLAMOS_*.xlsx` en el directorio de ejecución (o dentro de `Proyecto/`).
4. Ejecutar todas las celdas secuencialmente (`Run All`); si los ZIP de la **ENDES** (`2022_4.zip`, `2023_2.zip`, `2024.zip`) no están en la carpeta vinculada (`ruta_datos`), el código los descargará de forma automática.
