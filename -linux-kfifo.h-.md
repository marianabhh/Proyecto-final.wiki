#  Funcionalidad
-Manejo de la cola de procesos recibidos por el FIFO


-Permite manejar datos a traves de buffers de manera eficiente y segura dentro del kernel.

#  ¿Qué funciones o macros usamos?
DEFINE_KFIFO(nombre, tipo, tamaño): define e inicializa una cola FIFO estática.

kfifo_put(&fifo, &valor): agrega un elemento a la cola.

kfifo_get(&fifo, &valor): obtiene un elemento de la cola.

kfifo_is_empty(&fifo), kfifo_is_full(&fifo), etc.

#  ¿Por qué es importante?
Facilita la implementación de un sistema FIFO dentro del kernel de manera rápida y segura .