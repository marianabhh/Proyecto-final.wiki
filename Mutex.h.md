## Funcionalidad
* Contiene las herramientas para manejar exclusión mutua (mutex) dentro del kernel. 
* Permite proteger secciones críticas del código, especialmente en entornos concurrentes.

En este proyecto, donde varias operaciones (como read() y write()) pueden acceder simultáneamente al mismo recurso compartido (la FIFO), es esencial evitar condiciones de carrera o corrupción de datos.


##  Su importancia
* Evita inconsistencias en los datos cuando múltiples procesos acceden al dispositivo al mismo tiempo.
* Aumenta la estabilidad y seguridad del módulo.
* Permite evitar comportamiento inesperado, incluyendo pérdida de datos o bloqueos.

## Documentacion externa
* [Manual y descripciones](https://docs.kernel.org/locking/mutex-design.html)

* [Relacion entre mutexes y bloqueo del kernel](https://docs.kernel.org/locking/locktypes.html)

* [Guia Didactica](https://0xax.gitbooks.io/linux-insides/content/SyncPrim/linux-sync-4.html)






