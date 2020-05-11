## OBJETIVO:
El objetivo de esta fase es lograr implementar los módulos del MIPS necesarios para poder llevar a cabo la ejecución de las instrucciones de Tipo R.

Algunos de los elementos a implementar son similares a los vistos en actividades pasadas, se debe tomar en cuenta que la implementación de la configuración, interconexión y lógica debe estar bien trabajada y cuidada. 

El modelo en el cual nos basaremos para llevar a cabo esta fase es la siguiente imagen: ![Fase 1 - Diagrama de bloques](https://user-images.githubusercontent.com/64850245/81600688-a1a87680-938f-11ea-8e2f-40bc7995e113.png)

## DESARROLLO:
### **El Control de la ALU**
La ALU de nuestro MIPS define las siguientes combinaciones de 4
bits de control: 

![ALU](https://user-images.githubusercontent.com/64850621/81613519-3c12b500-93a4-11ea-8c2f-2b91f3ea771c.jpg)

En la siguiente tabla se observa el conjunto de combinaciones de las señales de
entrada formadas por los 2 bits que conforman la señal de ALUOp y los 6 bits del
código de función. 

![Instrucciones-Formato](https://user-images.githubusercontent.com/64850621/81613246-b989f580-93a3-11ea-80ef-2b6fdaf0894a.jpg)


