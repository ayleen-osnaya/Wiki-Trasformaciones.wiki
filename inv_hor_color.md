# Inversión horizontal de imagen a color

## 1. Descripción general

La transformación de inversión horizontal a color consiste en girar una imagen BMP sobre su eje vertical, intercambiando la posición de los píxeles de izquierda a derecha, sin modificar su información de color.

El propósito de esta operación es obtener una imagen reflejada horizontalmente, conservando sus dimensiones originales y los valores RGB de cada píxel.

La función permite indicar la ruta de la imagen original y el nombre con el que se guardará la imagen procesada. Además, registra información sobre el procesamiento en un archivo de texto llamado `output_log.txt`.

## 2. Proceso de funcionamiento

El procesamiento de la imagen se realiza mediante los siguientes pasos:

1. **Recepción de parámetros:** La función recibe el nombre que tendrá la imagen de salida y la ruta de la imagen original.
2. **Construcción del nombre de salida:** Se genera la ruta del archivo de salida dentro de la carpeta `img`, agregando la extensión `.bmp`.
3. **Apertura de archivos:** Se abre la imagen original en modo lectura binaria y se crea el archivo donde se guardará la imagen procesada.
4. **Lectura de la cabecera:** Se leen los primeros 54 bytes de la imagen BMP y se copian al archivo de salida.
5. **Obtención de dimensiones:** A partir de la información de la cabecera se obtienen el tamaño, el ancho, el alto y los bits por píxel de la imagen.
6. **Reserva de memoria:** Se crean tres arreglos dinámicos para almacenar los valores de los canales azul, verde y rojo (BGR) de cada píxel.
7. **Lectura de píxeles:** Se leen los valores de los canales de color y se almacenan en sus respectivos arreglos.
8. **Inversión horizontal:** Se recorre cada fila de la imagen en orden inverso para reorganizar los píxeles horizontalmente.
9. **Generación de la imagen:** Los valores BGR reorganizados se escriben en el archivo BMP de salida.
10. **Registro del procesamiento:** Se agrega información al archivo `output_log.txt`, incluyendo el nombre de la función, la ruta de entrada y el número de localidades leídas y escritas.
11. **Liberación de recursos:** Se libera la memoria dinámica y se cierran los archivos utilizados.

## 3. Funciones utilizadas

| Función | Descripción |
|---|---|
| `fopen()` | Abre los archivos de entrada y salida. |
| `fgetc()` | Lee un byte de la imagen BMP. |
| `fputc()` | Escribe un byte en el archivo de salida. |
| `malloc()` | Reserva memoria dinámica para almacenar los canales de color. |
| `free()` | Libera la memoria dinámica utilizada por los arreglos. |
| `fclose()` | Cierra los archivos abiertos. |
| `feof()` | Permite comprobar si se ha alcanzado el final de un archivo. |
| `strcat()` | Concatena cadenas para construir el nombre del archivo de salida. |
| `printf()` | Muestra información del procesamiento en consola. |
| `fprintf()` | Escribe información en el archivo de registro. |

## 4. Implementación

### 4.1 Código fuente

```c

extern void inv_hor_color(char mask[10], char path[80]) {
    FILE *image, *outputImage, *lecturas, *fptr;

    // char PATH_0[120] = "/Users/emmanueltorres/Documents/image_proces_c/c_openmp/img/";

    char add_char[80] = "./img/";
    strcat(add_char, mask);
    strcat(add_char, ".bmp");

    printf("%s\n", add_char);

    image = fopen(path, "rb"); // Original Image
    outputImage = fopen(add_char, "wb");

    // Definition of variables
    int i, j, tam1;
    long ancho, tam, bpp;
    long alto;

    unsigned char r, g, b, pixel; // Pixel
    unsigned char xx[54];

    for (int i = 0; i < 54; i++) {
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
    }

    tam = (long)xx[4] * 65536 + (long)xx[3] * 256 + (long)xx[2];
    bpp = (long)xx[29] * 256 + (long)xx[28];
    ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
    alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];

    tam1 = tam;

    unsigned char* arr_in_b = (unsigned char*)malloc(ancho * alto * sizeof(unsigned char));
    unsigned char* arr_in_g = (unsigned char*)malloc(ancho * alto * sizeof(unsigned char));
    unsigned char* arr_in_r = (unsigned char*)malloc(ancho * alto * sizeof(unsigned char));

    j = 0;

    while (!feof(image)) {
        b = fgetc(image);
        g = fgetc(image);
        r = fgetc(image);

        arr_in_b[j] = b;
        arr_in_g[j] = g;
        arr_in_r[j] = r;

        j++;
    }

    // Escribir píxeles invertidos
    for (int i = 0; i < alto; i++) {
        for (int y = ancho; y > 0; y--) {
            int index = (i * ancho) + y;

            fputc(arr_in_b[index], outputImage);
            fputc(arr_in_g[index], outputImage);
            fputc(arr_in_r[index], outputImage);
        }
    }

    // Escritura en archivo de registro
    FILE *outputLog = fopen("output_log.txt", "a");

    if (outputLog == NULL) {
        fprintf(stderr, "Error: No se pudo crear o abrir el archivo de registro.\n");

        fclose(image);
        fclose(outputImage);

        free(arr_in_b);
        free(arr_in_g);
        free(arr_in_r);

        return;
    }

    printf("inversion de imagen horizontal a colores\n");

    fprintf(outputLog, "Función: inv_img_color_horizontal, con %s\n", path);
    fprintf(outputLog, "Localidades totales leídas: %ld\n", ancho * alto);
    fprintf(outputLog, "Localidades totales escritas: %ld\n", ancho * alto);
    fprintf(outputLog, "-------------------------------------\n");

    fclose(outputLog);

    free(arr_in_b);
    free(arr_in_g);
    free(arr_in_r);

    fclose(image);
    fclose(outputImage);
}
```

### 4.2 Parámetros de entrada

La función recibe dos parámetros:

| Parámetro | Tipo | Descripción |
|---|---|---|
| `mask` | `char[10]` | Nombre que tendrá la imagen procesada, sin incluir la extensión `.bmp`. |
| `path` | `char[80]` | Ruta de acceso de la imagen BMP original que será procesada. |

**Ejemplo de llamada:**

```c
inv_hor_color("imagen_horizontal", "./img/original.bmp");
```

En este ejemplo, la imagen procesada se guarda con el nombre `imagen_horizontal.bmp` dentro de la carpeta `img`.

### 4.3 Salida

La función genera los siguientes archivos:

- **Imagen BMP procesada:** Se guarda dentro de la carpeta `img`, utilizando el nombre indicado mediante el parámetro `mask`.
- **Archivo de registro:** Se genera o actualiza `output_log.txt`, donde se almacena información relacionada con la ejecución de la función.

## 5. Resultados visuales

A continuación, se muestran la imagen original y el resultado obtenido después de aplicar la inversión horizontal.

### Imagen original

<img src="RUTA_DE_LA_IMAGEN_ORIGINAL" width="400">

### Imagen procesada

<img src="RUTA_DE_LA_IMAGEN_PROCESADA" width="400">

## 6. Observaciones

- La transformación se realiza sobre una imagen BMP a color.
- Los canales de color se manejan por separado mediante tres arreglos: azul, verde y rojo.
- La inversión horizontal conserva la organización de las filas y modifica el orden de los píxeles dentro de cada una.
- La función utiliza memoria dinámica para almacenar temporalmente los valores de los píxeles.
- El nombre y la ubicación de la imagen de salida se construyen a partir del parámetro `mask`.
- Se utiliza un archivo de registro para documentar información de la ejecución.
- La implementación considera una cabecera BMP de 54 bytes y requiere revisar el manejo del relleno (*padding*) de las filas para garantizar compatibilidad con imágenes de distintos anchos.

**Consideración:** Para asegurar que la transformación funcione correctamente con diferentes imágenes BMP, es necesario validar la lectura de los píxeles, los límites de los arreglos y el cálculo de los índices durante la inversión.