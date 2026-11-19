# Detección de bordes en X (Sobel X)

## 1. Descripción general

La función `edge_x()` realiza la detección de bordes de una imagen mediante el operador Sobel en dirección X. Este operador calcula la variación horizontal de la intensidad de los píxeles, permitiendo identificar principalmente los bordes verticales de los objetos.

Antes de aplicar el filtro, cada píxel se convierte a escala de grises mediante una combinación ponderada de sus canales RGB. Posteriormente, se aplica una máscara Sobel X de 3×3 para calcular la derivada parcial horizontal.

## 2. Proceso de funcionamiento

1. Abre la imagen BMP de entrada y crea el archivo de salida `imagen_edge_x.bmp`.
2. Lee y copia el encabezado de 54 bytes de la imagen.
3. Obtiene las dimensiones de la imagen y calcula el tamaño de cada fila considerando el relleno (*padding*) del formato BMP.
4. Carga los píxeles de la imagen en memoria.
5. Convierte cada píxel a escala de grises utilizando la fórmula:

   \[
   Gray = 0.21R + 0.72G + 0.07B
   \]

6. Aplica la máscara Sobel X sobre una región de 3×3 píxeles alrededor de cada posición.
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
// Deteccion de bordes por derivada parcial en X (Sobel X)
extern void edge_x(char nombre_imagen[80]) {
    FILE *image = fopen(nombre_imagen, "rb");
    FILE *outputImage = fopen("imagen_edge_x.bmp", "wb");

    if (!image || !outputImage) {
        printf("Error al abrir los archivos.\n");
        return;
    }

    unsigned char header[54];
    fread(header, sizeof(unsigned char), 54, image);
    fwrite(header, sizeof(unsigned char), 54, outputImage);

    int width = *(int*)&header[18];
    int height = *(int*)&header[22];
    if (height < 0) height = -height;

    int row_padded = (width * 3 + 3) & (~3);

    unsigned char** input_rows = (unsigned char**)malloc(height * sizeof(unsigned char*));
    unsigned char** output_rows = (unsigned char**)malloc(height * sizeof(unsigned char*));

    for (int i = 0; i < height; i++) {
        input_rows[i] = (unsigned char*)malloc(row_padded);
        output_rows[i] = (unsigned char*)malloc(row_padded);
        fread(input_rows[i], sizeof(unsigned char), row_padded, image);
    }

    // Kernel Sobel X: [-1, 0, 1 / -2, 0, 2 / -1, 0, 1]
    int Gx[3][3] = {
        {-1, 0, 1},
        {-2, 0, 2},
        {-1, 0, 1}
    };

    for (int y = 0; y < height; y++) {
        for (int x = 0; x < width; x++) {
            int sumX = 0;

            for (int dy = -1; dy <= 1; dy++) {
                int ny = y + dy;
                if (ny >= 0 && ny < height) {
                    for (int dx = -1; dx <= 1; dx++) {
                        int nx = x + dx;
                        if (nx >= 0 && nx < width) {
                            int idx = nx * 3;
                            unsigned char b = input_rows[ny][idx + 0];
                            unsigned char g = input_rows[ny][idx + 1];
                            unsigned char r = input_rows[ny][idx + 2];
                            unsigned char gray = 0.21 * r + 0.72 * g + 0.07 * b;

                            sumX += gray * Gx[dy + 1][dx + 1];
                        }
                    }
                }
            }

            int val = abs(sumX);
            if (val > 255) val = 255;
            unsigned char pixel = (unsigned char)val;

            int index = x * 3;
            output_rows[y][index + 0] = pixel;
            output_rows[y][index + 1] = pixel;
            output_rows[y][index + 2] = pixel;
        }

        for (int p = width * 3; p < row_padded; p++) {
            output_rows[y][p] = input_rows[y][p];
        }
    }

    for (int i = 0; i < height; i++) {
        fwrite(output_rows[i], sizeof(unsigned char), row_padded, outputImage);
        free(input_rows[i]);
        free(output_rows[i]);
    }

    free(input_rows);
    free(output_rows);
    fclose(image);
    fclose(outputImage);
}
```

### 4.2 Parámetros de entrada

| Parámetro | Descripción |
|---|---|
| `nombre_imagen` | Ruta y nombre del archivo BMP que se desea procesar. |

### 4.3 Máscara Sobel X

La función utiliza la siguiente matriz de convolución:

$$
G_x =
\begin{bmatrix}
-1 & 0 & 1 \\
-2 & 0 & 2 \\
-1 & 0 & 1
\end{bmatrix}
$$

Esta máscara calcula la variación de intensidad en dirección horizontal. Los cambios detectados permiten resaltar principalmente los bordes verticales de la imagen.

### 4.4 Salida

La función genera un archivo BMP llamado `imagen_edge_x.bmp`, que contiene la imagen resultante de aplicar la detección de bordes en X.

## 5. Resultados visuales

### Imagen original

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/original_edge_x.bmp" width="400">
</p>


### Imagen procesada


<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/edge_x.bmp" width="400">
</p>
