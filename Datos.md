Se hace uso del dataset [IAM](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database) que contiene imágenes en formato PNG de textos escritos a mano con el propósito de ser usado para entrenar y probar el rendimiento de reconocedores de texto. Todos los textos en el dataset se construyeron utilizando el corpus LOB.

El dataset lo dividimos con una proporción 90:5:5, tomando el 90% de los datos para entrenamiento, el 5% para validación y el resto de prueba.

El dataset posee un archivo `words.txt` en el que las líneas con # son metadatos, que podemos ignorar, el resto de las líneas nos brindan información sobre cada imagen y sigue el siguiente formato:

```text
# format: a01-000u-00-00 ok 154 1 408 768 27 51 AT A
#
#     a01-000u-00-00  -> word id for line 00 in form a01-000u
#     ok              -> result of word segmentation
#                            ok: word was correctly
#                            er: segmentation of word can be bad
#
#     154             -> graylevel to binarize the line containing this word
#     1               -> number of components for this word
#     408 768 27 51   -> bounding box around this word in x,y,w,h format
#     AT              -> the grammatical tag for this word, see the
#                        file tagset.txt for an explanation
#     A               -> the transcription for this word
```

Luego es necesario procesar los datos antes de pasarlos al modelo, primero se buscan todas las lineas válidas de `words.txt`, luego estas se dividen en los conjuntos de entrenamiento, validación y prueba, y de cada uno de estas se obtiene la dirección a cada una de las imágenes y las etiquetas asociadas.

A continuación se procesan todas las etiquetas, para quedarnos solo con la palabra asociada a cada imagen, y descartar el resto de los metadatos, luego se usa el test de entrenamiento para extraer todos los símbolos del vocabulario presentes en el mismo y se busca la mayor longitud de una palabra. Luego se crea biyección para cada símbolo con un entero.

Luego es necesario que todas las imágenes tengan las mismas dimensiones, pero de una forma tal que se mantengan las proporciones en la imagen y que el contenido de las mismas no se afecte, para esto se realiza una distorsión de la imagen manteniendo las proporciones y para el espacio restante se introduce un padding en la imagen.

Luego todos estos datos preprocesados pasan a ser los datasets que usará el modelo.
````