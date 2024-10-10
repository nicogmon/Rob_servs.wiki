# P1: Localized Vacuum Cleaner  
   
Para la resolución de este ejercicio tendremos que hacer frente a varios problemas como puede ser la creación de un mapa útil, la localización del robot en dicho mapa, generación de una ruta efectiva y completa,incluyendo la recuperación de la ruta en caso de bloqueo y navegación eficiente y precisa por la ruta calculada, lidiando con problemas como el ruido de los actuadores los problemas de localización y odometría.


## MAPA     
### Fase inicial
Para la creación del mapa hemos seguido los siguientes pasos:  
Separación en celdillas de 34x34 se recogen los centro de dichas celdillas y se separan en dos listas: 
lista de celdas libres donde se situarán dichas celdas que no contengan nigún pixel de color negro
Lista de celdas de recuperacion donde donde iremos guardando aquellas celdas que nos puedan servir como punto de retorno en los casos necesarios    
Utilizamos una función de erosión para agrandar los obstáculos de manera que podamos dejar un mayor margen al recorrer el escenario y no chocarnos con los diferentes obstáculos. 

![image](https://github.com/user-attachments/assets/9a464ee5-c194-454f-9df6-a876041a245d)


## Localización  
Para poder localizar a nuestro robot en el mapa generado y segun los elegidos por nosotros deberemos tener una matriz de rotación y transformación de los ejes y un escalado que nos permita pasar del sistema de coordenadas métrico de gazebo a un sistema de coordenadas basado en pixeles de nuestro mapa.
Para ello debemos elegir donde situar nuestros ejes y medir su desplazamiento gracias a las coordenadas del mundo de gazebo obtenidas con la localización que nos entrega la plataforma, y ser consciente de la rotación aplicada a los ejes así como sobre que eje se realiza dicha rotación. Ademas deberemos obtener una relación de escalada que nos relacione los metros con pixeles, esto podemos obtenerlo tomando diferentes medidas y midiendo tanto la distancia en metros que se nos da en gazebo como el numero de pixeles que separa una posición de otra de esta manera podemos estimar la escala, en mi caso nos interesa saber cuantos pixeles conformaban un metro del mundo de gazebo para poder obtener la representación de las coordenadas en pixeles. si hubiéramos querido la relación contraria habría valido con utilizar la inversa de la matriz y de la escala utilizadas en el ejercicio.  

![image](https://github.com/user-attachments/assets/6980a68e-9c8e-4bbb-826f-5b86a8a38403)

Con esta función que contiene la matriz de transformación de los ejes y la escala hayamaos nuestra localizacion en el nuevo sistema de coordenadas y en pixeles.

### Fase creación path  
Durante la creación del path se eliminarán de la lista de celdas libres las incluidas en el path, y ademas en cada iteración se comprobaran las celdillas adyacentes para que en caso de estar libres ser añadidas como posibles celdas de retorno en los puntos de bloqueo del programa.
Al ir generando nuevas celdas del path también se eliminaran de esta ultima lista de retorno aquellas celdas que se utilicen en el path.
Adema llevo un recuento de las celdas ya incluidas en el path como forma de verificar que nunca se pudiera dar el caso de incluir dos veces la misma celda en el path.
Este path que en mi caso esta representado por una lista estará compuesta por tuplas formadas por una tupla con la posición x,y siendo este este el punto central de la celdilla representado según la escala y orientación de los ejes de mi mapa, siendo estos con el eje X positivo hacia abajo y el eje Y positivo hacia la derecha según esta dibujado en la plataforma. como segundo componente, incluimos la dirección necesaria para llegar a ese punto desde el punto inmediatamente anterior, para esto mientras se escogen las celdillas del path siempre tenemos representada la dirección del robot en una variable global, que modificamos si es necesario dado un cambio de dirección y almacenamos junto a nuestras coordenadas de celdilla.  

![image](https://github.com/user-attachments/assets/c78eb9f4-b4b3-4279-b66d-77f4f38107a8)

En esta imagen observamos el path creado con las celdillas de color rojo como el path primario, y en morado los subpath de recuperación.

## BSA

El algoritmo BSA me esta dando muchos problemas para implementarlo, no se aun si es debido a un fallo en la programación del algoritmo, o fallo mio al entender las diferentes características y condiciones del algoritmo, de momento estoy utilizando el algoritmo de siempre norte para poder trabajar en la navegación.
Conseguida una variación del algoritmo BSA que realiza espirales de manera bastante eficiente.

## Navegación


### Navegación principal
Para la navegación entre coordenadas del path adyacentes hago uso de un controlador proporcional para la velocidad lineal, utilizando como error el offset frontal respecto al objetivo y corrijo mi desviación angular con otro controlador del mismo tipo, haciendo uso del error respecto al angulo real del robot y el ángulo correspondiente a la dirección deseada.  
Observamos dos fases principales el avance en recto durante el cual se hace uso de los controladores anteriormente comentados, siendo la corrección del angular mas leve ya que esto lo utilizamos principalmente para corregir las desviaciones producidas por la imperfección derivada de los actuadores. Por otra parte el controlador de la velocidad lineal, nos sera necesario para ser capaces de alcanzar el objetivo a una velocidad adecuada, para que el robot sea capaz de realizar los desplazamientos de forma precisa apoyándose en su sistema de localización.  
Por otra parte encontramos el caso en el que la dirección sea radicalmente diferente a la anterior y por tanto detendríamos la aceleración lineal y solo actuaríamos con velocidad angular hasta estar orientados correctamente y volver a la fase de avance. Esta diferencia de rotación podemos observarlo muy fácil gracias a la variable anteriormente comentada que nos permite tener direcciones prefijadas y exactas y por lo cual sabemos si debemos reorientarnos.

![image](https://github.com/user-attachments/assets/fc3917b8-4210-4a57-b847-330adb8d2fa9)   

Durante la navegación se pintan celdillas en verde que tienen como centro la posición en tiempo real del robot transformada a nuestros sistemas de referencias marcando así el centro de la celdilla pintada. Esto ha sido muy útil a la hora de ver desviaciones frente a las celdillas originales que debe seguir.

### Navegación de recuperación
En los casos en los que los puntos a seguir del path no son adyacentes, de momento tengo una navegación muy básica basada en la rotación del robot en la dirección del nuevo punto a alcanzar y el movimiento frontal hasta estar lo suficientemente cerca del punto de retorno. 
Nos encontramos con el problema de que en esa linea recta que seguimos puede haber obstáculos. Me debato entre si implementar un algoritmo de descenso por gradiente o por otra parte hacer uso de un algoritmo como A* para la búsqueda de una ruta segura por las celdas no consideradas obstáculo.
Finalmente he optado por implementar el algoritmo BFS aplicándolo con mis celdillas y así consiguiendo subpaths que incluyo directamente en el path final. De esta manera no debemos realizar ninguna calculo durante la navegación y así teniendo una ruta ya determinada al inicio del movimiento.



## Planificación de Ruta

### Algoritmo Siempre Norte  
Con este algoritmo basado en siempre intentar ir al norte y en caso de encontrarnos obstáculos iterar sobre las direcciones Este, Sur y Oeste  buscando una dirección en la que no encontremos obstáculo y podamos avanzar.  
Es un algoritmo bastante simple pero que a su vez ha demostrado ser eficiente en tiempo de limpieza.  

Tiempo: 14:10  

https://github.com/user-attachments/assets/ea2f24ba-5cc0-408d-b609-1fd0c4834506


### Algoritmo BSA   
Este algoritmo basado en la realización de espirales, consigue un buen barrido de áreas aunque genera mayor cantidad de puntos de bloqueo y por tanto mayor repetición de celdas al tener que navegar a los puntos de recuperación.  
A pesar del mayor número de puntos de bloqueos, se observa que respecto al anterior algoritmo las zonas se limpian de forma mas completa y ha de volver a dichas zonas menor cantidad de veces generando paths de recuperación mas cortos.   
Observamos que para el escenario dado obtenemos un tiempo un poco mayor que con el primer algoritmo aunque si se observa que realiza movimientos algo mas coherentes y seguramente mas eficaces en un caso de limpieza real.  

Tiempo: 14:50

https://github.com/user-attachments/assets/9fac9b77-0cc9-4380-988e-3c8f0dbcb79a



