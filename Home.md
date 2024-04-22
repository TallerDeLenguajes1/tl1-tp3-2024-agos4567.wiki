
# ¿Qué es una wiki?
Las wikis son parte de los repositorios Gift, de manera que se pueden hacer cambios localmente y subirlos a tu repositorio mediante un flujo de trabajo de Git.

# ¿Para que suele usarse?
Se puede alojar documentación para tu repositorio en una wiki, para que otros puedan usar y colaborar con tu proyecto.

# Explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática.

La memoria estática tiene una duración fija, que se reserva y libera de forma automática. En contraste, la memoria dinámica se reserva de forma explícita y continúa existiendo hasta que sea liberada, generalmente por parte del programador. 

#  ¿Cuáles son las características de cada una?
### Memoria dinamica

* Define el tamaño del espacio de memoria necesario para un programa en tiempo de ejecución.

* El tamaño de los elementos puede cambiar durante la ejecución del programa.

* Almacena todos los elementos definidos con la palabra new en un programa.


* Las variables dinámicas son aquellas que crecen de tamaño o se reducen durante la ejecución de un programa.

* Estas se almacenan en un espacio de memoria llamado heap.

* El heap se localiza en la region de memoria que esta encima del stack


* La memoria dinámica se libera de dos formas:

* Explicita. El programador decide cuando un elemento debe ser eliminado de la memoria. El LP provee mecanismos para liberación de memoria.

* Implícita. El sistema decide que elementos deben ser eliminados para recuperar el espacio de memoria
* que ocupan. El sistema cuenta con un “recolector de basura”.


* En muchas ocasiones se necesitan estructuras que puedan cambiar de tamaño durante la ejecución del programa.

* Es posible disponer de un espacio de memoria arbitrario que dependa de información dinámica(disponible sólo en ejecución): Toda esa memoria que maneja es implementada por el programador cuando fuese necesario.


 

### Memoria estática
* Define la cantidad de memoria necesaria para un programa durante el tiempo de compilación.
* El tamaño no puede cambiar durante el tiempo de ejecución del programa.
* Algunos lenguajes de programación utilizan la palabra static para especificar elementos del programa que deben almacenarse en memoria estática.
Elementos que residen en memoria estática:
> codigo del programa.
> Las variables definidas en la sección del programa, las cuales pueden solo cambiar su contenido no su tamaño.
> Todas aquellas variables declaradas como estáticas en otras clases o módulos.
> Estos elementos se almacenan en direcciones fijas que son relocalizadas dependiendo de la dirección en donde el cargador las coloque para su ejecución.
> El tamaño de los objetos debe ser conocido en tiempo de compilación: no se puede trabajar con objetos de longitud variable.
> El tamaño de las variables se conoce en tiempo de compilación, esta información está incluida en el código objeto generado, por lo cual el proceso es muy eficiente
 

#  ¿En qué casos se debe usar cada una?
 El uso de memoria dinámica es necesario cuando no se sabe el numero exacto de datos/elementos a tratar, caso contrario el uso de memoria estática es conveniente cuando se sabe el numero exacto de datos/elementos a tratar. 


