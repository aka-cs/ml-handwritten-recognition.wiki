Para el reconocimiento de una palabra se hace uso de una red neuronal con la siguiente estructura:

| Capa(tipo) | Salida, Dimensiones | \# de parámetros | Conecteda a |
| --- | --- | --- | --- |
| image (InputLayer) | [(None, 128, 32, 1)] | 0  |
| Conv1 (Conv2D) | (None, 128, 32, 32) | 320 | image[0][0]|
| pool1 (MaxPooling2D) | (None, 64, 16, 32) | 0 |Conv1[0][0]|
| Conv2 (Conv2D) | (None, 64, 16, 64) | 18496 | pool1[0][0]|
| pool2 (MaxPooling2D) | (None, 32, 8, 64) | 0 | Conv2[0][0]|
| reshape (Reshape) | (None, 32, 512)| 0 |pool2[0][0]|
| dense1 (Dense) | (None, 32, 64) | 32832 |reshape[0][0]|
| dropout (Dropout) | (None, 32, 64) | 0 | dense1[0][0]|
| bidirectional (Bidirectional) | (None, 32, 256) | 197632 | dropout[0][0]|
| bidirectional_1 (Bidirectional) | (None, 32, 128) | 164352 | bidirectional[0][0]|
| label (InputLayer) | [(None, None)] |  0 ||
| dense2 (Dense) | (None, 32, 81) | 10449 | bidirectional_1[0][0]|
| ctc_loss (CTCLayer) | (None, 32, 81) | 0 | label[0][0], dense2[0][0]|

1. `image`: Capa de entrada, se reciben las imágenes de dimensión 128x32 en escala de grises normalizados a float.

2. `Conv1`: Capa convolucional aprende 32 features estadísticos de cada pixel, por lo que incrementamos dimensiones.

3. `pool1`: Elimina redundancias detectadas entre los píxeles y sus características por lo que reducimos en dimensión.

4. `Conv2`: Equivalente a `Conv1`.

5. `pool2`: Equivalente a `pool1`.

6. `reshape`: Expresa los datos de una manera más conveniente eliminando una dimensión.

7. `dense1`: Se reducen la entrada sin pérdida de información.

8. `dropout`: Descarta neuronas aleatoriamente para evitar overfitting.

9. `bidirectional`: Aprende relaciones de orden en la entrada.

10. `bidirectional_1`: Equivalente a `bidirectional`.

11. `label`: Capa de entrada para las etiquetas asociadas a las imágenes.

12. `dense2`: Equivalente a `dense1`.

13. `ctc_loss`: Aprende a separar caracteres.

Una vez terminado el procesamiento por parte de la red neuronal, es necesario pasar los resultados de la capa CTC a otra función que devuelve la palabra que el algoritmo interpreta a partir de la imagen.

Como métrica para medir el rendimiento del modelo se usa la distancia de edición que consiste en contar la cantidad de operaciones necesarias para convertir una cadena en otra, el desempeño del modelo se mide como la distancia de edición promedio.

El modelo se entrena realizando 50 epochs, usando el conjunto de entrenamiento y de validación, además de la métrica ya mencionada.

Para el reconocimiento de líneas de texto se toman los pixeles que no son blancos y se aplica el algoritmo DBSCAN para agrupar las palabras y signos en clusters, con esto se busca lograr la entrada deseada para la red neuronal, y se devuelve como resultado la concatenación de las predicciones realizadas por la misma.
