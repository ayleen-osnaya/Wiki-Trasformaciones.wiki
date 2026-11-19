# Comparación de métricas de rendimiento: 4 transformaciones en paralelo

## 1. Objetivo

Evaluar y comparar el rendimiento de los tres equipos al ejecutar simultáneamente cuatro transformaciones de procesamiento de imágenes, utilizando un conjunto de diez imágenes de gran formato.

Se busca analizar el comportamiento de cada implementación mediante diferentes métricas de rendimiento, considerando el tiempo de ejecución, consumo de recursos y capacidad de procesamiento.

## 2. Configuración de las pruebas

### 2.1 Transformaciones utilizadas

Las transformaciones ejecutadas durante esta prueba fueron:

| Transformación | Operación | Página |
|---|---|---|
| inv_hor_color | Inversión horizontal a color | [inv_hor_color](4.-inv_hor_color) |
| inv_hor_gray | Inversión horizontal en escala de grises | [inv_hor_gray](4.1-inv_hor_gray) |
| inv_ver_color | Inversión vertical a color | [inv_ver_color](5.-inv_ver_color) |
| inv_ver_gray | Inversión vertical en escala de grises | [inv_ver_gray](5.1-inv_ver_gray) |


### 2.2 Conjunto de imágenes

Para realizar las pruebas se utilizaron diez imágenes de gran formato, con dimensiones superiores a 2000 × 2000 píxeles.

| Imagen | Resolución (px) | Tamaño (MB) |
|---|---|---|
| Imagen 1 | [2048 x 2048] | [12] |
| Imagen 2 | [2048 x 2048] | [12] |
| Imagen 3 | [2048 x 2048] | [12] |
| Imagen 4 | [2048 x 2048] | [12] |
| Imagen 5 | [2048 x 2048] | [12] |
| Imagen 6 | [2048 x 2048] | [12] |
| Imagen 7 | [2048 x 2048] | [12] |
| Imagen 8 | [2048 x 2048] | [12] |
| Imagen 9 | [2048 x 2048] | [12] |
| Imagen 10 | [2048 x 2048] | [12] |



## 3. Características de los equipos

|                     | Ayleen                        | Neto                         | Amir                                                |
|---------------------|-------------------------------|------------------------------|-----------------------------------------------------|
| Procesador          | Intel(R) Core(TM) i7-14650    | AMD Ryzen 9 8940HX           | 12th Gen Intel(R) Core(TM) i5-1235U                 |
| Frecuencia de reloj | 2.20 GHz                      | 4.66 GHz (2.40 GHz mín)      | 4400 MHz máxima, 400 MHz mínima                     |
| Memoria RAM         | 32 GB DDR5                    | 16 GB DDR5                   | 20172536 kB (aproximadamente 19.2 GB)               |
| Sistema Operativo   | Windows 11 Pro                | Windows 11                   | Ubuntu 24.04.4 LTS (Kernel Linux 7.0.0-31-generic)  |


## 4. Resultados obtenidos

### Tiempo de ejecución

| Equipo | Tiempo total (s) | 
|---|---:|
| Ayleen | [26.240000] | 
| Neto | [59.411000] | 
| Amir| [56.478000 - 79.668000 ] | 

**Gráfica de comparación:**

![Comparación de tiempos de ejecución](https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/grafica.jpeg)

## 5. Análisis comparativo

### 5.1 Comparación general

El equipo de Ayleen terminó las cuatro transformaciones en 26.24 s, mientras que el de Neto tardó 59.41 s. Esto quiere decir que el equipo de Ayleen fue aproximadamente 2.26 veces más rápido, a pesar de que el procesador de Neto reporta una frecuencia de reloj más alta (4.66 GHz contra 2.20 GHz).

Esto muestra que la frecuencia de reloj por sí sola no determina el rendimiento. En un programa paralelo también influyen el número de núcleos e hilos disponibles, la memoria, la velocidad del disco (ya que se leen y escriben 10 imágenes de 12 MB) y el modo de energía del equipo durante la prueba. Además, la frecuencia reportada para el equipo de Ayleen es la frecuencia base, mientras que la de Neto es la máxima, por lo que no son directamente comparables.

El equipo de Amir, su procesador i5-1235U es de bajo consumo (serie U) y tiene menos núcleos que los otros dos, por lo que se esperaría el mayor tiempo de ejecución.

### 5.2 Equipo con mejor rendimiento

El equipo de Ayleen obtuvo el mejor rendimiento: tuvo el menor tiempo total (26.24 s), el menor tiempo por imagen de salida (0.656 s) y la mayor cantidad de imágenes procesadas por segundo. Estos resultados se pueden atribuir a su procesador de la serie 14 de Intel, con varios núcleos de alto rendimiento, y a sus 32 GB de RAM DDR5, el doble que el equipo de Neto, lo que permite mantener en memoria varias imágenes al mismo tiempo mientras se ejecutan las cuatro transformaciones.


## 6. Conclusiones

La ejecución de cuatro transformaciones en paralelo permitió comparar el rendimiento de tres equipos con características distintas. 

Los resultados muestran que una mayor frecuencia de reloj no garantiza un mejor tiempo de ejecución. En programas paralelos con imágenes grandes también importan el número de núcleos, la cantidad de memoria RAM, la velocidad de lectura y escritura del disco y las condiciones del sistema al momento de la prueba. El procesamiento paralelo con OpenMP permite aprovechar mejor los equipos con más núcleos y más memoria, por lo que es la opción adecuada para procesar varias imágenes de gran formato al mismo tiempo.












# Comparación de métricas de rendimiento: 8 transformaciones en paralelo

El objetivo , equipos utilizados e imagenes procesadas, son las mismas, lo que cambia en este benchmark en la cantidad de tranformaciones y por lo tanto resultados.

## 1. Configuración de las pruebas

### 1.1 Transformaciones utilizadas

Las transformaciones ejecutadas durante esta prueba fueron:

| Transformación | Operación | Página |
|---|---|---|
| inv_hor_color | Inversión horizontal a color | [inv_hor_color](4.-inv_hor_color) |
| inv_hor_gray | Inversión horizontal en escala de grises | [inv_hor_gray](4.1-inv_hor_gray) |
| inv_ver_color | Inversión vertical a color | [inv_ver_color](5.-inv_ver_color) |
| inv_ver_gray | Inversión vertical en escala de grises | [inv_ver_gray](5.1-inv_ver_gray) |
| blur_color | Desenfoque a color | [blur_color](6.-blur_color) |
| blur_gray | Desenfoque en escala de grises | [blur_gray](6.1-blur_gray) |
| edge_x | Detección de bordes mediante Sobel X | [edge_x](7.-edge_x) |
| edge_y | Detección de bordes mediante Sobel Y | [edge_y](8.-edge_y) |


## 3. Resultados obtenidos

### Tiempo de ejecución

| Equipo | Tiempo total (s) | 
|---|---:|
| Ayleen | 20.7600 | 
| Neto | 21.800 | 
| Amir| 28.4200 | 

**Gráfica de comparación:**

![Comparación de tiempos de ejecución](https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/grafica_2.png)

## 4. Análisis comparativo

### 4.1 Comparación general

Los tres equipos completaron las ocho transformaciones en tiempos cercanos. El equipo de Ayleen tardó 20.76 s y el de Neto 21.80 s, una diferencia de apenas 1.04 s (alrededor de 5 %). El equipo de Amir tardó 28.42 s, aproximadamente 37 % más que el de Ayleen y 30 % más que el de Neto.

La diferencia entre Ayleen y Neto es pequeña porque ambos tienen procesadores de alto rendimiento con muchos núcleos, lo que les permite repartir bien el trabajo de las ocho transformaciones. El equipo de Amir usa un procesador i5-1235U de la serie U, diseñado para bajo consumo de energía, con menos núcleos de alto rendimiento. Por eso puede ejecutar menos hilos de forma eficiente al mismo tiempo.

Esta prueba incluye transformaciones más costosas que las inversiones: el desenfoque y la detección de bordes con Sobel aplican una máscara de 3 × 3 sobre cada píxel. Eso implica varias operaciones por píxel en lugar de solo moverlo de lugar. Con más cálculo por píxel, el número de núcleos y la capacidad del procesador influyen más en el tiempo total.

### 4.2 Equipo con mejor rendimiento

El equipo de Ayleen obtuvo el mejor rendimiento: tuvo el menor tiempo total (20.76 s), el menor tiempo por imagen de salida (0.260 s) y la mayor cantidad de imágenes procesadas por segundo (3.85). Su procesador Intel Core i7 de la serie 14, junto con sus 32 GB de RAM DDR5, le permitió manejar las ocho transformaciones en paralelo con la menor espera.

El equipo de Neto quedó muy cerca, con 3.67 imágenes por segundo, por lo que ambos equipos tienen un rendimiento prácticamente equivalente para esta carga de trabajo. El equipo de Amir fue el más lento, como se esperaba por tratarse de un procesador de bajo consumo.

## 5. Conclusiones

La ejecución de ocho transformaciones en paralelo mostró que los equipos con procesadores de alto rendimiento (Ayleen y Neto) obtienen tiempos muy similares. El equipo de bajo consumo (Amir) tarda alrededor de un tercio más.

Las transformaciones basadas en convolución, como el desenfoque y Sobel, requieren más operaciones por píxel que las inversiones. Por eso, en esta prueba el número de núcleos y la capacidad de cómputo del procesador fueron los factores más importantes. El uso de OpenMP permitió repartir las ocho transformaciones entre los hilos disponibles, de modo que los equipos con más núcleos aprovecharon mejor el paralelismo.