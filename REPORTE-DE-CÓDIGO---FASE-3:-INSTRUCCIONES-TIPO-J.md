# INSTRUCCIONES TIPO J

Esta tercer fase se centra en las instrucciones de tipo J, es decir, las instrucciones de bifurcación, mejor conocidas como salto, o "Jump" es por esto mismo que se les denomina "Instrucciones de tipo J". 
 
### ¿Qué es una bifurcación? 
Una bifurcación se puede ver como un salto incondicional, es decir, la instrucción obliga a la máquina a seguir siempre el salto. Para distinguir entre saltos condicionales e incondicionales, el nombre MIPS para este tipo de instrucción es jump.

![instruccion j](https://user-images.githubusercontent.com/64851227/82961790-fa793100-9f83-11ea-92a5-54ed46a5cbf9.png)

La instrucción de bifurcación jump es de tipo J y su modo de direccionamiento es **pseudo- directo**.

Muchos lenguajes de programación tienen una sentencia alternativa _case_ o _switch_, que permite al programador seleccionar entre las alternativas, dependiendo de un único valor.

Una forma de realizar _switch_ es a través de una secuencia de pruebas condicionales, convirtiendo la sentencia _switch_ en una cadena de sentencias if-then-else. Estas alternativas muchas veces son codificadas como una tabla de direcciones, llamada **tabla de direcciones de saltos**, para que el programa solo necesite acceder a la tabla y luego saltar a la secuencia adecuada. 

Para permitir este tipo de funcion, MIPS incluye una instrucción denominada _jump register_ _(jr)_, que significa un salto incondicional a la dirección especificada en el registro.  


![instruccion jump](https://user-images.githubusercontent.com/64851227/82962610-4d53e800-9f86-11ea-8a73-2844cb0f29c0.png)





***
## OBJETIVO
El objetivo de esta fase es lograr implementar los módulos del MIPS necesarios para poder llevar a cabo la ejecución de las instrucciones de Tipo J. 

El modelo en el cual nos basaremos para llevar a cabo esta fase es la siguiente imagen: 
![J](https://user-images.githubusercontent.com/64850621/82911340-63838900-9f31-11ea-9f10-fa44f7742ff3.png)

## DESARROLLO
### Shift Left 2
Este módulo ya se había agregado anteriormente, que hace un recorrimiento de dos bits a la izquierda, solo que en esta ocasión la entrada es de 26 bits y como salida 28 bits una vez hecho el recorrimiento.

![Shift Left 2](https://user-images.githubusercontent.com/64850621/82914537-4355c900-9f35-11ea-9ec6-03a60bcc9b5c.png)

### Concatenación
Se concatenó la instrucción [27:0] y el PC + 4 [31_28] dentro del Buffer 2

![Concatenación](https://user-images.githubusercontent.com/64850621/82916123-3d60e780-9f37-11ea-8444-15a52ec4c0a0.png)

### Mux
Para esta fase también agregamos otro Mux el cuál tiene como señal del control Jump, que este indica si se va a realizar la instrucción J o no

![Mux_Jump](https://user-images.githubusercontent.com/64850621/82917614-4357c800-9f39-11ea-9261-ec4ebfa51e5d.png)

### Unidad de Control
Se agregó la instrucción J al Control en donde no importa lo que tenga en las señales, solo el Jump debe 1 para poder realizar esta instrucción.

![Unidad de Control_J](https://user-images.githubusercontent.com/64850621/82920180-9a12d100-9f3c-11ea-8969-7214cd8f89cd.png)
***
### Pruebas del funcionamiento de la tercera fase:
Una vez realizados los módulos necesarios para llevar a cabo la ejecución de las instrucciones tipo J. Se procedió a verificar que funcionara.

Se realizarán las siguientes 7 operaciones:
* Addi $8, $0, #1337
* J 12
* Addi $8, $8, #-724
* J 18
* Addi $8, $8, #-7
* J 6
* Sw $8, $0, 

Se esperan los siguientes resultados:

![ResultadoFase3](https://user-images.githubusercontent.com/64850621/83074238-76808100-a037-11ea-8afd-789fb55c7c94.png)

RESULTADOS OBTENIDOS:

Se obtuvieron los siguientes resultados en la simulación wave

![Resultado Fase 3 wave](https://user-images.githubusercontent.com/64850621/83076672-96b23f00-a03b-11ea-9d4c-e5653eaf01ca.png)

Además de obtener la simulación esperada, se guardó correctamente el valor indicado en la memoria de datos.

![Resultado Fase 3 Memoria](https://user-images.githubusercontent.com/64850621/83076894-fe688a00-a03b-11ea-87d2-c680edb43048.png)

