#  ¿Qué es?
Contiene las herramientas para manejar exclusión mutua (mutex) dentro del kernel. Permite proteger secciones críticas del código que acceden a la FIFO, especialmente en entornos concurrentes.

#  ¿Qué usamos?
DEFINE_MUTEX(nombre): declara un mutex estático.

mutex_lock(&mutex): adquiere el mutex (bloquea si está ocupado).

mutex_unlock(&mutex): libera el mutex.

#  ¿Por qué es importante?
Cuando múltiples procesos llaman a read() o write() al mismo tiempo, el mutex garantiza que el acceso a la FIFO sea atómico y sin condiciones de carrera.

