
***
## OBJETIVO
El objetivo de esta fase es lograr implementar los módulos del MIPS necesarios para poder llevar a cabo la ejecución de las instrucciones de Tipo I. En la fase anterior implementamos todos los módulos, solo faltaría adecuarlos para ejecutar instrucciones tipo I.

Los modelos en el cual nos basaremos para llevar a cabo esta fase son las siguientes imágenes: 

Aquí se resaltan los módulos que se usan para ejecutar la instrucción Lw
![Lw](https://user-images.githubusercontent.com/64850621/82629708-29735980-9bb6-11ea-96cf-f51341228d28.png)

Aquí se resaltan los módulos que se usan para ejecutar la instrucción Beq
![Beq](https://user-images.githubusercontent.com/64850621/82629807-77885d00-9bb6-11ea-9b97-5f57a4c26943.png)

## DESARROLLO
### Unidad de Control
Se agregaron más Opcodes a la unidad de control para que se puedan ejecutar más instrucciones.

![Unidad de Control2](https://user-images.githubusercontent.com/64850621/82630086-4eb49780-9bb7-11ea-90b6-b6649f83381f.png)

### El Control de la ALU
Se cambió el ALUOp de 2 a 3 bits para poder hacer uso de más instrucciones. En la siguiente tabla se muestra que operación de la ALU utiliza cada instrucción;

![AluOp2](https://user-images.githubusercontent.com/64850621/82630651-f1214a80-9bb8-11ea-9f31-142078ba5b4d.png)

### Memoria de Datos
Esta recibe el resultado de la ALU en Dirección y El Read Data2 del BR en el Dato a Escribir. La memoria de datos Lee o Escribe según como le indique el Control, esta no puede hacer ambas al mismo tiempo como en Banco de Registros. En la instrucción Lw Lee y en la Sw Escribe.

![Memoria de Datos](https://user-images.githubusercontent.com/64850621/82630932-cd123900-9bb9-11ea-91e5-cabea9e42e17.png)

### Branch
El branch se usa en la instrucción BEQ, el cual funciona con una AND, el control le manda un 1 si es la instrucción BEQ en la primera entrada y en la otra si se activa el zeroflag (es decir si rs y rt son iguales). Y así cuando las dos entradas de la AND son 1 el branch se activa.

![Branch](https://user-images.githubusercontent.com/64850621/82631778-fe8c0400-9bbb-11ea-9eef-b33e41335ad7.png)

### Pruebas del funcionamiento de la segunda fase:
Una vez realizados algunos cambios a los módulos necesarios para llevar a cabo la ejecución de las instrucciones tipo I. Se procedió a verificar que nuestro MIPS fuera capaz de ejecutar las siguientes instrucciones.

Se realizarán las siguientes 7 operaciones:
* Addi $0, $8, #10
* Slti $0, $9, #10
* Andi $0, $10, #10
* Ori $0, $11, #10
* Sw $0, $8, #0
* Lw $0, $12, #0
* Beq $0, $0, #65520

Tras la ejecución de las instrucciones, se guardaron los siguientes
resultados en el banco de registros:

![BR](https://user-images.githubusercontent.com/64850621/82632970-7f003400-9bbf-11ea-8a25-e5dc1ec41a95.png)

Tal y como indicaba la instrucción sw $0, $8, #10. Se está guardando un 10 en
el registro 0 de la memoria de datos. 

![Memoria](https://user-images.githubusercontent.com/64850621/82633057-c2f33900-9bbf-11ea-8a31-438135fe3d9e.png)

RESULTADO DEL BRANCH
Podemos observar como el Branch se activa en el ns 200 y finaliza en el 220. Esto porque realizó la comparación entre 0 y 0, activando el zero flag y de esta manera se activa la compuerta AND del Branch.

![BranchTB](https://user-images.githubusercontent.com/64850621/82633262-4745bc00-9bc0-11ea-85d2-f5aa7a9df648.png)

Al ejecutarse el Branch, saltamos a la primera instrucción

![BranchTB2](https://user-images.githubusercontent.com/64850621/82633375-8f64de80-9bc0-11ea-83bc-f730953a18a5.png)
