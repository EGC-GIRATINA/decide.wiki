# Giratina 16 - Visualización

## Resumen ejecutivo

## Descripción del sistema

## Visión global del proceso de desarrollo

## Entorno de desarrollo

## Gestión de incidencias
### Gestión de incidencias internas
Para la gestión de las incidencias internas se ha seguido lo escrito en el acta fundacional del grupo, ya que se elaboró alcanzando un consenso entre todos los miembros del equipo.

En el documento anterior queda recogido que, si existieran distintos puntos de opinión entre miembros del equipo respecto a un tema del trabajo, se optaría por una votación para llegar a un punto de acuerdo. En el desarrollo de la plataforma no se ha llegado en ningún momento a este punto, puesto que siempre se ha encontrado que las partes cedían o se ponían de acuerdo, prevaleciendo el trabajo grupal a la opinión individual.

Uno de estos casos se dio al principio del proyecto, cuando Antonio Picón Mora y Tomás Cabello López querían realizar la misma funcionalidad, ya que los dos tenían planteada una idea y su forma de hacerla. Esto se solucionó con gracias a que Tomás cedió y dejó que Antonio realizara dicha tarea, ya que al cursar asignaturas como Acceso Inteligente a la Información, tenía más control sobre Django y podría realizar otras tareas por plantear. Se acordó que, en caso de que Antonio tuviera algún problema con esta funcionalidad, él le ayudaría.

Otro punto que recoge el acta es sobre la no presencia a las reuniones de algún miembro de manera injustificada. Por suerte, la única reunión a la que faltó un miembro fue a la que se produjo con el resto del grupo Giratina. Esta ausencia estaba justificada por motivos laborales y se avisó previamente, lo que supuso que no sorprendiera su falta y las cosas que él quisiera comentar al resto de grupos fueran transmitidas por el resto de los miembros del equipo. 

Para la gestión de las incidencias se han empleado las issues de Github. Se estableció que deberían tener obligatoriamente el texto [INCIDENCIA] en su título para facilitar su identificación. Para las mismas se creó una columna de issues independiente llamada “Incidencias”. Se hizo especial hincapié en la asignación de éstas, puesto que se considera muy importante saber de quién es la responsabilidad solventarla. Por lo tanto, la asignación a un miembro del equipo de trabajo debería ser casi inmediata. Respecto a la descripción, se han añadido como un comentario en la issue en el que quede claro: qué sucede, qué debería suceder, cómo se accede a dicho error e información extra. En esta información extra se podrían añadir datos como la versión usada de los navegadores o alguna posible solución. Por último, se estableció como obligatorio adjuntar capturas de pantallas en las que se reflejen los problemas. Esto permitirá la identificación mucho más fácilmente. A la hora de realizar un commit que solvente dichas incidencias, se añadirá el código de la misma para que queden vinculados. Un ejemplo en el que se respetan todas estas instrucciones es el de la issue #49, que se puede consultar en el enlace a continuación: https://github.com/EGC-GIRATINA/decide/issues/49

### Gestión de incidencias externas
Para tratar el tema de las integraciones se realizó un documento común para todo el grupo de Giratina. El documento contaba con un apartado de petición en el que los demandantes lo tenían que rellenar con datos personales, como el nombre y el grupo al que pertenecía (por ejemplo: censo), y los datos o las cosas que creían necesarias de cara a la integración.

El grupo al que se le hacía la demanda, tras discutir entre ellos y tomar una decisión, tenían que responder rellenando el mismo documento los campos que le correspondían aceptando o rechazando la solicitud. También tendrían la posibilidad de rellenar un campo de otras observaciones en el que podrían reflejar los motivos del rechazo o alguna aclaración sobre la propuesta. 

El documento anexo1, hace referencia a esto también. En él, en concreto, habla de una petición del grupo de visualización solicitando al grupo de almacenamiento, el sexo, la ciudad y la edad de los votantes, y de como ellos aceptan la propuesta y optan por incluir en su aportación la IP del votante y la hora en la que vota. 
Dentro del repositorio cada grupo podría crear las issues que quisiera siempre y cuando estas siguieran el modelo establecido en las clases de teoría, en caso de afectar a otros grupos, ya que esto supondría una uniformidad dentro del proyecto a pesar de no tener unas plantillas preestablecidas en sí. Además de la asignación a al menos un miembro de ese equipo y el correspondiente aviso mediante un correo electrónico para poder solventar el problema cuanto antes. 
En todos los casos las issues creadas tendrán una label, en función del equipo que seas, la cual se usará a modo identificativo dentro del repositorio, y el nombre del equipo, entre corchetes, al principio del nombre de esta.


## Gestión del código fuente
La gestión del código fuente se ha realizado mediante la plataforma de control de versiones Git, y para el desarrollo se ha empleado la metodología GitFlow.

El repositorio es común para todos los módulos de trabajo de Giratina, por lo que es especialmente relevante establecer una jerarquía de ramas. Por debajo de `master` se encuentra una rama por módulo, que será empleada como nuestro `master`. Por debajo de ésta resulta especialmente relevante la rama `develop`, a partir de la cuál se crearán todas las ramas `feature-***`. 

En develop se han subido directamente algunos cambios necesarios para todo el mundo, como sería el bypass (commmit https://github.com/EGC-GIRATINA/decide/commit/c71a6e83170c345b4a4751eaf2907f1f7d7bd830) que permitiría empezar a trabajar la visualización con unos datos estáticos.

Como se ha mencionado antes, para cada funcionalidad del sistema de ha creado una rama con el patrón `feature-***`. En esta rama se realizaban los commits correspondientes para implementar la funcionalidad. A la hora de realizar un commit, se realizan cuando hay cambios significativos en el código (aunque la funcionalidad no esté acabada, que supongan cambios considerables). Un ejemplo de ésto es el commit https://github.com/EGC-GIRATINA/decide/commit/75c027e4e1f21a057d8967d301134169f24a336e. No obstante, en alguna ocasión ha sido necesario solventar algún problema que suponía pocas líneas de código. En estos casos, el commit se realizaba con un mensaje que comenzaba por 'Fix'. Un ejemplo de ésto es el commit https://github.com/EGC-GIRATINA/decide/commit/7550978fd3709edf686c4420c062ad4c2d56894b. Siempre que ha sido posible, se ha añadido el identificador de la issue a la que se refiere el commit en su título o en el cuerpo del mensaje. 

Una vez terminada la funcionalidad, se debe fusionar dicha rama con develop. Para ello se han realizado merges y pull requests. Un ejemplo de ésto es la pull request https://github.com/EGC-GIRATINA/decide/pull/43. En otros casos, para evitar daños en el código de la rama `develop`, se ha realizado un merge de `develop` a la rama en cuestión y, una vez solventados los conflictos, otro merge automático de la rama a `develop`



## Gestión de la construcción e integración continua

## Gestión de liberaciones, despliegue y entregas