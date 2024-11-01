# P3: Autoparking

## Descripción  
Para la resolución de este ejercicio se nos plantea diseñar un sistema de aparcamiento automatico que sea capaz de circular por una calle dada, reconocer posibles huecos donde aparcar y realizar la maniobra de aparcamiento sin chocar con ningun otro coche ni salirse de la carretera.

## Detección de dirección de la calle


## Orientación
En este caso yo he decidido dividir la navegación en dos subfases separadas. En la primera fase, tratamos de acercar el coche a una distancia conveniente para el posterior aparcamiento. En la segunda fase, nos orientamos según el angulo en el que se desarrolla la calle, que habremos calculado previamente.

### Aproximación  
Para la fase de aproximación cogeremos las distancias obtenidas por los tres laseres y nos quedaremos con la mínima distancia que se registre . Utilizaremos esta distancia mínima con un controlador P al que le proporcionamos la distancia mínima obtenida y la distancia a la que deseamos ubicarnos de los coches de forma que nos devuelve un valor de giro que con la función HAL.setW() nos servirá para orientar las ruedas en la dirección a la que deseamos aproximarnos y avanzaremos a una velocidad constante de 1 m/s. una vez alcanzamos la distancia deseada a los obstáculos pasaremos a la siguiente fase, el alineamiento.

### Alineamiento
Una vez estamos lo suficientemente bien ubicados en la calle en cuanto a distancia tendremos que orientar el coche en la dirección de la calle previamente calculada para ello volveremos a usar un controlador P en este caso con el angulo en el que se encuentra el coche que nos da el método HAL.getPose3D().yaw, así sabiendo la orientación del coche y la orientación que deseamos sobre el mismo eje de coordenadas.
Esta orientación se seguirá realizando mientras se avanza a una velocidad constante de 1 m/s hasta que se inicie la maniobra de aparcamiento.


## Detección de hueco
Para la detección de hueco he utilizado también los 3 laseres, de forma que cogiendo el valor central del lateral y los extremos de los laseres delanteros y trasero correspondientes al lado equivalente al lateral. Comprobamos que dichas medidas sean todas superiores a 7 metros indicándonos que a priori no tenemos nada en todo el ancho de medidas de forma horizontal.  
Decidí utilizar dichos laseres ya que otros laseres al no ser horizontales con el coche podrían dar detecciones que engañaran al sistema. 
![image](https://github.com/user-attachments/assets/9ff5815d-7d17-4ad0-b6ef-20b2d2363a86)



## Aparcamiento
  

### Posibles casos de fallo 

  
## Demostraciones  






