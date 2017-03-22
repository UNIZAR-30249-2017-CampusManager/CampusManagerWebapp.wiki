# F.A.Q. (Frequently Asked Questions)
1. Si al acceder a la página del proyecto: <http://campusmanagerunizar.herokuapp.com/> la página tarda mucho en cargar, esto se debe que al ser una cuenta de Heroku gratuita, si el servidor lleva más de 30 minutos sin recibir peticiones pasa a un estado de `suspensión`, y la próxima petición que le lleve acarrea que se tiene que volver a iniciar. Es por eso que el primer inicio tarda tanto si está mucho tiempo sin ser accedido. Peticiones consiguientes deberían ser instantáneas.
1. Si por algún motivo se tuviese que borrar la configuración de `node` o `bower` en el proyecto, borrar los siguientes directorios:
    1. `node_modules`
    1. `node`
    1. `src/main/resources/static/bower_components`
1. Para eliminar los ficheros temporales que se están usando para ejecutar el proyecto, por ejemplo para limpiar todos los ficheros temporales e iniciar una nueva ejecución limpia, ejecutar la operación de maven `clean`.

> Nota: No es recomendable utilizar la operación de maven `clean` con frecuencia cuando se quiera ejecutar el proyecto ya que podría llevar cierto tiempo.