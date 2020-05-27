## Diagrama de flujo del algoritmo a implementar (Método burbuja) 
![MetodoBurbuja](https://user-images.githubusercontent.com/64851227/82964817-05d05a80-9f8c-11ea-9e50-ed80aa870a27.png)

### Explicación

El algoritmo método Burbuja es un método para ordenar datos, funciona comparando los datos que se quieren ordenar y determinar cuál es el menor, intercambiándolos si es necesario.

Los datos que se ordenarán, serán 5 y se cargaran en la memoria de datos. 

Este algoritmo irá comparando desde la posición 0 número tras número hasta encontrar uno mayor, si este es el mayor de todo el arreglo lo llevará hasta la última posición  y si no será reemplazado por uno mayor que él. 

Este proceso seguirá así hasta que haya ordenado todos los datos del arreglo. 

Viéndolo de una manera más sencilla: (Visualizando el arreglo como una lista) Empezamos comparando el numero que está abajo [1] con el numero de arriba [0], si el numero que está abajo es menor al que esta arriba se pasa arriba, es decir, el numero en la posición [1] se pasa a la posición [0] y viceversa, por lo que los números menores pasarán arriba y los números mayores pasarán hacia abajo, esto con el fin de ordenarlos de menor a mayor. Lo mismo se hace con las posiciones 3 y 2, 4 y 3, 5 y 4, cuando llegue a la posición 5 volverá a comparar desde el principio, así si hay un numero que debería estar en la posición 2 y está en la 4 llegará a su destino con éxito. Todo este proceso se seguirá repitiendo hasta que al compararlos todos los números estén de menor a mayor.  

![burbuja](https://user-images.githubusercontent.com/64851227/82972224-1b4c8100-9f9a-11ea-99bd-d1472504415a.png)

Es un método que funciona bien, sin embargo, tiene un gran defecto, y es que hay ocasiones en las que los números están en su posición correcta, pero al comparar uno con otro se mueven para dejar pasar a un numero de una posición mas baja o mayor, haciendo que el numero que estaba en su posición se mueva y se tenga que comparar todo el arreglo de nueva cuenta.

## Programa en Ensamblador

Después de analizar como funciona el ordenamiento burbuja procedimos a hacer el algoritmo en ensamblador utilizando las instrucciones MIPS. Lo primero que hicimos fue agregar las instrucciones en formato MIPS que servirían para realizar el algoritmo y quedó de la siguiente manera.

 
