# P4: AmazonWarehouse

## Descripción  
El objetivo de esta práctica es desarrollar un sistema de planificación de rutas y navegación autónoma utilizando **OMPL** (Open Motion Planning Library).  
El escenario consiste en un *warehouse* donde el robot debe desplazarse hacia un punto específico para recoger una estantería y luego regresar al punto de partida transportándola.

## Planificación de la Ruta 
Para la planificación de la ruta utilizaremos el ejemplo que se nos proporciona sobre calculo de ruta con ompl, añadiendo algunos otros parámetros para conseguir una ruta mejor. Para el calculo de la ruta utilizaremos coordenadas en pixeles y tendremos que ajustar las coordenadas a los ejes de referencia de ompl como se explicara mas adelante.

### Parámetros generales de OMPL
Para la planificación se utiliza el espacio de estados **SE(2)**, el cual incorpora posiciones en 2D y orientación (X, Y, yaw). Se define un espacio de trabajo delimitado por las dimensiones del mapa (415 x 279 píxeles).  

**Configuraciones principales:**
- **Validador de Estados:** Implementado a través de `isStateValid`, que evalúa si un estado está libre de colisiones, verificando las posiciones y la orientación del robot dentro del mapa.
- **Validador de Movimiento:** El validador `OrientationMotionValidator` asegura que el robot esté correctamente orientado hacia el objetivo antes de realizar un movimiento.
- **Planificador:** Se utiliza el algoritmo **RRT\*** con un rango de conexión configurado en 10 unidades y un sesgo hacia el objetivo de 0.8.
### Parametros especiales de OMPL
Para afinar el resultado obtenido por nuestro planificado he utilizado las siguientes instrucciones para la definición de algunos parámetros: 
`si.setStateValidityCheckingResolution(0.01)`  
La resolución de validez determina qué tan densamente se evalúan los estados en una conexión para detectar colisiones, lo que nos permite valorar los estados de forma bastante precisa, consiguiendo una navegación precisa.  
`planner = og.RRTstar(si)`     
Para esta tarea cambiamos el planificador por defecto haciendo uso de este planificador que se comporta de una manera mas "inteligente" dirigiendo la búsqueda de una manera mas adecuada.  
`planner.setRange(10)`   
El rango determina el paso máximo que puede dar el planificador al extender el árbol hacia un nuevo nodo. Esto nos permite tener control sobre la precisión de la ruta y controlar dependiendo de las distancia entre el inicio y el objetivo el tamaño que nos parezca oportuno dar entre estados dada dicha distancia. de forma que podamos realizar una navegación precisa pero fluida.   
`planner.setGoalBias(0.8)`
El goal bias indica qué porcentaje de las muestras generadas se dirige directamente hacia el objetivo de esta manera evitamos que el árbol tienda a expandirse por zonas que no se acercan al objetivo y se centre en encontrar una ruta dirigida de la manera mas directa posible hacia el objetivo.  
### `isStateValid`    
Evalúa la validez de un estado basándose en las siguientes reglas:  
- Verifica que el robot esté completamente dentro de áreas válidas del mapa.
- Genera un rectángulo rotado que representa la posición del robot, el cual se valida contra el mapa binarizado.

### Rotación de Estados
Para la comprobación de cada estado calcularemos la posición de las esquinas de nuestro robot en un eje de referencia local así solo necesitando el centro y la longitud y ancho del robot. Una vez sabidas las esquinas aplicaremos la rotación correspondiente al esta y por ultimo aplicaremos las matrices de rotación y traslación correspondientes al paso desde nuestro eje local del robot que consideraríamos como si el robot se encontrara en la posición 0,0 de nuestro eje de coordenadas del mapa, al eje de coordenadas de ompl.
ya obtenido el estado rotado calcularemos todos los pixeles que se encuentran dentro del polígono definido por el estado del robot y observamos si estos colisionan con algún obstáculo.

### `OrientationMotionValidator`
Valida la orientación de los estados respecto a la ruta a seguir:
- Calcula la diferencia angular entre dos estados consecutivos durante la planificación.
- Comprueba que ambos estados sean validos.
- Permite movimientos únicamente si la diferencia respecto al angulo que describe la ruta es menor a cierto umbral, tratando de mantener estados que conserven la orientación relativa a la ruta ya que durante la navegación sera de suma importancia la orientación de los estados  a la hora de transitar entre ellos.



## Navegación  

### Sistema de Referencia  
Para la navegación utilizaremos como sistema de referencia el entregado por gazebo ya que de esta manera podemos trabajar con la posición y orientación del robot obtenida directamente por lo sensores del mismo. Debido a esto deberemos transformar el path entregado por ompl que nos entrega coordenadas en pixeles y en su propio sistema de referencia, a nuestro sistema de referencia de gazebo que no da coordenadas en metros y con una orientación de ejes diferentes.


### Normalización de Ángulos  
Dados los sistemas de referenia de gazebo sera importante mantener los angulos calculados en la ruta en los mismos limites que los conserva nuestra simulacion \([-π, π]\).  
Para ello se utilizan funciones de normalización para garantizar que los ángulos de giro estén dentro del rango \([-π, π]\). 

### Estados de Navegación  
La navegación se organiza en tres estados principales:
1. **TURN:** Rotación hacia el objetivo. Se calcula el angulo de giro relativo desde nuestra posicion al posicion deseada del path.
2. **FWD:** Avance en línea recta hacia el subobjetivo. Se mantiene corrección de angulo con velocidad angular para evitar desviaciones. 
3. **ROTATE:** Ajuste final de orientación al alcanzar el destino.

El proceso de navegación calcula continuamente las posiciones relativas y el ángulo hacia el objetivo utilizando la función `absolute2relative`.

## Demostraciones

### Sin OrientationMotionValidator
[shelve1.webm](https://github.com/user-attachments/assets/683d4300-3406-40ba-a966-96c2a4ab72d0)


[shelve5_col.webm](https://github.com/user-attachments/assets/adafe56d-22a6-4084-8d4c-085e93545784)

Se puede observar que no se mantienen los ángulos relativos a la dirección de los segmentos del path provocando en el segundo vídeo una colisión entre estanterías.



https://github.com/user-attachments/assets/056206af-afa8-4a43-b53b-0096dc05ae82



https://github.com/user-attachments/assets/66c2b93c-da96-4ffb-a175-04aa3004bab0

En estos dos casos podemos observar que si que se mantiene mayormente una dirección adecuada para poder navegar, la implementación del motion planner no termina de funcionar de manera perfecta debido a el estilo de robot que usamos y su espacio de estados que no define de por si estas restricciones angulares que si definirían una dinámica ackerman por la imposibilidad de girar sobre si mismo.
