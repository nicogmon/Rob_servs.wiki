# P3: Autoparking

## Descripción  
Para la resolución de este ejercicio se nos plantea diseñar un sistema de aparcamiento automatico que sea capaz de circular por una calle dada, reconocer posibles huecos donde aparcar y realizar la maniobra de aparcamiento sin chocar con ningun otro coche ni salirse de la carretera.

## Detección de dirección de la calle
Para la hallar la dirección que sigue la calle y los coches aparcado, utilizo los 3 láseres y el método np.linalg.svd() de la biblioteca numpy , este método nos dará la dirección de la recta de regresión de los puntos obtenidos de unas medidas de láser, en mi caso he realizado ese método con las medidas obtenidas por los láseres de forma separadas y he utilizado el segundo valor que devuelve la función y que nos indica la varianza que tienen los puntos usados para definir la recta comentada anteriormente basándome en este valor decido cual de las 3 es mas fiable para escoger cual sera la dirección de la calle. La dirección obtenida se obtiene usando el láser como referencia sobre el eje que se especifica en la función de parseado del láser por lo que tendremos que ajustar el angulo obtenido de la función al eje de gazebo aplicando la rotación correspondiente al eje del láser respeto al eje del coche y a su vez la rotación del eje del coche al eje de gazebo que la obtenemos con valor de yaw.

## Orientación
En este caso yo he decidido dividir la navegación en dos subfases separadas. En la primera fase, tratamos de acercar el coche a una distancia conveniente para el posterior aparcamiento. En la segunda fase, nos orientamos según el angulo en el que se desarrolla la calle, que habremos calculado previamente.

### Aproximación  
Para la fase de aproximación cogeremos las distancias obtenidas por los tres láseres y nos quedaremos con la mínima distancia que se registre . Utilizaremos esta distancia mínima con un controlador P al que le proporcionamos la distancia mínima obtenida y la distancia a la que deseamos ubicarnos de los coches de forma que nos devuelve un valor de giro que con la función HAL.setW() nos servirá para orientar las ruedas en la dirección a la que deseamos aproximarnos y avanzaremos a una velocidad constante de 1 m/s. Una vez alcanzamos la distancia deseada a los obstáculos pasaremos a la siguiente fase, el alineamiento.

### Alineamiento
Una vez estamos lo suficientemente bien ubicados en la calle en cuanto a distancia tendremos que orientar el coche en la dirección de la calle previamente calculada, para ello volveremos a usar un controlador P, en este caso con el angulo en el que se encuentra el coche que nos da el método HAL.getPose3D().yaw, así sabiendo la orientación del coche y la orientación que deseamos sobre el mismo eje de coordenadas.
Esta orientación se seguirá realizando mientras se avanza a una velocidad constante de 1 m/s hasta que se inicie la maniobra de aparcamiento.


## Detección de hueco  
### Método básico(no utilizada) 
Para la detección de hueco he utilizado también los 3 láseres, de forma que cogiendo el valor central del lateral y los extremos de los láseres delanteros y trasero correspondientes al lado equivalente al lateral. Comprobamos que dichas medidas sean todas superiores a 7 metros indicándonos que a priori no tenemos nada en todo el ancho de medidas de forma horizontal.  
Decidí utilizar dichos láseres ya que otros láseres al no ser horizontales con el coche podrían dar detecciones que engañaran al sistema. Así mismo, para evitar que un obstáculo, de un tamaño menor a la distancia entre el láser central y el extremo de uno de los láseres, pudiera interferir, también compruebo los láseres diagonales, en los ángulos de 45 y 135 grados del láser lateral. De esta forma podemos estar seguros completamente de la existencia del hueco.  
Una vez seguros del hueco seguimos avanzando en la dirección deseada, hasta que el coche alcance la posición, en la cual, el láser extremo trasero nos de una medida mas cercana, que la establecida como hueco, de tal forma que consideramos que el coche ya se encuentra bien posicionado alineado con el coche a su derecha. Una vez alcanzada dicha posición iniciaremos la fase de aparcamiento.    
![image](https://github.com/user-attachments/assets/9ff5815d-7d17-4ad0-b6ef-20b2d2363a86)  
En la imagen podemos observar que todas las medidas anteriormente descritas darán valores muy altos o infinitos cuando nos encontramos situados en las proximidades del hueco.  

### Detección por área rectangular  
Mejoramos la detección de hueco estableciendo unos limites relativos a nuestro coche, conformando un rectángulo de area ligeramente superior al área del coche, y teniendo en cuenta nuestra separación respecto a los coches, para poder ubicar de forma correcta el área rectangular, en la posición que ocupara el coche una vez aparcado. Definiendo este área relativa podemos asegurarnos de que no hay ningún obstáculo, utilizando las coordenadas de los puntos detectados por nuestros láseres expresados en el marco de coordenadas relativas de nuestro coche. De tal forma que aunque tuviéramos un objeto de pequeño tamaño sabemos de una manera robusta y confiable que seria detectado y concluiríamos que no existe un hueco adecuado en dicha localización.


## Aparcamiento
Para la maniobra de aparcamiento descomponemos el movimiento en dos fases, formados por dos giros avanzando marcha atrás. Como se comentaba antes el coche esta colocado en posición paralela al coche siguiente al hueco. 
La primera fase de la maniobra sera un giro, buscando alcanzar un giro de 45º positivos sobre nuestra posición, en este caso no tenemos en cuenta nada que no sea el giro ya que por la posición especificada no hay riesgos de colisión ni fallo ya que la velocidad se mantiene contantes y el angulo de giro esta controlado por un controlador P del que obtenemos las velocidades angulares en función de la diferencia de angulo entre el deseado y el actual. Ademas el angulo de giro esta limitado a una velocidad máxima de 0.3 por lo que no podría haber colisión .   
Para la segunda maniobra invertiremos la dirección de giro buscando volver a ese primer angulo en el que nos encontrábamos que es el mismo que la dirección de la calle aquí si que tenemos en cuenta que pudiéramos chocar con la parte trasera comprobando los láseres trasero en todo momento y si la distancia mínima fuera muy pequeña corregiríamos el angulo restante para alcanzar con nuestro objetivo volviendo a invertir la dirección de giro también invirtiendo la dirección del avance cambiando a velocidad constante positiva.
## Manejo de casos   
En caso de tener coche tanto delante como detrás a la hora de aparcar, como es dado el caso 
del ejercicio tendremos mayor cantidad de información pero también una ligera mayor complejidad ya que tendremos que evitar choques en diferentes ocasiones como esta descrito anteriormente.     
En el caso de encontrarnos una calle con coches únicamente antes del hueco para aparcar tendremos que decidir cuando damos por suficiente el avance antes de considerar que no tendremos coche de referencia delantero, en mi caso lo he implementado con un timer ya que llevamos una velocidad constante y una vez medido el tiempo suficiente para que aparque en la condición anterior y haber añadido un pequeño margen ya tenemos el tiempo que debe alcanzar antes de comenzar la maniobra de aparcamiento. De esta forma lo mas seguro es que no tengamos que realizar ninguna corrección aunque la corrección respecto al vehículo trasero seguirá presente 
  
## Demostraciones  
### Simulación sin variaciones
[Screencast from 2024-11-01 10-47-50.webm](https://github.com/user-attachments/assets/1655c300-1676-4a03-a0e6-741a09f60a97)  
### Simulaciones variando el angulo de inicio

[Screencast from 2024-11-02 11-20-25.webm](https://github.com/user-attachments/assets/7133fc88-256f-454b-9196-6f470c323e07)


[Screencast from 2024-11-02 11-22-02.webm](https://github.com/user-attachments/assets/b583ffde-3d97-4690-ba12-d21ff17a339c)

### Simulación sin coches delante del hueco 

[Screencast from 2024-11-04 13-29-03.webm](https://github.com/user-attachments/assets/0859672c-9d23-4775-a584-bf0a68a24dc4)
