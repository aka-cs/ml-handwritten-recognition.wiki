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

Las capas `Conv1`, `pool1`, `Conv2` y `pool2` son dos redes convolucionales, despues de las cual las capas `reshape`, `dense1` y `dropout` se encargan de redimensionar los datos para que las capas recurrentes (`bidirectional` y `bidirectional_1`) puedan procesar los datos. Luego los datos se pasan a la capa `dense2` que entrega un resultado y por último la capa CTC que se encarga de arreglarlo. Como optimizador para el modelo se usa el algoritmo Adam.

Como métrica para medir el rendimiento del modelo se usa la distancia de edición que consiste en contar la cantidad de operaciones necesarias para convertir una cadena en otra, el desempeño del modelo se mide como la distancia de edición promedio.

El modelo se entrena realizando 50 epochs, usando el conjunto de entrenamiento y de validación, además de la métrica ya mencionada.

Para el reconocimiento de líneas de texto se utiliza el algoritmo DBSCAN para agrupar las palabras y signos en clusters y una vez agrupadas y separadas, estas pasan por el modelo para reconocer palabras.