# Giratina 16 - Visualización

* Grupo: 2
* ID de opera: 156
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone: M3

## Miembros del equipo
* Cabello López, Tomás (Asistencia)
* Esteban Castrillo, Álvaro (Asistencia)
* León González, Anastasio Rafael (Asistencia)
* Martín Gómez, Santiago (Intermedio)
* Muñiz Peña, José Manuel (Organización)
* Picón Mora, Antonio (Asistencia)

## Enlaces de interés
* [Repositorio de código](https://github.com/EGC-GIRATINA/decide.git)
* [Sistema desplegado](https://giratina-visualizacion.herokuapp.com/welcome/)
* [Acta fundacional](https://drive.google.com/file/d/1b1SAN0x16AVMrveRFupLTP7H46QW5Zoc/view?usp=sharing)


## Actas de reuniones

### Acta 2019-01
**1. Asistentes**
* Tomás Cabello López  
* Álvaro Esteban Castrillo
* Anastasio Rafael León González
* Santiago Martín Gómez 
* José Manuel Muñiz Peña 
* Antonio Picón Mora.

**2. Acuerdos tomados**

_A. Acuerdo 2019-01-01: Redacción del acta fundacional._

Entre todos los miembros del grupo se crea un acta fundacional, la cual servirá como norma interna del grupo para tratar las incidencias que puedan aparecer. Todos los integrantes del grupo firman dando su consentimiento y su total de acuerdo con el tema.

### Acta 2019-02
**1. Asistentes**
* Tomás Cabello López  
* Álvaro Esteban Castrillo
* Anastasio Rafael León González
* Santiago Martín Gómez 
* José Manuel Muñiz Peña 
* Antonio Picón Mora.

**2.Acuerdos tomados**

_a. Encuentro con los otros miembros del resto del equipo._

Quedamos con los otros miembros del equipo de cara a conocernos y plantearnos de forma informal posibles integraciones y cambios de cara al futuro.

### Acta 2019-03

**1. Asistentes**
* Tomás Cabello López  
* Álvaro Esteban Castrillo
* Santiago Martín Gómez 
* José Manuel Muñiz Peña 
* Antonio Picón Mora.
 
**2.Acuerdos tomados**

_a. Acuerdo 2019-03-01: Redacción del acuerdo formal de integración._

Se toma la de decisión de en qué parte integrarnos con el resto de los grupos. Se envía un documento por correo a los miembros de almacenamiento que es con quien tenemos la intención de integrarnos.
Se adjunta un documento con toda la información y con la aceptación a nuestra propuesta. ([Anexo 1](https://drive.google.com/file/d/1ydnNL7S9myFsGvEFaFAsU1JrjR4lKReW/view?usp=sharing))

### Acta 2019-04
**1. Asistentes**
* Tomás Cabello López  
* Álvaro Esteban Castrillo
* Anastasio Rafael León González
* Santiago Martín Gómez 
* José Manuel Muñiz Peña 
* Antonio Picón Mora.
 
**2.Acuerdos tomados**

_a. Acuerdo 2020-04-01: Solución al rechazo de última hora a la integración del otro grupo._

Tras cambiar de parecer el grupo con el que queríamos integrarnos y no proporcionarnos los datos que habíamos pactado se intentará asumir esa parte del proyecto entre los miembros del equipo. Se adjunta el documento en el que se ve el rechazo por parte del otro grupo. ([Anexo 2](https://drive.google.com/file/d/1XI45OVo0-lwvp3-_Dz90uy-vrp9l-Yt0/view?usp=sharing))

# Documentación del proyecto


## Resumen ejecutivo

El trabajo realizado se divide en 3 partes, la actualización de la página de inicio en el que se le añadirán botones para poder acceder a las diferentes votaciones, un botón que incluye una lista de todas las votaciones. Para ello se ha usado la tecnología Bootstrap. De esta primera parte se ha encargado, José Manuel Muñiz Peña. 
Una de las otras partes del proyecto que las personas tengan la posibilidad de saber los resultados de las votaciones a partir de la plataforma Telegram, una red social principalmente para chatear. Esta parte está realizada por Álvaro Esteban Castrillo y Tomás Cabello López. Se ha utilizado un api llamada telegraph para la generación de un mensaje que contenga los resultados de la encuesta y se puedan pasar por Telegram
La última parte del proyecto está realizada por Antonio Picón Mora y Santiago Martín Gómez. Esta está basada en el muestreo de gráficas en función de los resultados de las votaciones realizadas. Para realizar esta parte del proyecto se han usado las tecnologías de Ajax, Chart.js, Javascript y jQuery. Para la realización de esta parte lo que se ha hecho es tocar el modelo de usuario y sacar los datos nuevos y otros que ya estaban en la vista para que Antonio Picón y Santiago Martín puedan usarlos, como porcentaje del censo que ha participado, número de votos en cada opción, edad, región, estudios y profesión relacionados con el número de votantes que hay de cada uno.

### Indicadores del proyecto 

| Miembros del Equipo | Horas  |Commits | LoC | Incremento
| ------------- | ------------- | ------------- | ------------- | -------------  |
| Cabello López, Tomás    | 41| 8| 136| Compartir los resultados en distintas redes sociales, añadir atributos a la clase del modelo Usuario, añadir queries al controlador de visualizer para sacar datos de las votaciones, actualizar la vista visualizer para que se muestren los nuevos datos|
| Esteban Castrillo, Álvaro    | 39 | 11 | 102 | Creación de canal en Telegram con envío automático de resultados e integración con travis y heroku |
| León González, Anastasio Rafael     | 25| 5| 46 | Descarga de resultados en PDF |
| Martín Gómez, Santiago    | 37| 3| 136| Realización de gráficas|
| Muñiz Peña, José Manuel     | 42  | 11 | 485 | Acceso a las votaciones, página de inicio y estilo con Bootstrap|
| Picón Mora, Antonio      | 45| 10| 196| Realización de gráficas |


### Integración con otros equipos

* **Decide-giratina-almacenamiento:** La integración con este equipo no se pudo dar al final debido a que a última hora decidieron que los datos que nos iban a proporcionar al final no lo han hecho y hemos tenido que encargarnos nosotros de esa parte.
La integración estaba basada sobre todo en la proporción de ciertos datos de los votantes, por su parte, como el sexo, la edad, o la ciudad-región o la hora de votación para que con estos datos poder hacer gráficas clasificatorias en las que se podría clasificar a los votantes y así poder saber que vota de promedio la gente en función de esos datos. El dato de la hora nos serviría también para saber el número de votantes hasta esa punta y así tener idea del % de votantes que han acudido a las “urnas virtuales”.

* En el [Anexo 1](https://drive.google.com/file/d/1ydnNL7S9myFsGvEFaFAsU1JrjR4lKReW/view?usp=sharing)
 se muestra el documento en el que se habla del acuerdo que se había realizado con el otro grupo y en el [Anexo 2](https://drive.google.com/file/d/1XI45OVo0-lwvp3-_Dz90uy-vrp9l-Yt0/view?usp=sharing) se indica el cambio de decisión del otro grupo respecto a la integración y los motivos por lo que lo hacen.


* No hemos podido integrarnos con otros equipos ya que para visualización lo ideal sería integrarse con el equipo de postprocesado, pero en el grupo de Giratina, al no haber este equipo hemos intentado realizar esa parte entre el grupo. A su vez también hemos hecho parte que equivaldría al trabajo del grupo correspondiente a votación.
## Descripción del sistema
Nuestro equipo se ha encargado de implementar todas las funcionalidades pertenecientes al módulo de visualización en la organización GIRATINA de decide, debido a que en nuestra organización no había ningún grupo encargado del módulo de post-procesado hemos tenido que realizar algunas implementaciones referentes a este módulo también.

Los cambios implementados serían:
* Creación de un canal en Telegram con envío automático de resultados.
* Habilitar la posibilidad de descargar los resultados de una votación en PDF.
* Implementación de gráficas que reflejan datos acerca de las votaciones como:
  * El número de participantes por edad.
  * El número de votos por región.
  * El porcentaje de votos por opción de la votación.
El número de votos por sexo del votante.
* Acceso a las votaciones a través de una página de bienvenida, pudiendo seleccionar de una lista de votaciones que han acabado la que quieres ver e implementando un estilo uniforme con Bootstrap en todas estas páginas.
* Botones para compartir los resultados de las votaciones en distintas redes sociales (como Telegram, Whatsapp y Facebook). En el caso de Telegram supuso consumir una API llamada Telegra.ph, para convertir el mensaje en un post de esa página y compartir dicho post, así permite compartir los datos de la encuesta que estés viendo en este momento. 
* Ahora al entrar en los resultados de una votación puedas saber que porcentaje del censo ha participado en ella.

Tuvimos un comienzo bastante lento ya que apenas conocíamos nada acerca de Python, Django o alguna solución para implementar las funcionalidades que se nos pedían, lo primero que hicimos fue implementar algunas páginas como la de bienvenida o la lista de votaciones y empezar a darle estilo con Bootstrap. 

Después vimos que teníamos que modificar el modelo de los usuarios, para poder tener en cuenta más datos de estos a la hora de hacer las gráficas, añadimos los atributos de edad, sexo, región, estudios y profesión; aunque al final solo acabamos usando edad, sexo y región a la hora de hacer las gráficas.

Para implementar las gráficas usamos chartjs, hicimos gráficas dinámicas que al pulsar un botón señalando cual de ellas quieres imprimen el gráfico correspondiente en pantalla. También mostramos en la página de los resultados de una votación cual es el porcentaje del censo que ha participado porque nos parecía un dato relevante a la hora de analizar una votación.

Después implementamos los botones que permiten compartir el resultado de las gráficas en redes sociales, con la particularidad de que el de Telegram necesita consumir una API, Telegra.ph, la cuál crea un post con los datos que le das y al compartirlo en Telegram este lo reconoce como un mensaje enriquecido y lo representa con un título que sería el título de la votación que estás compartiendo, una descripción con los resultados, y un link para poder acceder a la página donde están las gráficas. 

También creamos un canal de Telegram y un bot que se encargara de automáticamente compartir los resultados de las votaciones cuando estas terminan en ese canal. Lo cual nos llevo a tener que usar la API de Telegram.
Por último, habilitamos la descarga de los resultados de una votación en PDF por medio de la implementación de un método que usa la librería reportlab de Pyhton, creando un objeto PDF al que se le van añadiendo atributos como textos o imágenes posicionándolos en el eje de la X y de la Y dentro del PDF, cuando tienes el documento completo puedes visualizarlo y descargarlo.

Nos gustaría destacar que se ha integrado decide con Travis y Heroku, teniendo por lo tanto una herramienta de integración continua que se comunica con la herramienta de despliegue para ir desplegando cada vez que se actualizaban la rama master o develop de nuestro grupo de trabajo.

Por último, nuestro grupo ha realizado la integración del trabajo de todos los equipos que pertenecían a la organización GIRATINA, resultando una implementación completa del trabajo de todos los grupos de esta integración.

## Visión global del proceso de desarrollo
El proyecto comenzó con una reunión de todos los equipos, la cual serviría como punto de partida para conocernos y a su vez valorar las posibles integraciones teniendo en cuenta los módulos en los que se dividía este y ver como trabajaríamos todos dentro de Github. Creímos oportuno que lo mejor sería hacer un “fork” del repositorio y trabajar según la metodología Gitflow. 
Se creó una rama protegida llamada Master2, la cual solo podría ser mergeada por un miembro de cada módulo, previamente decidido por cada equipo, y así esta sería el resultado final de la integración del grupo Giratina. En nuestro caso, el encargado de esta rama es Álvaro Esteban Castrillo
Los módulos eran Almacenamiento, Censo, Visualización (el nuestro) y Votación. La lástima es que no son módulos muy compatibles de cara a la integración, pero se intentarían solucionar los posibles errores y problemas que pudieran surgir.
Tras analizar las diferentes posibilidades de integración se consideró que una relación entre el módulo de almacenamiento y el de votación sería lo ideal para el nuestro ya que estos nos permitirían la posibilidad de el registro de una serie de datos que normalmente proporciona el módulo de postprocesado y habría que ajustarse a ello. 
Tras llegar a un acuerdo con Almacenamiento para que ellos guardaran los datos que le solicitamos, ellos contactaron con votación para que preguntaran a los votantes dichos datos y ellos poder almacenarlos. Tras analizarlo ambos equipos desistieron de esa integración que ya se había acordado.
Tras esto el equipo decidió dar un vuelco en la idea de trabajo ya que tendríamos que hacer nosotros mismos esa parte que nos era importante de cara al muestreo de gráficas, algo fundamental cuando se habla de la visualización del resultado de unas elecciones. Con esto, reasignamos las tareas de forma interna para que aquellas personas que tuvieran un mayor manejo de Django o/y Python pudieran hacer esas tareas que en principio parecerían más tediosas y difíciles de implementar.
De forma interna dentro de Github, el equipo creó una rama llamada Visualización, la cuál sería considerada nuestra rama “master” la cual solo sería modificada por Álvaro Esteban Castrillo y sería utilizada solo para hacer el merge a la rama Master2. 
Para cada tarea se creó una rama en la que trabajaría cada miembro del grupo o en algunos casos por pareja dentro de esta rama, ya que ellos tendrían la libertad de escoger la forma de trabajo en este aspecto. Tras realizar la comprobación de que lo implementado funciona correctamente y no tiene ningún error se avisaría al resto del grupo que se haría un commit y posteriormente un merge con la rama develop, ya que esta sería el penúltimo paso antes del merge final y serviría para solventar los pequeños conflictos que surgieran dentro de los merge.
En el caso de que apareciera un error dentro de una implementación, el miembro correspondiente del grupo al que le apareciera debería crear una issue siguiendo la plantilla establecida en el documento **Gestión de incidencias internas** asignándosela a sí mismo y avisando al resto de compañeros de que la creación de esta para así en los futuros casos en lo que pudiera aparecer el mismo error los compañeros supieran como actuar y coger como referencia los pasos establecidos. Esto sería en el caso de que se supiera como solventar el error. En el otro caso, también se crearía una issue pero se avisaría cuanto antes al resto de compañeros para que entre todos se pudiera solventar ese error y así no se retrasase el trabajo colectivo.

[Lista de votaciones](https://drive.google.com/file/d/1TPK5bcMMHqJ-FsMqcVrqE3PMlxlKN88s/view?usp=sharing)

[Menú de inicio](https://drive.google.com/file/d/1XNstUUa7u3imChj6CI8SEaiKEU5LSQNH/view?usp=sharing)

Se adjuntan dos links de dos del menú de inicio de la página y de una votación.


## Entorno de desarrollo
Todos los miembros del equipo de trabajo han usado la misma configuración de entorno de desarrollo a grandes rasgos.
A excepción de Álvaro Esteban, que empleó su sistema operativo Mac OS, el equipo usó Ubuntu. La mayoría de los integrantes empleó Ubuntu 18.04.3, aunque también encontramos versiones de Ubuntu Server 18.04.3 en algunos ordenadores. Ubuntu se instaló en cuatro de los seis integrantes sobre una máquina virtual (Oracle VM VirtualBox 5.2), mientras que el quinto lo instaló en una partición sobre su disco. Los sistemas operativos nativos son, por lo tanto, Mac OS y Windows 10.

Todos los miembros del equipo han trabajado con entornos virtuales dadas las dificultades que presentó docker para su inicialización. Una vez inicializado el entorno virtual e instalados los requisitos del proyecto, solo queda el entorno de desarrollo.

El editor de código elegido fue Visual Studio Code, y fue adoptado en su versión 1.41 por todos los integrantes. 

Los pasos para instalar este entorno de desarrollo serían los siguientes (sobre sistema operativo nativo Windows 10):
* Descargar e instalar Oracle VM VirtualBox desde el siguiente enlace: https://www.virtualbox.org/wiki/Downloads
* Descargar la imagen de Ubuntu 18.04.3 desde el siguiente enlace: https://ubuntu.com/download/desktop
* Arrancar Oracle VM VirtualBox y montar la imagen de Ubuntu desde Máquina > Agregar > Seleccionar archivo descargado
* Arrancar la imagen de Ubuntu e inicializar el sistema operativo
* Crear un entorno virtual con el comando `python3 –m venv <nombre>`
* Seleccionar el entorno con el comando `source bin/activate`
* Clonar el repositorio en una carpeta y, en ésta, instalar los requisitos con el comando `pip install –r requirements.txt`
* Crear una base de datos postgres con `sudo su -postgres`, `psql –c "create user decide with password 'decide'"`, `psql –c "create database decide owner decide"`.
* Migrar la base de datos con `./manage.py migrate`
* Preparar la base de datos con `./manage.py createsuperuser`
* Ejecutar los módulos con el comando `./manage.py runserver`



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

El documento [Anexo 1](https://drive.google.com/file/d/1ydnNL7S9myFsGvEFaFAsU1JrjR4lKReW/view?usp=sharing)
, hace referencia a esto también. En él, en concreto, habla de una petición del grupo de visualización solicitando al grupo de almacenamiento, el sexo, la ciudad y la edad de los votantes, y de como ellos aceptan la propuesta y optan por incluir en su aportación la IP del votante y la hora en la que vota. 
Dentro del repositorio cada grupo podría crear las issues que quisiera siempre y cuando estas siguieran el modelo establecido en las clases de teoría, en caso de afectar a otros grupos, ya que esto supondría una uniformidad dentro del proyecto a pesar de no tener unas plantillas preestablecidas en sí. Además de la asignación a al menos un miembro de ese equipo y el correspondiente aviso mediante un correo electrónico para poder solventar el problema cuanto antes. 
En todos los casos las issues creadas tendrán una label, en función del equipo que seas, la cual se usará a modo identificativo dentro del repositorio, y el nombre del equipo, entre corchetes, al principio del nombre de esta.


## Gestión del código fuente
La gestión del código fuente se ha realizado mediante la plataforma de control de versiones Git, y para el desarrollo se ha empleado la metodología GitFlow.

El repositorio es común para todos los módulos de trabajo de Giratina, por lo que es especialmente relevante establecer una jerarquía de ramas. Por debajo de `master` se encuentra una rama por módulo, que será empleada como nuestro `master`. Por debajo de ésta resulta especialmente relevante la rama `develop`, a partir de la cuál se crearán todas las ramas `feature-***`. 

En develop se han subido directamente algunos cambios necesarios para todo el mundo, como sería el bypass (commmit https://github.com/EGC-GIRATINA/decide/commit/c71a6e83170c345b4a4751eaf2907f1f7d7bd830) que permitiría empezar a trabajar la visualización con unos datos estáticos.

Como se ha mencionado antes, para cada funcionalidad del sistema de ha creado una rama con el patrón `feature-***`. En esta rama se realizaban los commits correspondientes para implementar la funcionalidad. A la hora de realizar un commit, se realizan cuando hay cambios significativos en el código (aunque la funcionalidad no esté acabada, que supongan cambios considerables). Un ejemplo de ésto es el commit https://github.com/EGC-GIRATINA/decide/commit/75c027e4e1f21a057d8967d301134169f24a336e. No obstante, en alguna ocasión ha sido necesario solventar algún problema que suponía pocas líneas de código. En estos casos, el commit se realizaba con un mensaje que comenzaba por 'Fix'. Un ejemplo de ésto es el commit https://github.com/EGC-GIRATINA/decide/commit/7550978fd3709edf686c4420c062ad4c2d56894b. Siempre que ha sido posible, se ha añadido el identificador de la issue a la que se refiere el commit en su título o en el cuerpo del mensaje. 

Una vez terminada la funcionalidad, se debe fusionar dicha rama con develop. Para ello se han realizado merges y pull requests. Un ejemplo de ésto es la pull request https://github.com/EGC-GIRATINA/decide/pull/43. En otros casos, para evitar daños en el código de la rama `develop`, se ha realizado un merge de `develop` a la rama en cuestión y, una vez solventados los conflictos, otro merge automático de la rama a `develop`.

Algunos aspectos de la metodología GitFlow no se han implementado porque no procedían. Es el caso de las ramas `hotfix` y `release`, que por su naturaleza no han sido necesarias en este proyecto. Las ramas `hotfix` habrían sido necesarias si hubiera que corregir algún error o fix en el código en producción. Las ramas `release` se emplean para hacer los últimos retoques antes de poner el código en producción.



## Gestión de la construcción e integración continua

Para la gestión de la construcción nos hemos basado en el gestor de paquetes y librerias de python pip y para python 3, pip3. De forma local, se pueden importar los paquetes usando el comando "pip3 install <nombre de la librería>". Pero de esta forma, la importación se realiza unicamente en el entorno del usuario. Para que los cambios se persistan en el repositorio y que cualquier compañero nuevo que llegue pueda construir de forma correcta el proyecto, se han de incluir las librerias en el ficheor "requirements.txt". Una vez instaladas las dependencias necesarias, y teniendo creado ya el entorno virtual para desplegar la aplicación en local, pasaríamos a configurar el entorno de django y arrancar la aplicación con el comando runserver de python.

El fichero requirements.txt será el primero que se ha de ejecutar previo al despliegue de la aplicación. En el están contenidas todas las librerias necesarias que son utilizadas en las clases python. En nuestro caso, las librerias que hemos tenido que incluir en el fichero han sido: 
* django-heroku
* gunicorn
* reportlab

Las dos primeras son necesarias para la integración con Heroku y el despliegue continuo de la aplicación. Con ellas conseguimos que la aplicación se despliegue correctamente una vez que se realiza un push a la rama "Visualizacion". La última es necesaria para la implementación de la descarga de pdf con los resultados de las votaciones.

Para la gestión de la integración continua hemos utilizado Travis CI enlazandolo con el repositorio de GitHub para que pase las pruebas de forma automática cada vez que se haga una subida de código al repositorio. Se ha configurado de tal forma que solo pase las pruebas cuando se realicen subidas a las ramas importantes como son master("Visualizacion" en nuestro caso) y la rama develop("develop"). Además, se ha incluido tbn la rama "master2" que es la rama común a todos los proyectos. De igual forma se ha puesto un correo al que notificar cuando el resultado de las pruebas haya sido exitoso. El proceso que sigue es el siguiente: 
*  Configuración de integración con travis en el fichero .travis.yml.
* Creación de un fichero "local_settings.travis.py" que almacene la configuración requerida por la aplicación en el entorno de Travis.
* Se implementan las mejoras en la feature correspondiente.
* Cuando el desarrollo está completado, se realiza una "Pull-request" a la rama develop.
* Travis recibe el aviso de que se ha hecho una subida de código a la rama develop.
* Ejecuta los pasos especificados en el fichero de configuración.
* En caso exitoso, envía un correo electrónico al usuario especificado. 

Además, se ha incluido la integración con el servidor de aplicaciones Heroku en la configuración de Travis CI. Con esta integración conseguimos que, además de pasar las pruebas, el proceso continúe y realice el despliegue de la aplicación en el servidor de producción. 

Se ha creado una aplicación en Heroku llamada "giratina-visualizacion" la cual despliega el contenido del repositorio en la dirección "https://giratina-visualizacion.herokuapp.com/". Para la configuración de Heroku, como se ha comentado antes, se ha tenido que importar varias librerias. Además de las librerias, se ha de incluir un fichero "Procfile" con los comandos necesarios para lanzar la aplicación. Para que Travis sea capaz de desplegar la aplicación despues de pasar las pruebas, se tiene que configurar su integración en el fichero ".travis.yml". En dicho fichero se han incluido la app de Heroku que hemos creado y el Token generado para poder desplegarla. Además se ha incluido una restricción para que solo la rama de "Visualizacion"(la que en nuestro equipo hemos considerado como master) sea la que tras pasar las pruebas de forma exitosa realice el despliegue en el servidor de Heroku.

## Gestión de liberaciones, despliegue y entregas

### Gestión de liberaciones
La gestión de las liberaciones del portal de votaciones Decide se realiza mediante ramas. Cada funcionalidad se ha creado en una rama concreta donde se ha ido trabajando el desarrollo de dichas funcionalidades. La versión funcional con todas las funcionalidades del equipo se encuentra en la rama `develop`. Así pues, una vez que que se confirman los nuevos cambios, se realiza un merge desde la subrama de la funcionalidad que se ha trabajado hasta `develop` para recoger todos los cambios de esta rama padre. Una vez todo el código o contenido ha sido unificado desde el resto de ramas y ha sido probado en este entorno de preproducción se realizará un merge con la rama `Visualizacion`. Esta última rama es la rama `master` del equipo de Visualización, la cual estará totalmente preparada para su paso producción con el resto de modulos, los cuales su unificarán en la rama `master`. Esta rama contendrá la última versión estable global del código.

### Gestión de despliegue
Para la elaboración del proyecto hemos necesitado primeramente desplegar el proyecto en local con la ayuda de virtualenv de Python, que nos ha ayudado a probar y desarrollar nuestras funcionalidades sin que afecte al resto del proyecto. Para desplegarlo en remoto nos hemos valido de la ayuda del servidor de la plataforma heroku. Para ello tras tener nuestro fork del repositorio decide sincronizado con Travis CI, se automatizarán las pruebas del código y se prodecen a ejecutarse. Travis CI nos notificará por correo electrónico el resultado de la prueba, tanto si ha tenido éxito como con la aparición de un fallo. Si ha tenido éxito, tras ello heroku ha sido configurado para que automáticamente lance el despliegue y tendremos una nueva versión del código.

### Política de nombrado e identificación de los entregables
El proyecto Decide realizado por Wadobo posee la licencia “GNU Affero General Public License v3.0”. Al ser nuestro proyecto heredado por un fork de Decide, asumimos la misma licencia software. La GPLv3 es copyflex, una práctica legal que consiste en el ejercicio del copyright con el objetivo de propiciar el libre uso y distribución de una obra, exigiendo que los concesionarios preserven las mismas libertades al distribuir sus copias y derivados, por lo tanto, no tendríamos ningún problema al adaptarla a nuestro proyecto. Además la Free Sofware Foundation(FSF) recomienda el uso de esta licencia. 

La documentación del entregable completo se realizará en la wiki de nuestro repositorio de Github Giratina en el apartado del módulo Visualización. Por otro lado, la entrega del código del proyecto final quedará listo por un lado, en la rama Visualización de nuestro proyecto como el conjunto del módulo “Visualización”, y por otro lado en la rama `master` estará integrado con el resto de módulos/subsistemas.