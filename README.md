# Incidencia de corrupción en trámites — ENCIG

Cálculo de la **tasa de incidencia de corrupción en trámites relacionados con el gobierno estatal por cada 100,000 habitantes**, a partir de los microdatos de la Encuesta Nacional de Calidad e Impacto Gubernamental (ENCIG) del INEGI.

## Índice

- [Definición del indicador](#definición-del-indicador)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos](#requisitos)
- [Obtención de los datos](#obtención-de-los-datos)
- [Configuración](#configuración)
- [Cómo ejecutar](#cómo-ejecutar)
- [Descripción del flujo de cálculo](#descripción-del-flujo-de-cálculo)
- [Variables y preguntas relevantes](#variables-y-preguntas-relevantes)
- [Resultados generados](#resultados-generados)
- [Adaptar a otro año o entidad](#adaptar-a-otro-año-o-entidad)
- [Notas y limitaciones](#notas-y-limitaciones)

## Definición del indicador

Total de actos de corrupción en la realización de trámites relacionados con el gobierno estatal medidos por la ENCIG, entre la población de Nuevo León de 18 años y más que realizó alguno de los trámites contemplados, multiplicado por 100,000 habitantes.

```
tasa = (actos de corrupción en trámites contemplados / población que realizó alguno de los trámites contemplados) × 100,000
```

El cuaderno calcula por separado los dos componentes de la fórmula:

- **Numerador:** actos de corrupción por trámite (Sección 8, pregunta 8.5).
- **Denominador:** población que realizó alguno de los trámites contemplados (Sección 6, pregunta 6.1).

## Obtención de los datos

1. Identifique el [cuestionario del año](https://www.inegi.org.mx/programas/encig/2021/#documentacion) y las preguntas relevantes:
   - **Pregunta 8.5** (Sección 8): número de veces que un servidor público intentó o se apropió de dinero, regalos o favores.
   - **Pregunta 6.1** (Sección 6): trámites que el informante realizó durante el año.
2. Descargue los [datos abiertos de la ENCIG](https://www.inegi.org.mx/programas/encig/2021/#datos_abiertos) del año correspondiente.
3. Del índice de tablas localice los conjuntos de datos:
   - `conjunto_de_datos_encigAAAA_05_sec_8` → respuestas a la pregunta 8.5.
   - `conjunto_de_datos_encigAAAA_03_sec_6` → respuestas a la pregunta 6.1.
4. Coloque ambos archivos `.csv` en la carpeta definida por `RUTA_BASE`.

## Configuración

Todas las variables que el usuario puede modificar están reunidas en la primera celda de código del cuaderno, bajo el encabezado **Configuración**:

| Variable | Descripción | Valor por defecto |
| --- | --- | --- |
| `ANIO` | Año de la ENCIG a analizar. Las rutas y nombres de archivo se construyen a partir de este valor. | `"2023"` |
| `RUTA_BASE` | Carpeta en Google Drive donde se encuentran los datos y donde se guardan los resultados. | `"/content/drive/MyDrive/Colab Notebooks/ENCIG/{ANIO}/"` |
| `ARCHIVO_SEC_6` | Nombre del archivo de la Sección 6 (trámites realizados). | `"conjunto_de_datos_encig{ANIO}_03_sec_6.csv"` |
| `ARCHIVO_SEC_8` | Nombre del archivo de la Sección 8 (corrupción). | `"conjunto_de_datos_encig{ANIO}_05_sec_8.csv"` |
| `CVE_ENTIDAD` | Clave de la entidad federativa a analizar. | `19` (Nuevo León) |
| `TRAMITES_LISTADOS` | Códigos de los trámites contemplados en el cálculo del indicador. | `["02", "04", "05", "10", "19", "07", "08", "09", "12", "13", "20", "21"]` |

No es necesario editar ninguna otra celda para cambiar de año, entidad o conjunto de trámites.

## Descripción del flujo de cálculo

### Numerador — actos de corrupción

1. Filtra la Sección 8 por la entidad seleccionada (`CVE_ENT == CVE_ENTIDAD`).
2. Conserva solo los registros donde se experimentó un acto de corrupción (`P8_4 == 1`).
3. Normaliza la columna `N_TRA` y convierte `P8_5` a numérico.
4. Calcula la **frecuencia ponderada** de cada acto: `P8_5 × FAC_P18` (factor de expansión).
5. Agrupa por `N_TRA` y suma las frecuencias ponderadas para obtener los actos de corrupción por trámite. Los trámites no listados se agrupan aparte bajo el código `22A` (campo `P8_4_ESP`).

### Denominador — población que realizó algún trámite

1. Filtra la Sección 6 por la entidad seleccionada (`CVE_ENT == CVE_ENTIDAD`).
2. Conserva solo los registros donde la persona realizó el trámite (`P6_1 == 1`).
3. Filtra por los trámites contemplados (`N_TRA ∈ TRAMITES_LISTADOS`).
4. Suma el factor de expansión (`FAC_P18`) de las personas únicas (`ID_PER`) para obtener la población expandida que realizó alguno de los trámites contemplados.

## Variables y preguntas relevantes

**Sección 8 — Corrupción (`conjunto_de_datos_encigAAAA_05_sec_8`)**

| Variable | Descripción |
| --- | --- |
| `CVE_ENT` | Clave de la entidad federativa |
| `N_TRA` | Código identificador del trámite |
| `FAC_P18` | Factor de expansión para la población de 18 años y más |
| `P8_4` | ¿Experimentó un acto de corrupción en el trámite `N_TRA`? (filtro binario) |
| `P8_4_ESP` | Descripción del trámite no incluido en la lista (`N_TRA == "22A"`) |
| `P8_5` | ¿Cuántas veces experimentó un acto de corrupción en el trámite `N_TRA`? |

**Sección 6 — Trámites realizados (`conjunto_de_datos_encigAAAA_03_sec_6`)**

| Variable | Descripción |
| --- | --- |
| `ID_PER` | Identificador único de la persona |
| `CVE_ENT` | Clave de la entidad federativa |
| `N_TRA` | Código identificador del trámite |
| `FAC_P18` | Factor de expansión para la población de 18 años y más |
| `P6_1` | ¿Realizó alguno de los trámites? (filtro binario) |

## Resultados generados

El cuaderno genera gráficas de barras y exporta los siguientes archivos `.csv` a `RUTA_BASE`:

| Archivo | Contenido |
| --- | --- |
| `corruption_frequency_expanded.csv` | Actos de corrupción expandidos por trámite (`N_TRA`). |
| `corruption_frequency_expanded_22A.csv` | Actos de corrupción expandidos en trámites no listados, por descripción. |
| `pob_si_tramites_expanded_{ANIO}.csv` | Población expandida que realizó algún trámite contemplado (denominador). |

## Fuente

Encuesta Nacional de Calidad e Impacto Gubernamental (ENCIG), INEGI — <https://www.inegi.org.mx/programas/encig/>
