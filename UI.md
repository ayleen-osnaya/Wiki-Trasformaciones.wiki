
# Interfaz gráfica — BMP Parallel Studio

## 1. Introducción

La interfaz gráfica del proyecto BMP Parallel Studio fue desarrollada utilizando Python y la biblioteca PySide6. Su propósito es facilitar la selección de imágenes, configuración de transformaciones y ejecución del procesamiento paralelo mediante una interfaz visual.

La aplicación permite cargar hasta diez imágenes en formato BMP, seleccionar las transformaciones que se desean aplicar, configurar los parámetros de desenfoque y visualizar los resultados obtenidos.

La interfaz funciona como un medio de comunicación entre el usuario y el programa de procesamiento implementado en C (`transformadas.c`).



## 2. Diseño de la interfaz

La ventana principal se encuentra organizada en dos secciones principales:

- **Sección izquierda:** destinada a la carga, visualización y administración de imágenes, así como al registro de ejecución y presentación de resultados.
- **Sección derecha:** destinada a la selección y configuración de las transformaciones, además de los controles de ejecución.

### 2.1 Vista general

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/interfaz1.png" width="400">
</p>



## 3. Componentes de la interfaz

### 3.1 Sección de imágenes

Permite agregar y administrar las imágenes que serán procesadas.

**Elementos:**

- Lista visual de imágenes cargadas.
- Botón "Agregar BMP".
- Botón "Limpiar".
- Contador de imágenes seleccionadas.

**Características:**

- Permite cargar imágenes mediante el explorador de archivos.
- Permite arrastrar y soltar archivos BMP.
- Establece un límite máximo de diez imágenes.
- Verifica que los archivos sean BMP de 24 bits sin compresión.
- Muestra una miniatura y las dimensiones de cada imagen.



### 3.2 Selección de transformaciones

Permite seleccionar las operaciones que se aplicarán a las imágenes.

Las transformaciones disponibles son:

| Código | Transformación |
|---|---|
| ivg | Inversión vertical en escala de grises |
| ivc | Inversión vertical a color |
| ihg | Inversión horizontal en escala de grises |
| ihc | Inversión horizontal a color |
| bg | Desenfoque en escala de grises |
| bc | Desenfoque a color |
| ex | Bordes en X |
| ey | Bordes en Y |

También se incluye una opción para seleccionar todas las transformaciones simultáneamente.

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/prueba_ui.png" width="400">
</p>

### 3.3 Configuración de kernels

La interfaz permite establecer el tamaño del kernel utilizado en los efectos de desenfoque.

Se incluyen dos parámetros independientes:

- Kernel en escala de grises.
- Kernel a color.

Los valores se configuran mediante controles numéricos, con un rango de 1 a 99 y un incremento de 2 unidades.

<p align="center">
  <img src="https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/wiki_imagenes/prueba_gris_ui.png" width="400">
</p>

### 3.4 Controles de procesamiento

La aplicación incorpora los siguientes controles:

| Elemento | Función |
|---|---|
| Procesar | Inicia la ejecución del procesamiento. |
| Cancelar | Interrumpe el proceso en ejecución. |
| Barra de progreso | Muestra el avance del procesamiento de imágenes. |


### 3.5 Visualización de resultados

La pestaña "Resultados" permite consultar las imágenes generadas después del procesamiento.

Incluye:

- Resumen de la ejecución.
- Selector de imagen procesada.
- Galería de imágenes originales y transformadas.
- Botón para abrir la carpeta de resultados.

Las imágenes se presentan mediante miniaturas y pueden abrirse individualmente desde la interfaz.



## 4. Funcionamiento general

El funcionamiento de la interfaz se divide en las siguientes etapas:

1. **Carga de imágenes:** el usuario selecciona o arrastra los archivos BMP que desea procesar.
2. **Validación:** se verifica el formato de las imágenes y el límite máximo permitido.
3. **Selección de transformaciones:** el usuario selecciona las operaciones que desea ejecutar.
4. **Configuración:** se establecen los tamaños de los kernels de desenfoque.
5. **Preparación:** las imágenes seleccionadas se copian temporalmente a la carpeta de entrada del programa en C.
6. **Ejecución:** la interfaz inicia el programa `transformadas` mediante un proceso externo.
7. **Seguimiento:** se reciben los mensajes de ejecución y se actualiza la barra de progreso.
8. **Resultados:** se recuperan y muestran las imágenes generadas.
9. **Restauración:** se restauran los archivos que se encontraban originalmente en la carpeta de imágenes.

## 5. Comunicación entre Python y C

La interfaz gráfica fue desarrollada en Python, mientras que las transformaciones de imágenes se ejecutan mediante un programa implementado en C.

La comunicación se realiza mediante la ejecución de un proceso externo utilizando `QProcess` de PySide6.

### 5.1 Preparación del programa

Antes de iniciar el procesamiento, la aplicación verifica si existe el ejecutable `transformadas`.

En caso de que no exista, marca error.

### 5.2 Ejecución del procesamiento

Se inicia el ejecutable y se envían los parámetros correspondientes:

- Tamaño del kernel en escala de grises.
- Tamaño del kernel a color.
- Transformaciones seleccionadas.

### 5.3 Recepción de información

La interfaz recibe los mensajes generados por el programa en C y los presenta en la pestaña de registro.

### 5.4 Obtención de resultados

Una vez finalizado el proceso, Python consulta la carpeta de resultados y carga las imágenes generadas para mostrarlas en la galería.



## 6. Funciones principales de la interfaz

| Función | Responsabilidad |
|---|---|
| `bmp_size()` | Obtiene las dimensiones y verifica características del archivo BMP. |
| `add_files()` | Agrega y valida las imágenes seleccionadas. |
| `pick()` | Abre el explorador de archivos para seleccionar imágenes. |
| `clear()` | Limpia la lista de imágenes cargadas. |
| `stage()` | Prepara las imágenes para el procesamiento. |
| `unstage()` | Restaura los archivos originales de la carpeta de entrada. |
| `ensure_exe()` | Verifica y compila el ejecutable cuando es necesario. |
| `start()` | Inicia el procesamiento de imágenes. |
| `read()` | Recibe los mensajes generados por el programa. |
| `poll()` | Actualiza la barra de progreso. |
| `done()` | Gestiona la finalización del procesamiento. |
| `show_result()` | Muestra las imágenes procesadas en la galería. |

## 8. Evidencias de funcionamiento

https://github.com/ayleen-osnaya/Wiki-Trasformaciones/blob/main/video_demostrativo.mp4

## 9. Código



