
## 1. Descripción general

La transformación de inversión horizontal a color consiste en girar una imagen BMP sobre su eje vertical, intercambiando la posición de los píxeles de izquierda a derecha, sin modificar su información de color.

El propósito de esta operación es obtener una imagen reflejada horizontalmente, conservando sus dimensiones originales y los valores RGB de cada píxel.


## 2. Proceso de funcionamiento

1. Se abre la imagen original en modo binario y se crea un archivo BMP donde se almacenará el resultado.

2. Leer y copiar los primeros 54 bytes correspondientes a la cabecera BMP, para obtener las dimensiones de la imagen. Se calcula el padding necesario para mantener la alineación de las filas.

3. Reservar memoria dinámica para almacenar los tres canales de color.

4. Los datos de color de cada píxel se almacenan temporalmente en tres arreglos independientes correspondientes a los canales azul, verde y rojo.

5. Una vez almacenada la información, se recorre la imagen y se calcula la nueva posición de cada píxel mediante la inversión de su coordenada horizontal. 

6. Escribir los componentes B, G y R en el archivo de salida utilizando el índice calculado.

7. Agregar el padding correspondiente al finalizar cada fila.

8. Liberar la memoria dinámica utilizada.

9. Cerrar los archivos.

## 3. Funciones utilizadas


| Función | Descripción | Parámetros |
| :--- | :--- | :--- |
| `fopen()` | Abre los archivos BMP en modo binario. | Nombre del archivo y modo de apertura. |
| `fgetc()` | Lee un byte del archivo original. | Puntero al archivo. |
| `fputc()` | Escribe un byte en el archivo de salida. | Byte y puntero al archivo. |
| `malloc()` | Reserva memoria dinámica para almacenar los canales de color. | Cantidad de bytes a reservar. |
| `free()` | Libera la memoria dinámica reservada. | Puntero a la memoria. |
| `fclose()` | Cierra los archivos utilizados. | Puntero al archivo. |
| `feof()` | Comprueba si se alcanzó el final del archivo. | Puntero al archivo. |


## 5. Implementación

### 5.1 Código fuente

```c
// inversion horizontal a color
extern void inv_hor_color(char nombre_imagen[80]) {
    FILE *image = fopen(nombre_imagen, "rb");
    FILE *outputImage = fopen("imagen_horizontal_color.bmp", "wb");

    if (image == NULL || outputImage == NULL) {
        printf("Error al abrir los archivos.\n");
        return;
    }

    long ancho, alto;
    unsigned char r, g, b;
    unsigned char xx[54];

    for (int i = 0; i < 54; i++) {
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);
    }

    ancho = *(int*)&xx[18];
    alto  = *(int*)&xx[22];
    if (alto < 0) alto = -alto;

    int padding = (4 - (ancho * 3) % 4) % 4;

    unsigned char* arr_in_b = (unsigned char*)malloc(ancho * alto * sizeof(unsigned char));
    unsigned char* arr_in_g = (unsigned char*)malloc(ancho * alto * sizeof(unsigned char));
    unsigned char* arr_in_r = (unsigned char*)malloc(ancho * alto * sizeof(unsigned char));

    int j = 0;
    while (!feof(image) && j < (ancho * alto)) {
        b = fgetc(image);
        g = fgetc(image);
        r = fgetc(image);

        arr_in_b[j] = b;
        arr_in_g[j] = g;
        arr_in_r[j] = r;

        if ((j + 1) % ancho == 0) {
            for (int p = 0; p < padding; p++) fgetc(image);
        }
        j++;
    }

    for (int i = 0; i < ancho * alto; i++) {
        int fila = i / ancho;
        int col = i % ancho;
        int idx = fila * ancho + (ancho - 1 - col);

        fputc(arr_in_b[idx], outputImage);
        fputc(arr_in_g[idx], outputImage);
        fputc(arr_in_r[idx], outputImage);

        if ((i + 1) % ancho == 0) {
            for (int p = 0; p < padding; p++) fputc(0, outputImage);
        }
    }

    free(arr_in_b); 
    free(arr_in_g); 
    free(arr_in_r);
    fclose(image); 
    fclose(outputImage);
}
```

### 5.2 Parámetros de entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `nombre_imagen` | char[80] | ruta de la imagen BMP |


### 5.3 Salida

La función genera un archivo llamado `imagen_horizontal_color.bmp`, que contiene la imagen original reflejada horizontalmente.

El archivo conserva las dimensiones de la imagen original y los valores de color de cada píxel. Únicamente cambia la posición horizontal de los píxeles.


## 6. Resultados visuales

### Imagen original

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki-imagenes/original_hc.bmp" width="400">
</p>


### Imagen procesada


<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki-imagenes/hor_color.bmp" width="400">
</p>



## 7. Observaciones

[Describir el comportamiento de la transformación, resultados relevantes y posibles limitaciones.]

