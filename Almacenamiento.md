
# Giratina-Almacenamiento

* Grupo: 2 (Tarde)
* ID de opera: 163
* Milestone: M4
* Asignatura: Evolución y gestión de la configuración
* Curso escolar: 2019/2020

## Miembros del equipo

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges
* Gonzalo Trabado García (abandonó en diciembre)

## Enlaces de interés

* [Repositorio de codigo](https://github.com/EGC-GIRATINA/decide/wiki/Almacenamiento#diario-del-equipo)
* [Sistema desplegado](https://decide-giratina-almacenamiento.herokuapp.com)
* [Diario de equipo](https://github.com/EGC-GIRATINA/decide/wiki/Almacenamiento#diario-del-equipo)

## Diario del equipo

### [Acta 1   10-11-2019](https://github.com/egc-giratina/decide/wiki/Almacenamiento#acta1)

1. Asistentes en la primera reunión

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges
* Gonzalo Trabado García

2. Puntos de importancia y/o acuerdos

**2. 1. Creación del acta fundacional.**

Ángel González crea un primer esbozo del acta fundacional para mostrarlo y retocar y/o cambiar según la opinión del grupo.  Luego de discutirlo durante unos 30 minutos se llega al consenso en los puntos de conflicto y se establece una acta fundacional final. Esta acta nos permitirá actuar en consecuencia de posibles conflictos o problemas que nos surjan a lo largo del desarrollo del trabajo. Todos los miembros del equipo han firmado en representación de su consentimiento y acuerdo.

**2. 2. Posibles puntos (issues) de interés.**

Aprovechando el estar presentes los 6 integrantes del grupo aprovechamos para revisar los issues propuestos, para identificar posibles puntos de interés o objetivos a cumplir.

### [Acta 2  13-11-2019](https://github.com/egc-giratina/decide/wiki/Almacenamiento#acta2)

1. Asistentes en la primera reunión

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges


2. Puntos de importancia y/o acuerdos

**2. 1. Encuentro con los otros equipos de Giratina**

Pequeña reunión informal con los miembros de los otros equipos de Giratina para hablar de posibles integraciones e intenciones de cambios en sus módulos.

**2. 2. Formación de equipo**

Se aprovecha el final de la reunión para hablar sobre la formación de 3 subgrupos de trabajo de dos personas para facilitar la comunicación. Se crearán 3 branch para cada equipo y estos al terminar harán un merge con la branch de Almacenamiento. Puesto que no existirá finalmente ninguna integración con otros equipos no hará falta un merge con la rama principal del proyecto creada para esa finalidad.

**2.3. Elección de issues a trabajar**

Cada sub-equipo escoge uno o más issues de los hablados en la 1ra Reunión punto 2.

### [Acta 3   17-12-2019](https://github.com/egc-giratina/decide/wiki/Almacenamiento#acta3)

1. Asistentes 

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges

2. Puntos de importancia y/o acuerdos

**2. 1. Primera propuesta de integración.**

El equipo de visualización nos manda una propuesta de integración ([Anexo 1](https://drive.google.com/open?id=1rJDNDgngi6zmr_GXgaQIlcC9zv-8w5bT)), que sopesamos entre todo nuestro equipo y finalmente comprobamos que tenemos que pedir integración con votación para poder ofrecer lo que nos piden. Al final de la reunión mandamos la propuesta a votación. 

**2. 2. Abandono de Gonzalo.**

El integrante del equipo Gonzalo Trabado García abandona el grupo puesto que aprueba el examen de recuperacion de diciembre (no estábamos al corriente de su situación). Por lo que nos vemos obligados a reestructurar un poco el reparto de trabajo y el volumen de este.

### [Acta 4    2-1-2020](https://github.com/egc-giratina/decide/wiki/Almacenamiento#acta4)

1. Asistentes 

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges

2. Puntos de importancia y/o acuerdos

**2.1: Anulación de integración.**

Tras pedir a Cabina que se nos pasara nuevos datos en el voto estos (pasado mucho tiempo…) nos contestaron que la dependencia no caía solo en Votación, que también se veía implicado el módulo de Cabina, por lo que finalmente desechamos la idea de la integración. Se adjunta la respuesta que se dio al equipo de Visualización al recibir la respuesta de Votación ([Anexo 2](https://drive.google.com/open?id=1muxN5fGCG9NnPHhMwh-ghKw_PUgAqOPR))

### [Acta 5   8-1-2020](https://github.com/egc-giratina/decide/wiki/Almacenamiento#acta5)

1. Asistentes 

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges

2. Puntos de importancia y/o acuerdos

**2.  1. Comprobación del avance del proyecto.**

Quedamos los 3 subgrupos para mostrarnos y explicarnos con detalle la situación del trabajo realizado de cada issue.

**2.  2. M4**

Se acuerda presentar el trabajo en el Milestone 4, puesto que para el Milestone 3 no teníamos suficientemente avanzado el proyecto.

**2.  3. Organización de fechas**
Se establecen unas fechas límites para terminar las funcionalidades, los merges y la documentación.

# Documentación del proyecto

## Resumen ejecutivo

### Indicadores del proyecto

### Integración con otros equipos

## Descripción del sistema

Hemos sido los encargados de implementar las soluciones a algunos de los “issues” presentados en el proyecto original de decide en el módulo de almacenamiento en la organización Giratina.
Nuestras cambios sobre la primera versión han sido:

* Crear una página de inicio para presentar nuestro equipo
* Migrar la base de datos, de postgresql a mongodb 
* Realización automática de backups
* Panel de votos con formato distinto y mostrando información extra obtenida como:
  * El tiempo en que se ha votado
  * El sexo del votante
  * La edad del votante
  * La dirección ip desde la que se ha votado
  * La ciudad desde donde se ha votado
* Editar el voto por el mismo votante

En las primeras semanas tuvimos algunos problemas en utilizar de manera correcta las tecnologías explicadas en las prácticas, ya que ninguno había trabajado anteriormente con ellas solo Git y un ligeramente con Python. Por lo que dedicamos bastante tiempo en investigar y aprender a manejarnos con ellas.
Una vez teníamos una base de conocimientos, analizamos el funcionamiento de la base de datos de la aplicación y como se guardaban los votos, ya que es lo que nos interesa para mejorar nuestro módulo.

A continuación se explicará con detalle las funcionalidades implementadas y el proceso que ha concurrido en el desarrollo de estas. 

**Creación de la página inicial**

Al iniciar la aplicación nos encontramos que la ruta vacía no tiene contenido, hay que acceder al admin directamente, y una vez dentro de este panel tenemos la opción de ir a “visit page” lo que nos llevaba a esa ruta vacía y nos seguía dando el mismo problema. Para solucionarlo se ha creado una página inicial en html utilizando css para la configuración de estilos, la cual contiene una breve presentación de nuestro módulo (integrantes y trabajo realizado) y botones con links para ver el trabajo hecho. Una vez creada solo se ha tenido que añadir la url en el caso de que la ruta no contenga nada y el fichero .html en la carpeta templates.

**Realización de backups**

Para hacer que las copias de seguridad se ejecuten de manera automática, al lanzarse el servidor se registra un cronograma de trabajo (cronjob) que establece los trabajos que han de ejecutarse cada X tiempo.

En primer lugar, en settings.py de decide/decide registramos el nombre del trabajo para diferenciarlo del resto (si hubiera más de uno), además de la frecuencia de trabajo que deseamos que tenga, y posteriormente en cualquier lugar establecemos una clase que tenga de nombre el trabajo que acabamos de crear, para poder enlazarlo y que los paquetes puedan localizarlo y lanzarlo.

Dentro de esta clase establecemos tiempos y frecuencia, además de extender a la lase Schedule, para poder hacer que se ejecute en el tiempo. Por último, dentro del método “do(self)”, escribimos la acción que queremos que haga este trabajo, en este caso, hacer copias de seguridad, lo cual indicamos de la siguiente manera:
`management.call_command(‘dbbackup’)`

Esto no es más que una llamada a este paquete que hemos instalado, como si lo ejecutáramos en una ventana del terminal.

Nada más ejecutarlo, se nos deposita un archivo de copia de seguridad en nuestra carpeta predefinida.

Este es el funcionamiento del sistema de copias de seguridad automatizado, y cómo se ha llevado a cabo.

**Modificación del panel de votos con nuevos campos**

Para poder añadir más atributos a los votos vimos que teníamos que modificar su modelo, para ello se añadieron estos nuevos campos en el fichero de modelo asignándoles un formato y un valor por defecto como que la ciudad fuese un campo de texto y su valor fuese Sevilla. Una vez tenemos esto se crean los archivos de migración para que los cambios que queremos hacer se apliquen a la base de datos que nos interesa, en este caso la de ‘store_vote’. Para que estos nuevos atributos no ocasionen ningún problema en la creación de un nuevo voto, puesto que no existe ninguna integración con otros módulos,  en el archivo de las vistas se han generado unos valores predefinidos y válidos para cada uno de ellos en el método ‘post’. 

En el archivo admin de nuestro módulo se ha modificado el modelo de administrador para que en el panel de los votos se puedan ver más campos de los que se mostraban anteriormente como la hora de votación, el sexo o la ip, una herramienta para filtrar según atributos de interés como el identificador, sexo y ciudad, y una opción para ordenar según sexo e ips.

**Modificación de votos por parte del usuario**

Al impedir votar más de una vez, nos dimos cuenta que para un usuario no era posible reeditar un voto. Es por esto que decidimos crear una template (changevote.html) en la que el usuario pudiera loguearse y acceder, mostrada por pantalla, a el total de votaciones en las que ha participado. Como el voto está encriptado, y no hemos considerado oportuno descifrarlo, esta información no se muestra en la template. Para que el usuario pueda modificar su voto se ha creado un link para cada votación en la que el usuario haya participado el cual nos redireccionará a la cabina de voto con la diferencia de que en la url estamos pasando una variable. Esta variable es completamente inofensiva, no tiene valor alguno que no sea informar a la página de booth que debe pasar esta variable junto con el voto a las “views” de “store”.

Una vez en la vista de store se coge la variable pasada por booth (será un 0 si viene de booth, o será 41 si viene de changevote), y mediante una sencilla comprobación, si esta es 41 dejaremos al usuario sobreescribir el voto cuantas veces quiera. 

Esta implementación está enfocada sobretodo para evitar posibles colapsos en el guardado a la base de datos en horas puntas de votaciones. Una correcta utilización de esta implementación sería, por ejemplo, solo permitir acceder a la template changevote 24h después de cerrar las votaciones, evitando así la carga adicional que pueda ocasionar el que un usuario esté votando más de una vez.

Creemos muy importante esta funcionalidad puesto que un usuario con malas intenciones podría crear un script de forma muy sencilla en la que se estuviera modificando el voto constantemente, lo que podría sobrecargar el sistema.

## Visión global del proceso de desarrollo

### Entorno de desarrollo

Todos los miembros de Devide-Giratina-Almacenamiento ha utilizado ha utilizado una propia máquina virtual con Ubuntu Desktop 18.04.3 LTS, para ello hemos usado la versión 6.1.2 de VirtualBox como software de virtualización. 

Se eligió esta opción ya que todos los miembros tenemos un equipo con Windows 10 como sistema operativo nativo excepto uno que tenia Mac OS.

Una vez instaladas las máquinas con Ubuntu, necesitamos instalar la versión 3.6 o superior de python y la versión 3 de pip, lo que nos permite la instalación y administración de paquetes de software hechos en Python. Los pasos para obtenerlo a través del terminal son:

`sudo apt update`

`sudo apt install python3 python3-pip`

Entre todos decidimos que la mejor manera de trabajar sería en local con entornos virtuales debido a que teníamos bastantes problemas con docker. Cuando se crean los entornos virtuales

Como IDE hemos usado la versión 1.41 de Visual Studio Code, ya que la mayoría de los integrantes lo habían usado anteriormente y es de fácil aprendizaje.

## Gestión de incidencias

### Gestión de incidencias internas

Previamente, en el acta de constitución, se establecieron puntos a tener en cuenta en lo que a las reuniones presenciales y la asistencia a clase se refiere. Casi todos los miembros del equipo asistieron a clases durante el periodo lectivo, y cuando no, fue por un motivo debidamente justificado (viaje por temas laborales, asuntos familiares de gran importancia o imposibilidad de poder desplazarse a la universidad por fuerzas de causa mayor). Al ser un número reducido de veces las cuales alguno de los miembros del equipo no ha podido asistir a clase o a alguna de las reuniones convocadas, ninguno de nosotros ha sido penalizado con una reducción en la nota final (en el acta de constitución viene recogido este dato). Recordamos que, reiteradas ausencias a reuniones o a clase, suponía una calificación de 0 en el trabajo, quedando en consenso entre todos los miembros del equipo cuando se redactó y firmó el acta de constitución.

Además, también dejamos constancia de cómo se han gestionado incidentes, disputas o discusiones dentro de nuestro propio equipo de trabajo. Cuando en nuestro equipo de trabajo surgieran varias soluciones a un problema o diferentes puntos de vista, opiniones o formas de hacer las cosas, se convocaría un debate para poder elegir de entre las opciones, la mejor, exponiendo las ventajas y desventajas de cada una, sopesándolas y al final terminar decantándose por la mejor en cuanto al ratio ventajas/desventajas.

Si aún así siguieran surgiendo dudas, se sometería a votación, prevaleciendo la opción o solución escogida por la mayoría de las personas (votando todos los integrantes).

Durante la ejecución de nuestro proyecto, no ha habido lugar a disputas, confrontaciones, o debates, ya que cuando se propusieron cambios (por ejemplo: terminar descartando la realización de la migración de postgres a mongodb por dificultad y falta de tiempo), se argumentaron debidamente (sopesando las ventajas y desventajas) y no hubo lugar a debates.

El único evento que ha escapado a nuestro control que únicamente hemos podido asimilarlo sin poder tomar medidas, ha sido la salida de uno de los miembros de nuestro equipo del grupo por haber aprobado la asignatura en la convocatoria extraordinaria de diciembre. Esto ha provocado, junto a la dificultad que conllevaba, que la migración de la base de datos a una no relacional no pudiera llevarse a cabo. La ejecución del proyecto tuvo que proseguir con un miembro menos en el equipo, si bien es cierto que salvo el apartado de la base de datos no relacional, el resto de áreas del proyecto no se vieron afectados (ya que el resto de miembros del equipo han estado presentes hasta el final, asimilando y haciéndose cargo de sus tareas).

Otro aspecto importante es cómo se han gestionado las incidencias dentro de GitHub. Cada uno de los miembros del equipo, ha registrado todas las incidencias, o “issues” en GitHub que tiene asignadas y en las que ha trabajado, para que tanto él como el resto del equipo podamos hacer seguimiento de sus labores y la del resto. Para hacer un seguimiento de las issues, hemos procedido de la siguiente manera:

* Cada miembro ha creado una incidencia dentro del apartado ISSUES de EGC-Giratina con el siguiente patrón: [MÓDULO][TIPO DE ISSUE] Descripción, dónde MÓDULO es ALMACENAMIENTO (por tener nosotros este módulo asignado), TIPO DE ISSUE puede ser DOCUMENTACION o IMPLEMENTACIÓN (dependiendo de si se desea redactar documentación o desarrollar una funcionalidad o modificar el código de la aplicación). Después, en “Descripción”, se añade un título (breve, de no más de 70 caracteres preferiblemente) para poder identificar la issue y conocer el objetivo de la misma.

* Para identificar correctamente a la persona encargada y poder clasificar la issue, en el momento de la creación, en la columna de la derecha, es imperativo designar la persona encargada de llevar a cabo esa incidencia, además de establecer el proyecto al que pertenece (y destacarla así del resto), junto a unas etiquetas (para poder filtrar, agrupar y ordenar las distintas issues que se acaben creando, ya que incluso en el apartado de “ISSUES” de GitHub se pueden visualizar las de otros miembros del equipo.

* En el apartado de la descripción, se añade información relevante para poder conocer en qué consiste la incidencia en profundidad (su objetivo y los pasos a seguir, si procede). Es importante para poder poner en contexto tanto al propio creador de la incidencia como al resto de personas que la puedan ver, para poder situarlas.

  * Un ejemplo de incidencia creada por nuestro equipo es la número 84: https://github.com/EGC-GIRATINA/decide/issues/84. En esta incidencia puede comprobarse que se respeta el patrón del título, su longitud, se añaden etiquetas, se designa a la persona encargada de realizarla, se vincula un proyecto y se añade una descripción útil.

* Por último, para poder determinar el avance de una incidencia, en la sección de comentarios de cada una de ellas, se irá añadiendo información que se considere relevante, como un avance importante, ir actualizando el estado de la tarea (si la incidencia tiene varios apartados y se termina uno, comentarlo para que se tenga en cuenta).

Además, los comentarios permiten interactuar y colaborar con más gente, por lo que es muy útil para solicitar soporte a otros miembros del equipo o incluso a gente de otros proyectos.

En la sección de “Projects” del repositorio se puede hacer seguimiento de todas las incidencias pertenecientes a nuestro módulo. Allí aparecen a modo de “tarjetas”, y se pueden ver cuáles han sido terminadas, cuáles están aún pendientes de realizarse, y cuáles están en proceso o se están haciendo.

### Gestión de incidencias externas

Para poder afrontar incidencias con otros grupos (es decir, las resultantes de alguna integración o de trabajo conjunto con otros equipos), primero se registrará la incidencia en cuestión con el siguiente documento, una plantilla redactada, puesta en común y aprobada por todos los grupos: ([Anexo 1](https://drive.google.com/open?id=1rJDNDgngi6zmr_GXgaQIlcC9zv-8w5bT)).

En ella se especifican los cambios o la solicitud, el grupo demandante, el grupo al que se le demandan los cambios, si se acepta o no la solicitud del cambio, qué se desea cambiar (o qué se solicita) y el porqué.

Para que una incidencia pueda ser gestionada (es decir, que sea aceptada), la solicitud ha de estar debidamente cumplimentada y justificada, ya que es tiempo adicional de trabajo que supone al equipo al que se le piden los cambios.

De manera similar a las incidencias internas, cuando se acuerde con un equipo hacer una modificación, el equipo encargado de realizar los desarrollos incluirá una incidencia nueva en GitHub siguiendo el esquema que hemos propuesto y establecido arriba (en el caso en el que seamos nosotros los que tengamos que hacer algún tipo de desarrollo). Esto es así para homogeneizar todas las incidencias que se abran, y facilitar su lectura y comprensión.

En un principio, nuestro grupo iba a realizar integración con el resto de los módulos (censo, votación y visualización), y recibimos una petición por parte de visualización de ampliar contenido añadiendo más campos en la base de datos para poder guardar información adicional en cada voto, y así poder mostrarla. Para nosotros poder almacenar esa información, votación debía de estar de acuerdo, ya que son parámetros adicionales que han de contemplar a la hora de realizar la votación. Enviamos una petición (solicitud siguiendo la plantilla mencionada anteriormente) a votación, pero se rechazó la propuesta, por lo que no pudimos realizar esta integración con estos módulos.

Posteriormente, se decidió no realizar integración con ningún grupo, pues ya se aproximaban las fechas de los entregables, y el realizar una integración con otros equipos suponía un riesgo de cara a la estabilidad del proyecto, además de aumentar la carga de trabajo de manera considerable. En resumen: por falta de tiempo posterior a la denegación de la solicitud de cambio por parte de votación, se decidió no hacer integración con ningún grupo.

Para agilizar la comunicación entre equipos y también ir actualizando a todos los miembros periódicamente con el estado de las peticiones y de los desarrollos, se decidió al comienzo de los desarrollos el crear un grupo en Telegram (aplicación de mensajería). En dicho grupo se han ido colgando las plantillas utilizadas, información relevante al estado de los desarrollos y se han iniciado las peticiones de cambio (que después han sido o aprobadas o denegadas).

Con este plan de gestiones de incidencias hemos conseguido redactarlas, hacerles seguimiento y finalizarlas de manera fácil, sencilla y rápida. Además, al haberla puesto en común entre todos los miembros, ha sido rápidamente utilizada por todos, ya que cada uno de nosotros hemos aportado ideas que han resultado en un enriquecimiento de la información que se incluía en cada incidencia, tanto interna como externa.

## Gestión del código fuente

En lo referente a la gestión del código fuente, la herramienta utilizada junto al resto de equipos, ha sido GitHub (https://github.com/), ya que nos permite gestionar código de manera eficiente entre muchas personas y equipos, que es el objetivo que perseguíamos todos.

**Usage model del repositorio**

Para gestionar nuestro proyecto, hicimos un “fork” del proyecto base, EGCETSII decide (https://github.com/EGCETSII/decide), y lo renombramos a EGC-Giratina decide (https://github.com/EGC-GIRATINA/decide). Ese es el proyecto base sobre el que todo Giratina trabajará y realizará las modificaciones pertinentes para que su software cumpla con las especificaciones propuestas por cada grupo.

En lo que a la gestión del repositorio se refiere, el grupo Giratina ha optado por, del fork principal (EGC-Giratina), cada grupo (censo, votación, visualización y almacenamiento) crear una rama donde cada grupo trabajará. El criterio sobre el que cada grupo trabajará internamente, lo decide cada uno de ellos en privado, pero la gestión del repositorio, al ser un elemento global, en común con todos, se decidió al principio, acordando entre todos cómo se iba a gestionar, ya que, al ser tantos grupos, es necesario especificar un orden a seguir para la publicación de cada una de las partes y reflejarlas en el proyecto final.

Al final del proyecto, cada grupo hará un merge de su rama con el proyecto base para así aplicar los cambios que ha realizado (mejoras incorporadas, correcciones sobre el código ya existente… Aquello que el grupo haya desarrollado o cambiado), solicitando antes un pull request, que deberá ser aceptada. Esto se ha establecido así al inicio del proyecto. En cada rama, los grupos establecieron su criterio propio para llevar a cabo su trabajo. Entre ellas destacamos dos: cada miembro del equipo hace un commit cuando quiera, alterando el código fuente de manera desordenada en la rama principal de su grupo, o cada miembro extiende una rama de la rama de su grupo (es decir, si nosotros somos almacenamiento, tendremos una rama que extiende del repositorio Giratina llamada “almacenamiento”, cada integrante de nuestro grupo extiende una rama de “almacenamiento” para aplicar sus cambios y trabajar al ritmo que desee, afectando el funcionamiento de su rama únicamente, dejando el resto sin alterar. Como ejemplo, tenemos la rama “almacenamiento-backup”, que es la rama que contiene los datos necesarios para que la plataforma pueda realizar copias de seguridad de la base de datos, pero no contiene los datos de la página de inicio, por ejemplo.

La rama principal de nuestro módulo es la siguiente:

* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento

Y las subramas que cuelgan de dicha rama, las siguientes:
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_backup
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_bd
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_bkp
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_mongo_luis
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_panel_roger
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_panel
* https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_travis

Al final del proyecto, cada uno de nuestros miembros pedirá un pull request para la rama principal de almacenamiento, y posteriormente se hará un merge de la rama almacenamiento con el proyecto EGC-Giratina (a la rama master2).

Se optó por esta solución, ya que permite que cada miembro del equipo gestione su parte del trabajo de manera autónoma y pueda hacer commits cuando desee sin necesidad de realizar peticiones o de estar pendiente de los merges y de vigilar que no se pisa el código con otros compañeros, si bien es cierto que al final, cuando se tenga que hacer un merge de cada subrama de “almacenamiento” a la principal, la revisión que se tenga que hacer será mayor (y lo mismo de las subramas de EGC-Giratina (censo, visualización, almacenamiento y votación). Realizamos un balance tanto entre los distintos grupos como dentro de nuestro propio grupo, y determinamos que de esta forma se ahorra tiempo y esfuerzo, ya que hay que estar pendientes únicamente de 2 merges: de las subramas de cada módulo, y de las ramas de cada módulo.

**Guia de commits**

Como se ha explicado anteriormente, cada uno de los miembros de nuestro equipo que trabajen en una mejora o en un desarrollo que implique modificación de código, tendrá una rama que extienda a la rama de nuestro módulo (“almacenamiento”). En dichas ramas se podrán hacer las modificaciones que se deseen, siempre atendiendo a un patrón que vamos a detallar a continuación:

Para cada commit que se realice, cada miembro del equipo subirá los archivos que haya modificado a su rama. No hay límite del número de commits que un miembro del equipo puede hacer a SU RAMA, pero NUNCA hará un commit a una rama que no sea la suya, ya que todo cambio ha de verse reflejado en su rama para poder hacer un correcto seguimiento de los cambios. Tampoco se puede cambiar de rama a mitad del proyecto, o cambiarle el nombre. Ha de seguir con la rama inicialmente establecida hasta el final.

Cada miembro del equipo tiene una rama que extiende a “almacenamiento” con el siguiente patrón de nombre: “almacenamiento-nombremod”, donde “nombremod” es el nombre de la modificación que se va a realizar, en tres palabras como máximo, separadas por una barra baja ( _ ). Esto se ha hecho así para identificar nuestras ramas fácilmente dentro del repositorio Giratina, además de para simplificar la nomenclatura y de ayudarnos a recordar mejor el nombre de las ramas que se vayan creando.

Los commits se han realizado bajo el terminal de Linux Ubuntu, ya que todos los miembros del equipo disponían de ordenador con máquinas virtuales operativas.

El software empleado para realizar las modificaciones en el código (y, en general, de desarrollar el proyecto) ha sido Visual Studio (esto se explicará más en detalle en el apartado siguiente).

Por ejemplo, en el caso de la creación del panel, tenemos la siguiente rama: “almacenamiento-panel”:https://github.com/EGC-GIRATINA/decide/commits/almacenamiento_panel_roger , donde nuestro compañero Roger ha ido realizando las modificaciones del código necesarias para llevar a cabo su tarea.

En cada una de las ramas, se han hecho diversos commits para alterar o añadir código. Para realizar dichos commits, se ha atendido al siguiente procedimiento:

Cuando alguno de los miembros de nuestro equipo se disponga a subir código, realizará un commit desde su máquina e indicará un mensaje que sintetice las modificaciones que está tratando de aplicar.

Dicho mensaje consta de un título que no puede superar los 90 caracteres de longitud, para facilitar su lectura, indicando el motivo del commit. Además, se ofrecerá la posibilidad de incluir una descripción para que tanto los integrantes de nuestro grupo como otras personas puedan ver el motivo de dichas modificaciones más en profundidad (y explicar el resultado obtenido tras hacerlo).

Como ejemplo, tenemos el commit realizado por Roger: https://github.com/EGC-GIRATINA/decide/commit/d59f57636214a8dad7dfbe8fd213fa7a9d5a5b47 . En dicho commit aparece el título, que no supera los 60 caracteres de longitud con lo que se ha realizado, y una descripción para detallar qué se ha conseguido con el commit. Además, pueden verse las líneas que se han añadido, eliminado y modificado con respecto a los archivos originales.

Otro commit que respeta estas guías es el realizado por Ángel, en su rama “almacenamiento_backup”, dedicada a la copia de seguridad de la base de datos: https://github.com/EGC-GIRATINA/decide/commit/80be5c2ff374962ecf7cabf5ba8de6bb4a3ebd91 . En este commit, se muestra un título, indicando además el módulo al que pertenece el commit que se está haciendo, y la funcionalidad en cuestión (backup). En el propio título se indica la finalidad de este commit, es por eso que la descripción en este caso no ha sido necesaria (la descripción se utiliza por si se excede la longitud de 60 caracteres en el título y no se ha logrado describir todo lo implementado o realizado en el commit).

El tercer y último commit que mostramos es de otra rama, “almacenamiento_travis”, de nuestro compañero David, que también respeta las guías inicialmente establecidas: https://github.com/EGC-GIRATINA/decide/commit/ba9d5f9cf168e18b3cc5274ae69240a6fc597326 . Aquí, de manera idéntica al commit de Roger, se incluye tanto un título como una descripción, indicando el motivo del commit. Como esta rama se ha dedicado al desarrollo y prueba de mongoDB, queda reflejado que se trata de una prueba de despliegue de mongoDB en Travis.

Cabe destacar que las guías diseñadas para estos commits fueron acordadas entre todos los miembros del equipo antes de empezar con los desarrollos. Se ha intentado en la medida de lo posible seguir estas pautas acordadas entre todo el equipo, y en todos los commits realizados, se han respetado.

El haber seguido estas pautas en la realización de los commits ha permitido homogeneizar la subida de contenido al proyecto por parte de nuestro equipo, además de facilitarla (al hacerlo de esta forma de manera reiterada, ya con un nº avanzado de commits, se iba ganando soltura con los comandos y la metodología a aplicar). Además, ha hecho que se suba contenido de forma periódica a la plataforma, por lo que, ante un evento de corte de luz o pérdida de datos, no se hubieran producido grandes pérdidas, que es otra de las razones por la que optamos por establecer un orden a la hora de hacer los commits, además de hacer hincapié en realizarlos frecuentemente.

## Gestión de la contrucción e integración continua








