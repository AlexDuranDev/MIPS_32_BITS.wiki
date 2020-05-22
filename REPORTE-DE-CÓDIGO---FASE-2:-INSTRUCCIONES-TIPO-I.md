# INSTRUCCIONES TIPO I
Esta segunda fase se enfoca en las instrucciones de tipo I, es decir, las instrucciones inmediatas. Recordemos que la fase anterior se enfocaba en las instrucciones tipo R, así que ahora conoceremos e implementaremos las de tipo I, a continuación algunas características generales de las instrucciones de tipo I.

En las instrucciones de tipo I a grandes rasgos se llevan a cabo:  La transferencia de datos, salto condicional e instrucciones con operandos inmediatos. 

## ¿A qué se refiere salto condicional? 

Esto se refiere al momento o punto tal que dentro de un programa su flujo se ve alterado, es decir, tiende hacia otra dirección. 
Una instrucción que causa un salto puede ser efectiva o no efectiva. Si el salto no es efectivo el flujo del programa no cambia y la siguiente instrucción que se ejecutará será la que está inmediatamente después, según el código. 
En otro caso, si el salto resulta efectivo la siguiente instrucción ejecutada será aquella que está marcada como destino del salto. 

## ¿A qué se refiere operandos inmediatos? 

Una instrucción de tipo inmediato tiene un campo de operando en vez de un campo de dirección. El campo del operando contiene el operando actual que se debe utilizar en conjunto con la operación especificada en la instrucción.
Es decir, en estas instrucciones el operando es especificado en la instrucción misma.

_Las instrucciones de modo inmediato son útiles para inicializar los registros en un valor constante._
_Las desventajas principales son que el valor del dato es constante y el rango de valores que se pueden representar está limitado por el tamaño de este operando._

![](https://user-images.githubusercontent.com/64851227/81529281-2c538c00-9324-11ea-9e5e-204ade42d187.png)

***

## INSTRUCCIONES

### Tipo R


**Add** : Lo que hace esta instrucción es que al valor de la palabra _rt_ se agrega el valor de _rs_ produciendo un resultado que se guarda en _rd_. 

_Add $rd, $rs, $rt._

**Sub** : Al contrario de la instrucción anterior, esta se enfoca en restar. 
El valor de la palabra de _rt_ se resta del valor de _rs_ para producir un resultado que se almacena en _rd_.

_Sub $rd, $rs, $rt._

**Mul** : En esta instrucción el valor en _rs_ se multiplica por el valor en _rt_ escribiendo los bits menos significativos en _rd_.

_Mul $rd, $rs, $rt._

**Div** : Esta instrucción divide el valor de las palabras, tratando los operandos como valores con signo.
El valor en _rs_ se divide por el valor de _rt_.

_Div $rd, $rs, $rt._

**Or** : Esta instrucción es la operación lógica OR. Por lo que el valor de _rs_ se combina con el contenido de _rt_ en una operación OR lógica a nivel de bit. El resultado es colocado en _rd_.

_Or $rd, $rs, $rt._

**And** : Al igual que la instrucción anterior se trata de una operación lógica, AND. 
El contenido de _rs_ se combina con el contenido de _rt_ en una operación AND lógica a nivel de bit. El resultado es
colocado en _rd_.

_And $rd, $rs, $rt._

**Subu** : Al igual que "Sub" esta instrucción resta, solo que en este caso resta palabras sin signo. 

_Subu $rd, $rs, $rt._

**Xor** : Otra de las operaciones lógicas, esta la Xor. Combina el contenido en _rs_  y _rt_ en una operacion logica xor y coloca el resultado en _rd_.

_Xor $rd, $rs, $rt._

**Slt** : Esta es una instrucción que compara. Compara el contenido de _rs_ y _rt_ como enteros con signo y coloca el resultado de la comparación en _rd_. Si el rs es menor que el rt, el resultado es 1 (verdadero). De lo contrario, es 0 (falso).

_Slt $rd, $rs, $rt._

**Nor** : Otra operación lógica más, esta es la Not or. 
El contenido del _rs_ se combina con el contenido de _rt_ en una operación lógica de bits NOR. El resultado es
colocado en _rd_. 

_Nor $rd, $rs, $rt._

**Nop** : Esta instrucción no realiza ninguna operación. 
En el lenguaje ensamblador "Nop" es utilizado para denotar no operación. 

_Nop_

***

### Tipo I


**Addi** : Add inmediata. Añade una palabra inmediata. El valor _inmediato_ con signo se suma al valor de _rs_ para producir un resultado que se coloca en _rd_ (siempre y cuando la suma no se desborde). 

_Addi $rt, $rs, $inmediate._

**Ori** : Or inmediata. El valor _inmediato_ es cero extendido a la izquierda y combinado con el contenido de _rs_ en un una operación lógica a bit Or. El resultado se coloca en _rt_. 

_Ori $rt, $rs, $inmediate._

**Andi** : And inmediata. El valor _inmediato_ es cero extendido a la izquierda y combinado con el contenido de _rs_ en una operación lógica a bit And. El resultado se coloca en _rt_. 

_Andi $rt, $rs, $inmediate._

**Lw** : Esta instrucción carga una palabra con signo de la memoria. 
El contenido de la palabra en el lugar de memoria especificado por la dirección se obtiene, se extiende hasta la longitud de registro del GPR si es necesario, y se coloca en _rt_. 

_Lw $rt, $offset._


**Slti** : Es slt inmediata. Compara el contenido de _rs_ y de _inmediato_ y registra el resultado de la comparacion en _rt_. Si rs es menor a inmediato el resultado es 1 (verdadero) de lo contrario es 0 (falso).

_Slti $rt, $rs, $inmediate._

**Beq** : Esta es también una instrucción de comparación. Branch on equal BEQ. 
Se añade un _offset_ de 18 bits (el campo de offset de 16 bits desplazado a la izquierda 2 bits) a la dirección de la instrucción que sigue a la rama (no la rama misma), para formar una dirección de destino efectiva con el PC.
**Si el contenido de _rs_ y _rt_ es igual**, se bifurca a la dirección de destino efectiva.

_Beq $rt, $offset._

**Bgtz** : Similar a Beq. Se añade un _offset_ de 18 bits (el campo de desplazamiento de 16 bits se desplaza a la izquierda 2 bits) a la dirección de la instrucción que sigue a la rama (no la rama misma), para formar una dirección de destino efectiva relacionada con el PC. **Si el contenido de _rs_ es mayor a cero**, se bifurca a la dirección de destino efectiva.

_Bgtz $rt, $offset._

**Bne** : Branch on not equal. Se añade un _offset_ de 18 bits (el campo de desplazamiento de 16 bits se desplaza a la izquierda 2 bits) a la dirección de la instrucción que sigue a la rama (no la rama misma), para formar una dirección de destino efectiva relacionada con el PC. **Si el contenido de _rs_ y _rt_ no es igual**, se bifurca a la dirección de destino efectiva.

_Bne $rt, $offset._

**Lb** : Carga un byte de la memoria como un valor con signo. 
El contenido del byte de 8 bits en la ubicación de memoria especificada se carga, con signo, y se coloca en _rt_. El _offset_ de 16 bits se añade al contenido de la base para formar la dirección efectiva.

_Lb $rt, $offset._


***

### Tipo J


**J** : Esta instrucción es Jump, salto. Los 28 bits de la dirección del objetivo es el campo _instr_index_ desplazado a la izquierda 2 bits. Los restantes bits son los correspondientes a la dirección de la instrucción.
Salta a la dirección de destino efectiva. Antes de ejecutar el salto ejecuta la instrucción que sigue al salto.

_J target._

**Jr** : Jump register, registro de saltos. Esta instrucción salta a la dirección correspondiente en _rs_. Y ejecuta la instrucción después del salto. 

_Jr $rs._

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
