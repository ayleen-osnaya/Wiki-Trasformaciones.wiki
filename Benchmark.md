# Comparación de métricas de rendimiento: 4 transformaciones en paralelo

## 1. Objetivo

Evaluar y comparar el rendimiento de los tres equipos al ejecutar simultáneamente cuatro transformaciones de procesamiento de imágenes, utilizando un conjunto de diez imágenes de gran formato.

Se busca analizar el comportamiento de cada implementación mediante diferentes métricas de rendimiento, considerando el tiempo de ejecución, consumo de recursos y capacidad de procesamiento.

## 2. Configuración de las pruebas

### 2.1 Transformaciones utilizadas

Las transformaciones ejecutadas durante esta prueba fueron:

| Transformación | Operación | Página |
|---|---|---|
| inv_hor_color | Inversión horizontal a color | [inv_hor_color](inv_hor_color) |
| inv_hor_bn | Inversión horizontal en escala de grises | [inv_hor_bn](inv_hor_bn) |
| inv_ver_color | Inversión vertical a color | [inv_ver_color](inv_ver_color) |
| inv_ver_bn | Inversión vertical en escala de grises | [inv_ver_bn](inv_ver_bn) |

### 2.2 Conjunto de imágenes

Para realizar las pruebas se utilizaron diez imágenes de gran formato, con dimensiones superiores a 2000 × 2000 píxeles.

| Imagen | Resolución (px) | Tamaño (MB) |
|---|---|---|
| Imagen 1 | [Ancho × Alto] | [Tamaño] |
| Imagen 2 | [Ancho × Alto] | [Tamaño] |
| Imagen 3 | [Ancho × Alto] | [Tamaño] |
| Imagen 4 | [Ancho × Alto] | [Tamaño] |
| Imagen 5 | [Ancho × Alto] | [Tamaño] |
| Imagen 6 | [Ancho × Alto] | [Tamaño] |
| Imagen 7 | [Ancho × Alto] | [Tamaño] |
| Imagen 8 | [Ancho × Alto] | [Tamaño] |
| Imagen 9 | [Ancho × Alto] | [Tamaño] |
| Imagen 10 | [Ancho × Alto] | [Tamaño] |

### 2.3 Condiciones de ejecución

[Describir las condiciones bajo las cuales se realizaron las pruebas, incluyendo configuración del procesamiento paralelo, número de ejecuciones y condiciones del sistema.]

## 3. Características de los equipos

| Característica | Equipo 1 | Equipo 2 | Equipo 3 |
|---|---|---|---|
| Procesador | [ ] | [ ] | [ ] |
| Núcleos / Hilos | [ ] | [ ] | [ ] |
| Memoria RAM | [ ] | [ ] | [ ] |
| Sistema operativo | [ ] | [ ] | [ ] |
| Lenguaje utilizado | [ ] | [ ] | [ ] |
| Bibliotecas | [ ] | [ ] | [ ] |

## 4. Métricas de rendimiento

Se consideran las siguientes métricas para evaluar el comportamiento de cada equipo:

| Métrica | Descripción | Unidad |
|---|---|---|
| Tiempo total | Tiempo requerido para completar el procesamiento de las diez imágenes. | segundos |
| Tiempo promedio | Tiempo promedio de procesamiento por imagen. | segundos |
| Uso de CPU | Porcentaje de utilización del procesador durante la ejecución. | % |
| Uso de RAM | Cantidad de memoria utilizada durante el procesamiento. | MB |
| Throughput | Cantidad de imágenes procesadas por unidad de tiempo. | imágenes/s |

## 5. Resultados obtenidos

### 5.1 Tiempo de ejecución

| Equipo | Tiempo total (s) | Tiempo promedio (s) |
|---|---:|---:|
| Equipo 1 | [ ] | [ ] |
| Equipo 2 | [ ] | [ ] |
| Equipo 3 | [ ] | [ ] |

**Gráfica de comparación:**

![Comparación de tiempos de ejecución](RUTA_DE_LA_IMAGEN)

### 5.2 Uso del procesador (CPU)

| Equipo | Uso promedio (%) | Uso máximo (%) |
|---|---:|---:|
| Equipo 1 | [ ] | [ ] |
| Equipo 2 | [ ] | [ ] |
| Equipo 3 | [ ] | [ ] |

**Gráfica de comparación:**

![Comparación de uso de CPU](RUTA_DE_LA_IMAGEN)

### 5.3 Consumo de memoria RAM

| Equipo | RAM promedio (MB) | RAM máxima (MB) |
|---|---:|---:|
| Equipo 1 | [ ] | [ ] |
| Equipo 2 | [ ] | [ ] |
| Equipo 3 | [ ] | [ ] |

**Gráfica de comparación:**

![Comparación de uso de RAM](RUTA_DE_LA_IMAGEN)

### 5.4 Throughput

| Equipo | Imágenes procesadas | Tiempo total (s) | Throughput (imágenes/s) |
|---|---:|---:|---:|
| Equipo 1 | 10 | [ ] | [ ] |
| Equipo 2 | 10 | [ ] | [ ] |
| Equipo 3 | 10 | [ ] | [ ] |

**Gráfica de comparación:**

![Comparación de throughput](RUTA_DE_LA_IMAGEN)

## 6. Análisis comparativo

### 6.1 Comparación general

[Analizar los resultados obtenidos por los tres equipos y explicar las diferencias de rendimiento.]

### 6.2 Equipo con mejor rendimiento

[Indicar qué equipo obtuvo los mejores resultados y justificarlo mediante las métricas.]

### 6.3 Comportamiento del procesamiento paralelo

[Describir cómo se comportó la ejecución simultánea de las cuatro transformaciones y qué efectos tuvo sobre los recursos del sistema.]

## 7. Conclusiones

[Redactar las conclusiones correspondientes a la ejecución de cuatro transformaciones en paralelo.]

