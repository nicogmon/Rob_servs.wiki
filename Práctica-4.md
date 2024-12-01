# P4: AmazonWarehouse

## Descripción  
El objetivo de esta práctica es desarrollar un sistema de planificación de rutas y navegación autónoma utilizando **OMPL** (Open Motion Planning Library).  
El escenario consiste en un *warehouse* donde el robot debe desplazarse hacia un punto específico para recoger una estantería y luego regresar al punto de partida transportándola.

## Planificación de la Ruta 
Para la planificación de la ruta utilizaremos el ejemplo que se nos proporciona sobre calculo de ruta con ompl, añadiendo algunos otros parámetros para conseguir una ruta mejor. Para el calculo de la ruta utilizaremos coordenadas en pixeles y tendremos que ajustar las coordenadas a los ejes de referencia de ompl como se explicara mas adelante.

### Parámetros Especiales de OMPL
Para la planificación se utiliza el espacio de estados **SE(2)**, el cual incorpora posiciones en 2D y orientación (X, Y, yaw). Se define un espacio de trabajo delimitado por las dimensiones del mapa (415 x 279 píxeles).  

**Configuraciones principales:**
- **Validador de Estados:** Implementado a través de `isStateValid`, que evalúa si un estado está libre de colisiones, verificando las posiciones y la orientación del robot dentro del mapa.
- **Validador de Movimiento:** El validador `OrientationMotionValidator` asegura que el robot esté correctamente orientado hacia el objetivo antes de realizar un movimiento.
- **Planificador:** Se utiliza el algoritmo **RRT\*** con un rango de conexión configurado en 10 unidades y un sesgo hacia el objetivo de 0.8.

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
1. **TURN:** Rotación hacia el objetivo.
2. **FWD:** Avance en línea recta hacia el subobjetivo. Se mantiene corrección de angulo con velocidad angular para evitar desviaciones. 
3. **ROTATE:** Ajuste final de orientación al alcanzar el destino.

El proceso de navegación calcula continuamente las posiciones relativas y el ángulo hacia el objetivo utilizando la función `absolute2relative`.

---

## Código Destacado  

### Planificación
Se define la planificación de la ruta con la función `plan`, que:
1. Configura el espacio de estados y la validez de movimientos.
2. Define el estado inicial y el objetivo en términos de posición y orientación.
3. Utiliza **RRT\*** para buscar un camino óptimo.
4. Genera una representación visual del camino encontrado en el mapa.

### Transformaciones de Coordenadas
Funciones clave:
- `coord_transform`: Convierte coordenadas de Gazebo a mapa.
- `inv_coord_transform`: Convierte coordenadas de mapa a Gazebo.

### Validación de Estados
La función `isStateValid` genera un rectángulo rotado alrededor del robot y valida que todos los píxeles sean transitables. Esto se realiza con operaciones de máscara en el mapa binarizado.

### Erosión del Mapa
La función `map_erode` utiliza operaciones morfológicas para engrosar las paredes y mejorar la detección de colisiones.

---

## Detalles Adicionales  
- El mapa utilizado tiene dimensiones de 415 x 279 píxeles y se obtiene mediante `GUI.getMap`.  
- Las coordenadas de las estanterías están predefinidas en un sistema de referencia global y se transforman para integrarse en la planificación.  
- La navegación utiliza un enfoque secuencial basado en subobjetivos generados por el planificador.

**Estado Final:** El robot debe ser capaz de completar la tarea de recoger y devolver una estantería de manera eficiente y segura.
