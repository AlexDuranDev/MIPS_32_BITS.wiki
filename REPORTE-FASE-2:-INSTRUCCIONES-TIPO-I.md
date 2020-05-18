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

_**Tipo R**_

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


