# P4: AmazonWarehouse

## Descripción  
El objetivo de esta práctica es estimar la posición y orientación (pose) de un robot en un espacio 2D mediante la detección y análisis de marcadores visuales, específicamente AprilTags.
El escenario consiste en una casa donde el robot debe desplazarse de forma aleatoria y tratando de mantenerse localizado en el mapa 2D de la misma durante toda su navegación.

## Detección de Marcadores
Para detectar las etiquetas, utilizaremos la biblioteca pyapriltags, que permite identificarlas de forma automática. Esta herramienta proporciona la identificación de cada etiqueta detectada y las coordenadas de las esquinas en píxeles dentro de la imagen, siguiendo los ejes de referencia de OpenCV.
Además, para facilitar la depuración del código, dibujamos la bounding box de cada etiqueta, asignando un color diferente a cada tramo. Esto nos permite identificar fácilmente cada vértice y comprender mejor la disposición de los ejes.
Con esta información, disponemos de un diccionario que asocia los identificadores de las etiquetas detectadas con sus correspondientes ubicaciones en el mundo de Gazebo.

### Cáculo de Matrices de tranformación 
**odom2bal**
**bal2cam**
**odom2cam**





### Cálculo de posición final



## Navegación  





## Demostraciones



En estos dos casos podemos observar que si que se mantiene mayormente una dirección adecuada para poder navegar, la implementación del motion planner no termina de funcionar de manera perfecta debido a el estilo de robot que usamos y su espacio de estados que no define de por si estas restricciones angulares que si definirían una dinámica ackerman por la imposibilidad de girar sobre si mismo.
