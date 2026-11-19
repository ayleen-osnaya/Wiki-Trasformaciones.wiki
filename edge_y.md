# Detección de bordes en Y (Sobel Y)

## 1. Descripción general

La función `edge_y()` realiza la detección de bordes de una imagen mediante el operador Sobel en dirección Y. Este operador calcula la variación vertical de la intensidad de los píxeles, permitiendo identificar principalmente los bordes horizontales de los objetos.

La función convierte cada píxel a escala de grises mediante una combinación ponderada de los canales RGB y posteriormente aplica una máscara Sobel Y de 3×3 para calcular la derivada parcial vertical.

## 2. Proceso de funcionamiento

1. Abre la imagen BMP de entrada y crea el archivo de salida `imagen_edge_y.bmp`.
2. Lee y copia el encabezado de 54 bytes de la imagen.
3. Obtiene las dimensiones de la imagen y calcula el tamaño de cada fila considerando el relleno (*padding*) del formato BMP.
4. Carga los píxeles de la imagen en memoria.
5. Convierte cada píxel a escala de grises utilizando la fórmula:

   \[
   Gray = 0.21R + 0.72G + 0.07B
   \]

6. Aplica la máscara Sobel Y sobre una región de 3×3 píxeles alrededor de cada posición.
7. Calcula el valor absoluto del resultado y limita la intensidad máxima a 255.
8. Guarda el resultado en los tres canales BGR para generar una imagen en escala de grises.
9. Escribe los píxeles procesados en el archivo de salida y libera la memoria utilizada.

## 3. Funciones utilizadas

- **`fopen()`**: abre los archivos de entrada y salida.
- **`fread()`**: lee el encabezado y los datos de la imagen.
- **`fwrite()`**: escribe el encabezado y los píxeles procesados.
- **`malloc()`**: reserva memoria para almacenar las filas de la imagen.
- **`free()`**: libera la memoria reservada.
- **`abs()`**: obtiene el valor absoluto de la derivada calculada.
- **`fclose()`**: cierra los archivos utilizados.

## 4. Implementación

### 4.1 Código fuente

```c
// Deteccion de bordes por derivada parcial en Y (Sobel Y)
extern void edge_y(char nombre_imagen[80]) {
    // Código de la función
}
```

### 4.2 Parámetros de entrada

| Parámetro | Descripción |
|---|---|
| `nombre_imagen` | Ruta y nombre del archivo BMP que se desea procesar. |

### 4.3 Máscara Sobel Y

La función utiliza la siguiente matriz de convolución:

$$
G_y =
\begin{bmatrix}
-1 & -2 & -1 \\
0 & 0 & 0 \\
1 & 2 & 1
\end{bmatrix}
$$

Esta máscara calcula la variación de intensidad en dirección vertical. Los cambios detectados permiten resaltar principalmente los bordes horizontales de la imagen.

### 4.4 Salida

La función genera un archivo BMP llamado `imagen_edge_y.bmp`, que contiene la imagen resultante de aplicar la detección de bordes en Y.

## 5. Resultados visuales


### Imagen original

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/original_edge_y.bmp" width="400">
</p>


### Imagen procesada


<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/edge_y.bmp" width="400">
</p>


