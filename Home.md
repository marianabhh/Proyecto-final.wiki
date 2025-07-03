# Bienvenido a la Wiki del proyecto FIFO
Los sistemas FIFO se encuentras en multiples aplicaciones:
* [Colas de procesos o tareas](https://www.ibm.com/docs/en/zos/2.4.0?topic=ispf-managing-print-queues)
* [Sistemas de streaming y multimedia](https://www.lenovo.com/nz/en/glossary/fifo/)
* [Sistemas Operativos](https://www.geeksforgeeks.org/dsa/applications-of-queue-data-structure/)

Aqui podras encontrar informacion extra sobre las bibliotecas implementadas y algunas curiosidades extras.

***
## ¿Porqué implementar un sistema FIFO?
Un sistema FIFO (First-In, First-Out) es útil a la hora de procesar una gran serie de datos de manera ordenada segun su tiempo de llegada. Es ideal para cuando un modulo del kernel reciben y envían datos. Para ello se implementan buffers de entrada/salida y una transmisión de datos en serie. 
Su implementacion y estructuracion se simplifica y gana robustez al incorporar diversas bibliotecas como las que se documentaran en este apartadpo.