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


### Simulación batería
  
## Reconocimiento de personas 

