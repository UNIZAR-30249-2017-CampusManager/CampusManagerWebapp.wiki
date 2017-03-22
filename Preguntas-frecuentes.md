# F.A.Q. (Frequently Asked Questions)
1. Si por algún motivo se tuviese que borrar la configuración de `node` o `bower` en el proyecto, borrar los siguientes directorios:
    1. `node_modules`
    1. `node`
    1. `src/main/resources/static/bower_components`
1. Para eliminar los ficheros temporales que se están usando para ejecutar el proyecto, por ejemplo para limpiar todos los ficheros temporales e iniciar una nueva ejecución limpia, ejecutar la operación de maven `clean`.

> Nota: No es recomendable utilizar la operación de maven `clean` con frecuencia cuando se quiera ejecutar el proyecto ya que podría llevar cierto tiempo.