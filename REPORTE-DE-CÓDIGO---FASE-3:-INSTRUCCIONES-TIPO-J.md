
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
