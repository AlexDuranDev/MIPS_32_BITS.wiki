# FASE 1 - INSTRUCCIONES TIPO R
Las instrucciones de tipo R (lógicas/aritméticas) son el corazón de nuestro procesador MIPS. 
Lo primera versión de nuestro procesador soporta este tipo de instrucciones y puede llevar a cabo su ejecución mediante su traducción a código máquina.

## ¿Qué es MIPS?

MIPS por sus siglas Microprocessor without Interlocked Pipeline Stages es toda una familia de microprocesadores de la arquitectura RISC desarrollados por MIPS technologies.
RISC es el acrónimo de Reduced Instruction Set Computer, es decir, conjunto reducido de instrucciones de computadora. Se entiende por procesador RISC aquel que tiene un conjunto de instrucciones con unas características determinadas.
Gracias a las instrucciones se crean los programas. Existen muchos tipos entre ellas , destacan las aritméticas, las lógicas y las de control de flujo.

El término "reducido" es utilizado para referirse al grado de sencillez que tienen las instrucciones RISC, y no por ser pocas instrucciones, ya que todos los procesadores tienen muchísimas.  
Las instrucciones son más sencillas de implementar en la propia CPU, ocupan menos espacio los bloques lógicos que las tienen que traducir haciendo que el sistema pueda tener frecuencias de funcionamiento mayores.

Gracias a esto la unidad de control, que es la encargada de gestionar que los bloques funcionales como la unidad aritmética lógica o la de punto flotante realicen su función, puede ser más sencilla que con otras arquitecturas. Esto permite obtener más espacio dentro del propio chip para otros elementos. 

### Logo de MIPS
![MIPS-LOGO](https://user-images.githubusercontent.com/64850245/81525965-f01c2d80-931b-11ea-8d59-199fb7547e9e.png)