Welcome to the Rob_servs wiki!
Diseño de algoritmo de barrido siempre norte da una funcionalidad bastante buena aunque con bastante puntos sin escapatoria.
problemas con los angulos la solucion ha sido normalizar el error angular para asegurarme siempre el giro en la mejor dirección en el movimiento frontal utilizo pid para regular la velocidad y buscar la mayor precision de avance ya que la odometria entregada por el robot no es nada fiable y con velocidades fijas el programa era incapaz de recorrer la distancia pedida sin superarla y generando colisiones.
problemas con el mapa dada una mala representacion de obstaculos de la habitacion principal, abierta discusion en el foro de unibotics de momento se puede arreglar con el siguiente codigo que genera la porcion ausente del armario.
```python
x = 470 
y = 180


# Calcular las coordenadas de la esquina superior izquierda e inferior derecha
x_min = max(0, x - CELL_SIZE // 2)
x_max = min(map_array.shape[1], x + CELL_SIZE // 2)
y_min = max(0, y - CELL_SIZE // 2)
y_max = min(map_array.shape[0], y + CELL_SIZE // 2)

# Dibujar el cuadrado relleno de color negro (0,0,0)
#final_map[y_min:y_max][x_min:x_max] = 128
for i in range(x_min,x_max):
  for j in range(y_min,y_max):
    map_array[i][j] = 0
```

Para los giros utilizo orientaciones fijas en los 4 ejes utilizando ángulos de 0, pi/2, pi, 3*pi/2 así en el movimiento frontal puedo mantener el rumbo con el pid angular y esta direccion que le sire para ir corrigiendo las imprecisiones de los actuadores del robot


## MAPA     
### Fase inicial
Separación en celdillas de 16x16 se recogen los centro de dichas celdillas y se separan en dos listas: 
lista de celdas libres donde se situarán dichas celdas que no contengan nigún pixel de color negro
Lista de celdas ocupadas donde encontramos el resto de celdas que si contienen pixeles negros  
Utilizamos una función de erosión para agrandar los obstáculos de manera que podamos dejar un mayor margen al recorrer el escenario y no chocarnos con los diferentes obstáculos. 

### Fase creación path  
Durante la creación del path se eliminarán de la lista de celdas libres las incluidas en el path, y ademas en cada iteración se comprobaran las celdillas adyacentes para que en caso de estar libres ser añadidas como posibles celdas de retorno en los puntos de bloqueo del programa.
Al ir generando nuevas celdas del path también se eliminaran de esta ultima lista de retorno aquellas celdas que se utilicen en el path.
Adema llevo un recuento de las celdas ya incluidas en el path como forma de verificar que nunca se pudiera dar el caso de incluir dos veces la misma celda en el path.

## BSA

El algoritmo BSA me esta dando muchos problemas para implementarlo, no se aun si es debido a un fallo en la programación del algoritmo, o fallo mio al entender las diferentes características y condiciones del algoritmo, de momento estoy utilizando el algoritmo de siempre norte para poder trabajar en la navegación.
Conseguida una variacion del algorimo BSA que realiza espirales de manera bastante eficiente.

### Navegación

## Navegación principal
Para la navegación entre coordenadas del path adyacentes hago uso de un pid de para la velocidad lineal utilizando como error el offset frontal respecto al objetivo y corrijo mi desviación con pid ángulos que hace uso del erro respecto al angulo real del robot y el ángulo correspondiente a la dirección deseada.

En los casos en los que los puntos a seguir del path no son adyacentes, de momento tengo una navegación muy básica basada en la rotación del robot en la dirección del nuevo punto a alcanzar y el movimiento frontal hasta estar lo suficientemente cerca del punto de retorno. 
Nos encontramos con el problema de que en esa linea recta que seguimos puede haber obstáculos. Me debato entre si implementar un algoritmo de descenso por gradiente o por otra parte hacer uso de un algoritmo como A* para la búsqueda de una ruta segura por las celdas no cosideradas obstaculo.
