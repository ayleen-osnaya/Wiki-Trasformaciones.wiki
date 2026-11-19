# Desenfoque de imagen mediante filtro promedio

## 1. Descripción general

La función `blur_color` aplica un efecto de desenfoque (*blur*) a una imagen BMP mediante un filtro de promedio. Este procedimiento suaviza la imagen al sustituir el valor de cada píxel por el promedio de los valores de los píxeles vecinos.

La transformación se realiza en dos etapas: primero se aplica un promedio horizontal y posteriormente uno vertical. Este procedimiento permite obtener un desenfoque separable, reduciendo la cantidad de operaciones necesarias en comparación con aplicar un filtro bidimensional directamente.

La función permite establecer el tamaño del kernel mediante el parámetro `kernel_size`, lo que determina cuántos píxeles vecinos se consideran para calcular cada promedio.

## 2. Proceso de funcionamiento

1. **Recepción de parámetros:** La función recibe la ruta de la imagen original (`input_path`), el nombre del archivo de salida (`name_output`) y el tamaño del kernel (`kernel_size`).
2. **Construcción de la ruta de salida:** Se genera la ruta del archivo BMP dentro de la carpeta `img`, agregando el nombre indicado y la extensión `.bmp`.
3. **Apertura de archivos:** Se abre la imagen original en modo lectura binaria y se crea el archivo de salida. Se verifica que ambos archivos se hayan abierto correctamente.
4. **Lectura de la cabecera:** Se leen los primeros 54 bytes de la imagen BMP y se copian al archivo de salida.
5. **Obtención de dimensiones:** Se extraen el ancho y el alto de la imagen a partir de la cabecera BMP.
6. **Cálculo del padding:** Se calcula el relleno necesario de cada fila para cumplir con la alineación de 4 bytes requerida por el formato BMP.
7. **Reserva de memoria:** Se crean tres arreglos dinámicos de filas:
   - `input_rows`: almacena los píxeles originales.
   - `temp_rows`: almacena los resultados del desenfoque horizontal.
   - `output_rows`: almacena los resultados del desenfoque vertical.
8. **Lectura de píxeles:** Se leen las filas completas de la imagen, incluyendo los bytes de padding.
9. **Cálculo del kernel:** Se obtiene la mitad del tamaño del kernel mediante `kernel_size / 2`. Este valor determina el rango de vecinos que se consideran alrededor de cada píxel.
10. **Desenfoque horizontal:** Se recorren las filas y columnas de la imagen. Para cada píxel se calcula el promedio de los canales azul, verde y rojo de sus vecinos horizontales válidos. Los resultados se almacenan en `temp_rows`.
11. **Desenfoque vertical:** Se utilizan los valores obtenidos en la etapa anterior para calcular el promedio de los píxeles vecinos en dirección vertical. Los resultados se almacenan en `output_rows`.
12. **Conservación del padding:** Los bytes de relleno de cada fila se copian sin modificarse.
13. **Escritura de la imagen:** Se escriben las filas procesadas en el archivo BMP de salida.
14. **Registro del procesamiento:** Se agrega información al archivo `output_log.txt`, incluyendo la función ejecutada, la ruta de entrada y el número de localidades leídas y escritas.
15. **Liberación de recursos:** Se libera la memoria dinámica utilizada y se cierran los archivos abiertos.

## 3. Funciones utilizadas

| Función | Descripción |
|---|---|
| `fopen()` | Abre los archivos de entrada, salida y registro. |
| `fread()` | Lee la cabecera y los datos de cada fila de la imagen. |
| `fwrite()` | Escribe la cabecera y los datos procesados en el archivo de salida. |
| `malloc()` | Reserva memoria dinámica para almacenar las filas de la imagen. |
| `free()` | Libera la memoria dinámica utilizada. |
| `fclose()` | Cierra los archivos abiertos. |
| `strcat()` | Concatena cadenas para construir la ruta del archivo de salida. |
| `printf()` | Muestra información del procesamiento en consola. |
| `fprintf()` | Escribe información en el archivo de registro. |

## 4. Implementación

### 4.1 Código fuente

```c
extern void desenfoque(const char* input_path, const char* name_output, int kernel_size) {
    // Código de la función
}
```

### 4.2 Parámetros de entrada

La función recibe tres parámetros:

| Parámetro | Tipo | Descripción |
|---|---|---|
| `input_path` | `const char*` | Ruta de acceso de la imagen BMP original. |
| `name_output` | `const char*` | Nombre que tendrá la imagen procesada, sin incluir la extensión `.bmp`. |
| `kernel_size` | `int` | Tamaño del kernel utilizado para calcular el promedio de los píxeles vecinos. |

**Ejemplo de llamada:**

```c
blur_color("./img/original.bmp", "imagen_desenfocada", 5);
```

En este ejemplo, se utiliza un kernel de tamaño 5 y la imagen procesada se guarda como `imagen_desenfocada.bmp` dentro de la carpeta `img`.

### 4.3 Salida

La función genera los siguientes archivos:

- **Imagen desenfocada:** Se guarda dentro de la carpeta `img`, utilizando el nombre indicado mediante `name_output` y la extensión `.bmp`.
- **Archivo de registro:** Se genera o actualiza `output_log.txt`, donde se almacena información sobre la ejecución de la función, incluyendo la ruta de entrada y el número de localidades leídas y escritas.

## 5. Resultados visuales


### Imagen original

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/original_blur.bmp" width="400">
</p>


### Imagen procesada


<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/blur.bmp" width="400">
</p>
