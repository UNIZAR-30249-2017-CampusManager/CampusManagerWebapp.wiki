# Entorno
Actualmente para una experiencia óptima se recomienda utilizar el IDE IntelliJ IDEA. Para ello se han proporcionado unas configuraciones ya hechas con el fin de facilitar la experiencia del programador y evitar fallos en el sistema.

## Pasos:
1. Copiar la carpeta [runConfigurations](https://github.com/UNIZAR-30249-2017-CampusManager/CampusManagerWebapp/tree/master/runConfigurations) dentro de la carpeta `.idea` del proyecto.
2.  1. Cuando se vaya a ejecutar el proyecto por primera vez o cuando se hayan añadido dependencias npm o bower, ejecutar la operación `Instalar dependencias`.
    1. Cuando se esté programando habitualmente, ejecutar la operación `Ejecutar Spring`.

## Otros trucos y consejos:
Para generar una API RESTful válida, es aconsejable que los objetos que serán devueltos en los controladores tengan un método toString() compatible con [JSON](http://www.json.org/). Para ello:
1. Ir al menú `Code` y luego `Generate...`.
1. Seleccionar `toString()`.
1. Seleccionar `Settings`.
1. En la pestaña `Templates` crear una nueva (botón `+`) con un nombre descriptivo como `JSON`.
1. Con la nueva `template` seleccionada, copiar y pegar el siguiente trozo de código en la ventana ([fuente y crédito](https://gist.github.com/jenslohmann/6a01ef23f80687549d0f)):
    ```
    public java.lang.String toString() {
    #if ( $members.size() > 0 )
    #set ( $i = 0 )
        return "{\"_class\":\"$classname\", " +
    #foreach( $member in $members )
    #set ( $i = $i + 1 )
    #if ( $i == $members.size() )
    #set ( $postfix = "+" )
    #else
    #set ( $postfix = "+ "", "" + " )
    #end
    #if ( $member.collection )
        "\"$member.name\":" + ($member.accessor == null ? "null" : java.util.Arrays.toString($member.accessor .toArray())) $postfix
    #elseif ( $member.objectArray )
        "\"$member.name\":" + java.util.Arrays.toString($member.accessor) $postfix
    #elseif ( $member.primitiveArray )
        "\"$member.name\":" + java.util.Arrays.toString($member.accessor) $postfix
    #elseif ( $member.object )
        #if ($member.typeQualifiedName.contains("java.lang"))
        "\"$member.name\":" + ($member.accessor == null ? "null" : "\"" + $member.accessor + "\"" ) $postfix
        #else
        "\"$member.name\":" + ($member.accessor == null ? "null" : $member.accessor ) $postfix
        #end
    #else
        "\"$member.name\":\"" + $member.accessor + "\"" $postfix
    #end
    #end
        "}";
    #else
        return "{\"_class\":\"$classname\"}";
    #end
    }
1. Seleccionar `OK` y asegurarse que en el desplegable está marcada la nueva `template`.
1. Seleccionar los campos a partir de los cuales se quiere generar el JSON y seleccionar `OK`.