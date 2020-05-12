
***
## OBJETIVO
El objetivo de esta fase es lograr implementar los módulos del MIPS necesarios para poder llevar a cabo la ejecución de las instrucciones de Tipo R. Algunos de los elementos a implementar son similares a los vistos en actividades pasadas, se debe tomar en cuenta que la implementación de la configuración, interconexión y lógica debe estar bien trabajada y cuidada. 

El modelo en el cual nos basaremos para llevar a cabo esta fase es la siguiente imagen: 
![Fase 1 - Diagrama de bloques](https://user-images.githubusercontent.com/64850245/81600688-a1a87680-938f-11ea-8e2f-40bc7995e113.png)

## DESARROLLO
### **Instrucciones que el MIPS soportará:**

![Formato instrucciones](https://user-images.githubusercontent.com/64850621/81621233-83547200-93b3-11ea-9c7a-bdfa92c326f6.jpg)

### **El Control de la ALU**
La ALU de nuestro MIPS define las siguientes combinaciones de 4
bits de control: 

![ALU](https://user-images.githubusercontent.com/64850621/81613519-3c12b500-93a4-11ea-8c2f-2b91f3ea771c.jpg)

En la siguiente tabla se observa el conjunto de combinaciones de las señales de
entrada formadas por los 2 bits que conforman la señal de ALUOp y los 6 bits del
Funct. 

![Instrucciones-Formato](https://user-images.githubusercontent.com/64850621/81614085-23ef6580-93a5-11ea-9b65-18e43eb46890.jpg)

### **Módulos necesarios para la Fase 1**
#### Sign Extended (Extensión de signo)
Este apartado del MIPS es el encargado de recibir los primeros 16 bits de nuestra instrucción. Tomando estos bits evalúa el valor del bit más significativo (0 ó 1), si este es 1, se le concatenarán otros 16 1's del lado izquierdo; en caso contrario, serán 16 0's los que se concatenarán.

He aquí una prueba del funcionamiento:

![Sign Extended](https://user-images.githubusercontent.com/64850621/81633491-814ddb80-93d2-11ea-9aa9-aecbcb8b0663.png)

#### Unidad de control
Este módulo es de suma importancia y está ligado a los buffers. Recibe el OP code de la instrucción, según sea el caso distinguirá entre las instrucciones de tipo R, tipo I y tipo J. Los valores de RegDat, ALUOp, ALUSrc, Branch, MemRead, MemWrite, RegWrite y el MemtoReg dependen del tipo de instrucción que sea. Como el enfoque de esta actividad son las instrucciones tipo R, los valores que se asignan a los campos anteriores son los siguientes:

![Valores de la unidad de control](https://user-images.githubusercontent.com/64850245/81621814-03c7a280-93b5-11ea-8ecd-d6704822f676.png)

#### Shift left
Se encarga de recorrer 2 bits el número que recibe, esto para poder controlar que los números subsecuentes sean múltiplos de 4, ya que este valor corresponderá al número de alguna instrucción.

![Shift Left](https://user-images.githubusercontent.com/64850621/81632964-28ca0e80-93d1-11ea-9e12-8fffb09dd0b2.png)

#### Mux
Este módulo es básicamente un multiplexor que tiene 2 entradas por ejemplo A y B de la cuál dependiendo de la entrada del selector 1 o 0 solo seleccionara una y esta será su salida.

![Mux](https://user-images.githubusercontent.com/64850621/81632468-fbc92c00-93cf-11ea-8c88-8892190e9f60.png)

#### Sumador resultado
Este módulo se conecta directamente con el shift left, se suma el valor que se acarrea desde del sumador +4 del ciclo fetch con el valor emergente del shift left, el resultado será la siguiente instrucción a realizar.

#### Memoria de datos
A pesar de que las instrucciones tipo R no tienen cabida en la memoria de datos, se decidió implementarla de una vez. Aquí se almacena la información que proviene de la ALU para su posterior uso.

### Pruebas del funcionamiento de la primera fase:
Una vez realizados los módulos necesarios para llevar a cabo la ejecución de las instrucciones tipo R. Se procedió a verificar que las conexiones entre los módulos estuvieran bien y que nuestro MIPS fuera capaz de ejecutar algunas operaciones de este tipo.

Se realizarán las siguientes 6 operaciones:
* Add $1, $2, $20
* Sub $5, $4, $21
* And $8, $4, $24
* Or $10, $10, $25
* Slt $5, $10, $26
* Nop $0, $0, $0

Se esperan los siguientes resultados:

|Registro |  Valor  | Instrucción|
|---------|---------|------------|
|      20 |	 3  |	 SUM     |
|      21 |	 1  |	 SUB     |
|      24 |	 0  |  	 AND     |
|      25 |	10  |     OR     |
|      26 |	 1  |	 SLT     |
|       0 |      0  |    NOP     |

Test Bench del módulo principal:

``` timescale 1ns/1ns
module MIPS_32_BITS_TB();
reg clk = 1;
MIPS_32_BITS DUV(
	.clk(clk)
);
always #10 clk = !clk;
initial
	begin		
		#80;
                #20;
                #20;
                #20;
                #20;
                #20;
                #20;
		$stop;		
	end
endmodule 
```
Cada instrucción tarda 20ns en ser ejecutada y se agregan los 80ns que tarda en comenzar a guardar datos en el banco de registros, dando un total de 240ns. Aquí esta la simulación wave del módulo principal:

![Wave - Tipo R](https://user-images.githubusercontent.com/64850245/81643545-6a67b300-93eb-11ea-9413-b092f58bc5a1.png)

Captura del banco de registros después de la ejecución de las instrucciones:

![Banco Registros - Tipo R](https://user-images.githubusercontent.com/64850245/81630865-48126d00-93cc-11ea-990a-1ab49a16e38a.png)

_Se puede observar cómo los datos de la tabla de resultados esperados coinciden con la imagen del banco de registros anterior_
