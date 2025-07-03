## Error de compilacion por uso incorrecto de macro en argumentos para class_create
Si este error aparece cercano a la linea 122, puede deberse a la version actual del sistema, en este caso sobre la siguiente linea
`// 4. Crea una clase para que aparezca en /sys/class
    mi_clase = class_create(THIS_MODULE, CLASS_NAME);`
Elimina el apartado de `THIS_MODULE,`



