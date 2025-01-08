# P5: Marker visual localization

## Descripción  
El objetivo de esta práctica es estimar la posición y orientación (pose) de un robot en un espacio 2D mediante la detección y análisis de marcadores visuales, específicamente AprilTags.
El escenario consiste en una casa donde el robot debe desplazarse de forma aleatoria y tratando de mantenerse localizado en el mapa 2D de la misma durante toda su navegación.

## Detección de Marcadores
Para detectar las etiquetas, utilizaremos la biblioteca pyapriltags, que permite identificarlas de forma automática. Esta herramienta proporciona la identificación de cada etiqueta detectada y las coordenadas de las esquinas en píxeles dentro de la imagen, siguiendo los ejes de referencia de OpenCV.
Además, para facilitar la depuración del código, dibujamos la bounding box de cada etiqueta, asignando un color diferente a cada tramo. Esto nos permite identificar fácilmente cada vértice y comprender mejor la disposición de los ejes.
Con esta información, disponemos de un diccionario que asocia los identificadores de las etiquetas detectadas con sus correspondientes ubicaciones en el mundo de Gazebo.

### Cáculo de Matrices de tranformación 
**odom2bal**   
En primer lugar, debemos calcular la matriz de transformación que relaciona el sistema de coordenadas de **Gazebo** con la posición de las diferentes balizas.

Para ello, la matriz de transformación estará compuesta por:  
- Una matriz de rotación \(3 X 3\) sobre el eje Z, que utiliza el ángulo de rotación de la baliza con respecto al sistema de coordenadas de **Gazebo**.  
- Un vector de traslación \(3 X 1\), que indica las coordenadas \(x\), \(y\) y \(z\) de la baliza. En este caso, \(z\) corresponde a la altura, que sabemos es siempre 0.8.


**bal2cam**

Para el cálculo de esta matriz, utilizaremos el método `solvePnP` de **OpenCV** con el flag `cv2.SOLVEPNP_IPPE_SQUARE`, diseñado específicamente para este caso de uso con etiquetas.  

### Definición de los conjuntos de puntos
1. **Puntos en el sistema de referencia de la etiqueta:**  
   Las esquinas de la etiqueta se definen en su propio sistema de coordenadas, medido en metros.  
   - Eje X positivo: hacia la derecha.  
   - Eje Y positivo: hacia arriba.  
   - Eje Z positivo: saliendo del plano.  

   Las posiciones de las esquinas se especifican de la siguiente manera, según **OpenCV**:          
  
[-tag_width / 2.0, tag_height / 2.0, 0],  
[tag_width / 2.0, tag_height / 2.0, 0],  
[tag_width / 2.0, -tag_height / 2.0, 0],  
[-tag_width / 2.0, -tag_height / 2.0, 0].     
   

2. **Puntos detectados en la imagen:**  
Introducimos los puntos entregados por el sistema de detección de etiquetas, medidos en píxeles según el sistema de coordenadas de **OpenCV**.

### Resultados del método `solvePnP`
Este método devuelve:  
- Un **vector de rotación**, que convertiremos en una matriz \(3 X 3\) para usarla como se describe en el apartado anterior.  
- Un **vector de traslación**, que no requiere transformación adicional, únicamente debemos colocarlo en la posición correspondiente dentro de nuestra matriz de transformación.

### Operaciones adicionales
Una vez formada la matriz de transformación, realizaremos dos operaciones más:

1. **Transformación a los ejes globales:**  
Multiplicamos la matriz obtenida por una matriz de transformación que relaciona los ejes de **OpenCV** con los ejes globales. Esta transformación solo considera la diferencia en la orientación entre ambos sistemas, ya que en este paso no estamos trabajando con la posición de la baliza.

2. **Cálculo de la inversa:**  
Calculamos la inversa de la matriz obtenida. Esto se debe a que la matriz inicial relaciona la transformación de la cámara a la baliza (*cam2bal*), pero necesitamos la transformación de la baliza a la cámara (*bal2cam*), que será utilizada en el siguiente apartado.


**odom2cam**  
Acabamos ya con la última matriz que nos relacionará el eje de gazebo con el eje de nuestro robot para ello solo deberemos multiplicar las dos matrices anteriormente calculadas de la siguiente manera:  
**odom2bal x bal2cam = odom2cam**
Con esto ya tendremos la transformada final que nos servirás para poder sacar la posición del robot.

### Cálculo de posición final
Para el calculo de la posición simplemente tendremos que extraer el vector de traslación y quedarnos con las dos primeras coordenadas x e y que serán nuestra localización en los ejes de gazebo y la que representaremos en el mapa.
Por otra parte deberemos calcular la rotación yaw del robot para estar completamente localizados. Para esto realizaremos los siguientes calculos:  
``` python
pitch = math.atan2(
            -odom2cam[2][0], math.sqrt(odom2cam[0][0] * odom2cam[0][0] + odom2cam[1][0] * odom2cam[1][0])
        )
yaw = math.atan2(odom2cam[1][0] / math.cos(pitch), odom2cam[0][0] / math.cos(pitch)) + math.pi/2
```


## Navegación  
Para la navegación dado que no era el objetivo de la practica he implementado una navegación completamente aleatoria que cada 3 segundos asigna unas velocidades lineales y angulares aleatorias entre unos limites definidos para evitar movimientos muy bruscos. Ademas en caso de no encontrar ninguna etiqueta el robot se para y gira sobre si mismo hasta volver a tener una detección de etiqueta y poder localizarse.


## Demostraciones
[Screencast from 2024-12-27 15-09-45.webm](https://github.com/user-attachments/assets/12045d7f-ad73-4e66-82fb-4c74b2aa9772)

[Screencast from 2024-12-27 15-11-26.webm](https://github.com/user-attachments/assets/b3cedc7e-5421-4f15-836c-2b8419e0e1c8)

[Screencast from 2024-12-29 20-45-39.webm](https://github.com/user-attachments/assets/56a240ca-e15c-4153-ab1a-1130ef5ace6c)



