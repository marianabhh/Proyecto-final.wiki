## Error de compilacion por uso incorrecto de macro en argumentos para class_create
Si este error aparece cercano a la linea 122, puede deberse a la version actual del sistema, en este caso sobre la siguiente linea
`// 4. Crea una clase para que aparezca en /sys/class
    mi_clase = class_create(THIS_MODULE, CLASS_NAME);`
Elimina el apartado de `THIS_MODULE,`


## Error al compilar test_device.sh por no encontrar el archivo
Este error se presenta debido a saltos de linea de Windows (CRLF) en vez de los de LINUX (LF). Para ello ejecutar de forma consecutiva los siguientes comandos:
* `dos2unix test_device.sh `
* `sudo apt-get install dos2unix`
* `#!/bin/bash`
Y luego proceder a compilar el archivo .sh de forma normal.