# Proyecto 13 – Similitud coseno (TF-IDF) entre reclamos de SUSALUD y causas de defunción de SINADEF (2023)

Este repositorio contiene el análisis exploratorio y la limpieza de los datos usados para detectar coincidencias semánticas entre los reclamos de los usuarios y las causas registradas en los certificados de defunción.

## Cómo ejecutarlo

1. Sube los archivos de datos a la carpeta de trabajo (en Colab, `/content/`) o cambia la variable `RUTA` al inicio de cada cuaderno.
2. Ejecuta los cuadernos **en orden**: el 01 genera datos limpios que usan el 02 y el 04.
3. Cada cuaderno guarda sus datos limpios en `datos_limpios/` (formato parquet).

## Cuadernos

| Cuaderno | Archivo de entrada | Qué hace |
|---|---|---|
| `01_eda_reclamos_susalud.ipynb` | `RECLAMOS_2023_v3.xlsx` | Quita reclamos repetidos, fechas fuera de 2023, estados duplicados y reclamos sin clasificación; construye el texto de `DE_CLASIF_1/2/3`. |
| `02_eda_sinadef.ipynb` | `fallecidos_sinadef.csv` | Filtra 2023, descarta edades inválidas y defunciones sin causa A; une las causas A–F en un texto. |
| `03_eda_morbilidad.ipynb` | `Consulta_D2_Hospitalizaciones_Morbilidad_2023_1.csv`, `Consulta_C2_Emergencia_Morbilidad_2023_2.csv`, `Consulta_C2_Emergencia_Morbilidad_2023_3.csv` | Quita filas «no evaluadas» (`NE_0001`) y vacías; prepara los diagnósticos ponderados por número de atendidos. |
| `04_eda_renipress.ipynb` | `RENIPRESS_2026_v8.csv` | Estandariza el código de IPRESS y asigna departamento e institución; verifica el cruce con los reclamos. |
| `05_eda_denuncias_susalud.ipynb` | `CONSULTAS_DENUNCIAS_2023_v2.csv` | Describe las denuncias y consultas a SUSALUD (sin texto libre) por institución y departamento. |

Cada cuaderno termina con una tabla y un gráfico de **cuántas filas se eliminaron en cada paso**.

## Resultado principal

El texto de los reclamos (vocabulario administrativo) y el de las causas de muerte (vocabulario clínico) casi no comparten palabras; el coseno entre ambos es de 0.001. En cambio, los diagnósticos de hospitalización y emergencia sí se parecen a las causas de muerte (coseno ≈ 0.19). Las similitudes encontradas son léxicas, no semánticas, y no permiten inferir causalidad.

## Cuaderno unificado

`Proyecto13_completo.ipynb` reúne en un solo archivo la limpieza y el EDA de las cinco fuentes (partes A–E) y el análisis principal (partes F–J: TF-IDF y coseno con un ejemplo mínimo, comparación `DE_CLASIF_1` vs causa A, TF-IDF por departamento con prueba de permutación, puente de conceptos y tensor, y análisis por institución). Se ejecuta de arriba hacia abajo sin depender de los demás cuadernos.
