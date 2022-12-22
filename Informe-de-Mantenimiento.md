# Análisis de impacto para posibles cambios

Tras generar los informes de mantenimiento con los plugins proporcionados, hemos obtenido los siguientes resultados:

* **CPD**. No se ha encontrado ningún problema de código duplicado.
* **PMD**. No se ha encontrado ningún problema de tipo PMD.
* **FindBugs**. Se ha encontrado un _bug_ en la clase _Main_ con prioridad alta, debido a que se realiza conversión de _String_ a _bytes_ (o al revés) y se presupone que la codificación en la plataforma en la que se ejecuta el programa es compatible.
* **Checkstyle**. Se han encontrado 168 errores de estilo, principalmente por:
    * Falta de comentarios en estilo _Javadoc_.
	* Líneas demasiado largas.
	* Falta de espacios alrededor de operandos.
	* Problemas de números mágicos.
	* Problemas en el nombre del paquete
	* Campos ocultados por parámetros con el mismo nombre.
	* Más errores varios de estilo.

Estudiando el impacto de los posibles cambios anteriormente mencionados, podemos decir que el _bug_ encontrado por FindBugs tiene un mayor impacto porque conlleva cambiar una funcionalidad importante del programa, mientras que los demás cambios son sólo de estilo o documentación, por lo que no implican cambios tan sustanciales en el código.

# Criterio de prioridad

Para determinar la prioridad de los cambios a realizar, utilizaremos el siguiente criterio:

* Si el informe de mantenimiento del plugin correspondiente nos informa de que tiene una criticidad alta, este también tendrá una prioridad alta.
* Si, en cambio, no nos informa de la criticidad (como Checkstyle), tendrán una prioridad mayor los que repercutan directamente en la eficiencia del programador, es decir, los que tengan que ver con la documentación del código (comentarios).
* Finalmente, tendrán una prioridad menor los que tengan que ver únicamente con el estilo del código.

Por tanto, la asignación de prioridades será la siguiente:

* Prioridad alta: bug de codificación (FindBugs).
* Prioridad media: falta de comentarios en estilo _Javadoc_.
* Prioridad baja: descubiertos por PMD y Checkstyle.
    * Líneas demasiado largas.
	* Falta de espacios alrededor de operandos.
	* Campos ocultados por parámetros con el mismo nombre.
	* Problemas de números mágicos.
    * Más errores varios de estilo.

# Análisis de viabilidad

Por ser una aplicación muy pequeña y, por tanto, con unos errores tan ligeros, la mayoría (si no todos) los cambios son viables. Sin embargo, hemos decidido que no realizaremos los siguientes cambios:

* El nombre del paquete comienza por mayúsculas, y debe empezar por minúscula (se incluye en el anterior apartado en "Más errores varios de estilo"). No realizaremos este cambio ya que tenemos que cambiar tanto el nombre del paquete, las referencias a él en las clases, el nombre del artefacto de Maven para que coincida... Consideramos que este cambio no aporta mucho a la mantenibilidad de este código comparándolo con el tiempo invertido en solventarlo.
* Campos ocultados por parámetros con el mismo nombre. Esto se refiere a que tanto los atributos como los parámetros de los distintos métodos de la clase se llaman igual. Sin embargo, ya marcamos la diferencia con la palabra reservada _this_, con lo que los beneficios respecto al tiempo de cambiarlo son muy pocos.
* Problemas de números mágicos. Este cambio no lo realizaremos ya que la mayoría de valores no se van a volver a usar por lo tanto creemos que no es necesario declaralos como constantes.

Somos conscientes de que todos estos cambios son perfectamente viables en un proyecto real. Sin embargo, con el fin de mostrar que podemos decidir qué cambios realizar y cuáles no sobre un conjunto de ellos, hemos descartado algunos de ellos.

# Asignación de cambios

Hemos decidido asignar los cambios a los desarrolladores de la siguiente manera:

* Angel Luis:
	* Falta de espacios alrededor de operandos.
	* Líneas demasiado largas.

* Ana:
    * Bug de codificación (FindBugs).
    * Comentarios en estilo _Javadoc_.

# Plan de cambios

Para realizar los cambios, lo haremos de manera en que cada desarrollador trabajará en una rama propia. Así, cada uno trabajará en paralelo con sus cambios y no de manera secuencial, ya que al ser un código tan corto y que cada uno de los cambios se refiere a líneas distintas creemos que no habrá conflictos o, si los hay, al hacer el _merge_ correspondiente se podrán resolver rápidamente por ser tan simple el código.

La fecha de inicio será (en caso de aprobarse) hoy día 22/12, y la de finalización este mismo día 22/12, por lo que todos los _issues_ creados tendrán estas fechas de finalización en un comentario.
Esto se debe a que los cambios necesarios no son demasiado grandes y se podrán realizar en el mismo día sin problema.
