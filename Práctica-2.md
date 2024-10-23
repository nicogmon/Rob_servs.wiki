# P2: Rescue People
 
## Descripción  
Para la resolución de este ejercicio se nos plantea el problema de búsqueda de personas en un accidente marítimo, mediante un dron de reconocimiento. Para ello deberemos diseñar un sistema que nos permita barrer un área, donde creemos que podemos encontrar a las victimas, mientras realizamos el reconocimiento de personas en busca de las coordenadas aproximadas de las distintas victimas. 


## Localización     
### Transformación de coordenada 
Como primer paso deberemos convertir las coordenadas que se nos proporcionan en formato GPS a formato UTM, correspondientes a la posición inicial y a la posición aproximada de la zona donde se ha visto a las victimas. Una vez obtenidas dichas coordenadas en formato utm las usaremos para conocer las coordenadas de dicha zona en los ejes de gazebo.  
  
**Coordenadas UTM Barco:**  
SFB_UTM_N = 4459162  
SFB_UTM_E = 430492  
  
**Coordenadas UTM Victimas:**  
VIC_UTM_N = 4459132  
VIC_UTM_E = 430532  

Cordenadas Gazebo Victimas = Coordenadas UTM Barco - Coordenadas UTM Victimas = (30, -40)
A partir de estas coordenadas podremos realizar el barrido usando coordenadas en metros y siguiendo los ejes de gazebo.

## Algoritmo Barrido
Para el algoritmo de barrido he decidido realizar una espiral creciente diseñando un método que me permitía obtener un path de puntos de gazebo pasandole como parámetros la celda inicial, el numero de vueltas de espiral y la separación entre dichos trazos de la espiral.  
Ademas utilizo el segundo visualizador para dibujar un mapa, que me mostrara tanto las posiciones del path de espiral como la posición del dron dentro de esa espiral.  

![image](https://github.com/user-attachments/assets/0f7dee7f-cf27-4ee8-aa2b-02af7afdc0a4)


## Navegación
Para la navegación he usado el método de la biblioteca HAL que nos permite comandar al robot directamente posiciones en metros, de esta manera seguiremos los puntos del path, sabiendo que tendremos que dirigirnos al siguiente punto, una vez que la distancia euclidea entre la posición del dron y las coordenadas objetivo sea menor a 1 metro.  
El path se habrá calculado en código secuencial permitiendo así mantener la navegación en el código iterativo sin preocuparnos del calculo de posiciones.
Durante la fase de depuración hice uso del mapa junto con el método paint_pose que se encarga de pintar la posición del robot en el mapa fabricado y así podía observar como se realizaba la espiral y depurar hasta que la ejecución fuera correcta.  

![Screenshot from 2024-10-23 23-46-48](https://github.com/user-attachments/assets/5ea1bb0c-3ff7-422a-b2a8-0bbbed39f047)

Vemos ciertas imperfecciones en la ruta ya que redondeamos las coordenadas de la posición del dron para poder representarlas pero vemos que alcanza los puntos deseados.

### Simulación batería
Para tratar de simular la actuación del robot en un mundo real, decidiremos acabar la ejecución del recorrido del dron cuando hayan pasado 8 minutos de vuelo simulando así la duración estimada de la batería del dron en la realidad asumiendo que necesita cierto porcentaje de batería para regresar a su posición inicial y aterrizar. 

  
## Reconocimiento de personas 
Para el reconocimiento de personas utilizaremos el método proporcionado por opencv cv2.CascadeClassifier() que nos permitirá mediante el uso de un clasificador en cascada entrenado en características específicas de los objetos a detectar, como caras, ojos.  
En este caso usaremos el detector de caras que nos permitirá detectar las personas simuladas en el agua.  
 
Nos encontramos con el problema de que las caras han de estar de forma vertical casi perfecta en la imagen para que el clasificador sea capaz de detectar las caras, para ello como las caras no siempre estarna en dicho angulo perfecto, rotaremos la imagen 10 grados y 35 veces para obtener la imagen rotada en todos las variaciones de 10 grados y pasaremos cada frame girado al clasificador.  

Ademas para evitar la repetición en las caras detectadas multiplicando el numero de victimas nos aseguramos de que la posición estimada de las victimas tenga que distar una separación mínima de la victima mas cercana a la posible nueva victima. Este mecanismo ha sido vital refinarlo bien para poder asegurar encontrar a las 6 victimas sin duplicar la aparición de ninguna victima, ni dejar de reconocer ciertas victimas por su cercanía con otras.
## Demostraciones  
### Espiral 1.5 metros de separación

https://github.com/user-attachments/assets/1613441e-bbe4-4989-87dc-23eaecaf6c2c

### Espiral 1.7 metros de separación  

https://github.com/user-attachments/assets/42274e8b-0fe8-4a1c-91df-6cee63e2e73f

Observamos que se encuentran de manera correcta las 6 caras, para ello he mostrado el frame en el que se reconoce cada cara, siendo este reconocimiento único por ello aunque volvamos a pasar por encima de las mismas caras no cambia dicha imagen, ya que esta solo se actualiza cuando se encuentra una nueva victima.  

En los dos intentos expuestos, podemos observar como una sutil separación de 20cm causa diferencia en el momento en el que se detectan las caras, concluyo que la separación de metro y medio es la mas idónea dada la altura elegida de forma que no sea redundante ni excesivamente distante en rotaciones.  

He realizado también pruebas con valores como 1 metro o 2 metros siendo el primer valor muy redundante y generando un mayor tiempo de barrido por tanto barriendo menor area en  el tiempo de vuelo de 8 minutos limitado por la batería y en el caso de los 2 metros observamos el caso contrario donde no alcanza a detectar algunas caras porque no se visualizan correctamente en las imágenes que conseguimos del dron por una excesiva separación entre los recorridos de la espiral.
