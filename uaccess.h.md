## Funcionalidad

* Realizar transferencias seguras de datos entre el usuario y el kernel. 
* Proceso crucial debido a que, cualquier acceso a memoria de usuario desde el kernel debe validarse correctamente para evitar fallos de seguridad.



##  Su importancia

* Esta biblioteca permite implementar read() y write() para recibir datos del usuario o devolver información, de forma controlada.

* Evita que un puntero inválido en el espacio de usuario cause una falla del kernel.


## Documentación externa
* [Código fuente](https://android.googlesource.com/kernel/common/+/refs/heads/mirror-pa-android12-5.10-staging/include/linux/uaccess.h)