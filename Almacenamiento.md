
# Giratina-Almacenamiento

* Grupo: 2 (Tarde)
* ID de opera: 163
* Milestone: M4
* Asignatura: Evolución y gestión de la configuración
* Curso escolar: 2019/2020

## Miembros del equipo

* [González Pérez, Ángel ](https://github.com/anggonper3) (9)
* [Morales Llucia, David](https://github.com/dml1994) (7)
* [Queralt Prunera, Roger ](https://github.com/Rogerqueralt) (10)
* [Rodríguez Vidosa, Luis ](https://github.com/luirodvid) (2)
* [Sánchez Benaiges, David ](https://github.com/davidsb94)(10)
* Gonzalo Trabado García (abandonó en diciembre)

## Enlaces de interés

* [Repositorio de codigo](https://github.com/EGC-GIRATINA/decide/tree/almacenamiento)
* [Sistema desplegado](https://decide-giratina-almacenamiento.herokuapp.com)
* [Diario de equipo](https://github.com/EGC-GIRATINA/decide/wiki/Almacenamiento#diario-del-equipo)

## Diario del equipo

### Acta 1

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

### Acta 2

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

### Acta 3 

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

### Acta 4 

1. Asistentes 

* Ángel González Pérez
* David Morales Llucia
* Roger Queralt Prunera
* Luis Rodríguez Vidosa
* David Sánchez Benaiges

2. Puntos de importancia y/o acuerdos

**2.1: Anulación de integración.**

Tras pedir a Votación que se nos pasaran nuevos datos en el voto, estos (pasado bastante tiempo) nos contestaron que la dependencia no caía solo en Votación, que también se veía implicado el módulo de Censo, por lo que finalmente desechamos la idea de la integración. Se adjunta la respuesta que se dio al equipo de Visualización al recibir la respuesta de Votación ([Anexo 2](https://drive.google.com/open?id=1muxN5fGCG9NnPHhMwh-ghKw_PUgAqOPR))

### Acta 5 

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
Las funcionalidades que hemos ido implementando tienen como objetivo mejorar el sistema corrigiendo algunas funcionalidades que hemos creído poder implementar mejor, o por otro lado implementar de cero algunas mejoras.

El equipo Decide-Giratina-Almacenamiento (originalmente de seis) se subdividió en tres equipos de dos, para poder implementar estos cambios y/o mejoras de forma paralela. 

El equipo formado por David Sanchez y Roger Queralt ha realizado el cambio de impedir que se pueda votar más de una vez, es decir el sobrescribir votos en cabina, también se ha encargado de realizar una página de inicio para el "localhost:8000" que mediante botones nos reconduce a varias funcionalidades, otra funcionalidad añadida ha sido una vista "changevote" la cual nos muestra todas las votaciones que tenga hechas el usuario en cuestión, permitiendo modificar el voto (para esta funcionalidad ha sido preciso modificar "booth.html"). Por último, se ha modificado el modelo "voto" para que este pueda contener otros atributos como la ip, sexo, región, data, etc. con todas las adaptaciones al sistema que ello conlleva (únicamente en el apartado de store).

El equipo formado originalmente por Luis Rodríguez Vidosa y Gonzalo Trabado García y posteriormente sólo por Luis, se encargó del cambio de la migración de base de datos a un modelo no relacional en MongoDB. Estos cambios están facilitados por un tutorial de como instalar MongoDB en el archivo Readme y la configuración correcta de la base de datos en un archivo local_settings_mongo.py plantilla.

Debido a la baja inesperada de Gonzalo Trabado, David Morales pasa del equipo que originalmente formaba con Ángel Gónzalez al equipo de implementación de MongoDB con Luís Rodríguez. Durante unas semanas de trabajo se intenta implementar a través de Docker el cambio a base de datos mongodb que realiza Luís en local. Tras ver que se es incapaz de conseguirlo por numerosos problemas con docker y docker-compose a los que no se le encuentra solución, David Morales forma un nuevo subgrupo. Este subgrupo se encarga de preparar el proyecto para realizar pruebas en Travis, corriendo los tests necesarios, así como la corrección del código según las directrices de estilo marcadas por Flake8 y Codacy. Posteriormente, se implementa el despliegue de la aplicación en Heroku automáticamente desde Travis.


### Indicadores del proyecto

| Miembros del equipo | Horas | Commits | LoC | Tests | Issues | Descripción |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
|  Ángel González Pérez | 39 | 10 | 182 | 4 | 4 | Creación de un sistema automático y manual de copias de seguridad | 
| David Morales Llucia  | ~ | ~ | ~ | ~ | ~ | ~ | 
| Roger Queralt Prunera  | 50 | 9 | 203 | "2" | 2 | Evitar votar multiples veces, vista para el cambio de voto por el mismo usuario | 
| Luis Rodríguez Vidosa  | ~ | ~ | ~ | ~ | ~ | ~ | 
| David Sánchez Benaiges | 45 | 8 | 185 | 1 | 3 | Creación de una homepage, augmento de datos almacenados en el voto, cambio de vista del panel de votos | 

"Tests diseñados pero no implementados"

Para calcular los indicadores hemos seguido el siguiente procedimiento:

* Cuenta manual de insertions y deletions y commits o a través de la herramienta git fame.
* Aproximación de horas dedicadas a la redacción de la documentación y la implementación de código.

Para el uso de la herramienta encontrada git fame, requiere seguir los siguientes pasos:

1. `sudo apt-get install python-pip python-dev build-essential`
2. `pip install --user git-fame`
3. Nos situamos al repositorio que nos interesa saber los datos y se usa el comando `git fame`

Esta herramienta nos permite hacernos una idea aproximada de las inserciones de lineas de codigo y commits realizados por cada uno de los usuarios que han trabajado en el repositorio.

### Integración con otros equipos

* Decide-Giratina-Visualización: En una de las reuniones organizadas en las horas de teoría de la asignatura, llegamos a un acuerdo con su equipo, ya que nos pidieron que necesitaban la recepción de más atributos sobre los votos para realizar una posterior visualización de estos. Como el sexo, la edad, la dirección IP, la ciudad y la hora en que se realiza el voto. Una vez apalabrado se creó una plantilla para formalizar el acuerdo, la cual se aceptó por el resto de los módulos a través del grupo de “Telegram”, y como se ve fue aceptado por las partes implicadas. Como se puede ver en ([Anexo 3](https://drive.google.com/open?id=1rJDNDgngi6zmr_GXgaQIlcC9zv-8w5bT)).

Siguiendo el diagrama de módulos de la aplicación, vimos que dependemos directamente de cabina y votación, en nuestra organización solo disponíamos de uno de estos módulos.

Por lo tanto, intentamos acordar con Votación la llegada de estos nuevos atributos a través del voto. Para ello se les envió el siguiente documento, Anexo2, que seguía el modelo acordado anteriormente. La respuesta fue un poco tardía y se rechazó nuestra propuesta: Anexo2. Comunicado el estado de nuestra propuesta al todo el equipo, debatimos entre los miembros el cancelar la integración con el resto de los módulos.

Una vez tomada la decisión de manera unánime, se comunicó a uno de los miembros de Visualización que la propuesta fue rechazada y que la mejor solución sería cancelar la integración entre el resto de los equipos.

La intención inicial de la organización era llegar a una integración entre todos los módulos, sin embargo, no ha sido posible.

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
* Creación de una vista para editar el voto por el mismo votante

En las primeras semanas tuvimos algunos problemas en utilizar de manera correcta las tecnologías explicadas en las prácticas, ya que ninguno había trabajado anteriormente con ellas solo Git y un ligeramente con Python. Por lo que dedicamos bastante tiempo en investigar y aprender a manejarnos con ellas.
Una vez teníamos una base de conocimientos, analizamos el funcionamiento de la base de datos de la aplicación y como se guardaban los votos, ya que es lo que nos interesa para mejorar nuestro módulo.

A continuación se explicará con detalle las funcionalidades implementadas y el proceso que ha concurrido en el desarrollo de estas. 

**Creación de la página inicial**

Al iniciar la aplicación nos encontramos que la ruta vacía no tiene contenido, hay que acceder al admin directamente, y una vez dentro de este panel tenemos la opción de ir a “visit page” lo que nos llevaba a esa ruta vacía y nos seguía dando el mismo problema. Para solucionarlo se ha creado una página inicial en html utilizando css para la configuración de estilos, la cual contiene una breve presentación de nuestro módulo (integrantes y trabajo realizado) y botones con links para ver el trabajo hecho. Una vez creada solo se ha tenido que añadir la url en el caso de que la ruta no contenga nada y el fichero .html en la carpeta templates.

**Base de datos no relacional**

Una de las funcionalidad implementadas es una base de datos no relacional, haciendo una migración a mongodb desde postgresql. Para hacer esta migración, una vez instaladas las dependencias del archivo _requirements.txt_ y ayudandonos del archivo _local_settings_mongo.py_ para configurar nuestro _local_settings.py_ , se debe hacer lo siguiente:

1. Actualizamos la lista de paquetes para tener la versión más reciente de listados de repositorios: `sudo apt update`

2. Se instala el propio paquete de MongoDB: `sudo apt install mongodb-org 
 `  
3. Iniciamos el servicio de MongoDB y lo habilitamos para que inicie junto al sistema, siendo esto último opcional.
`sudo service mongod start`
`sudo service mongod enable`

4. A continuación pasamos a crear y configurar la base de datos, para ello abrimos mongo shell con el comando `mongo`
Vamos a la base de datos admin y creamos un usuario root `use admin`y `db.createUser({user:"admin", pwd:"admin123", roles:[{role:"root", db:"admin"}]})`

5. Creamos nuestra base de datos y nuestro propio usuario administrador `use mongodb` y `db.createUser({user:"admin", pwd:"admin123", roles:[{role:"dbAdmin", db:"mongodb"}]})`

6. Salimos de mongo

7. Entramos en la carpeta del proyecto (cd decide) y realizamos la primera migración:
    `manage.py makemigrations`
    `manage.py migrate`

8. Finalmente ya podremos lanzar el servidor y este estará configurado correctamente con la base de datos no relacional de MongoDB: `./manage.py runserver`


**Realización de backups**

Para hacer que las copias de seguridad se ejecuten de manera automática, al lanzarse el servidor se registra un cronograma de trabajo (cronjob) que establece los trabajos que han de ejecutarse cada X tiempo.

Para acceder a esta funcionalidad, hay que estar logueado como administrador. Una vez realizado, vamos a /admin/store/backup, y allí podemos ver las copias de seguridad que tengamos en la carpeta /store/backup, junto a diversas opciones.

Cuando se crea una copia de seguridad con el botón, se envía un POST (mediate un formulario), y se llama a un método en la vista STORE, que ejecuta el comando para crear una copia de base de datos, en la carpeta predefinida. Una vez realizada, se le devuelve a la vista de backups, mostrando la nueva copia realizada.

Cuando restauramos una copia de seguridad, se envía un POST (también mediante un formulario), y se llama a otro método en la vista STORE, que, con el nombre pasado como parámetro, busca ese archivo entre todas las copias, y lo restaura, a su vez eliminándolo.

De manera similar, cuando eliminamos una copia de seguridad, enviamos otro POST, pasándole el nombre de la copia de seguridad que deseamos eliminar. Un método se encarga de buscar el archivo y eliminarlo, para posteriormente devolver al usuario a la vista, sin la copia de seguridad que acabamos de eliminar.

Para automatizar la creación de copias de seguridad, en settings.py de decide/decide registramos el nombre del trabajo para diferenciarlo del resto (si hubiera más de uno), además de la frecuencia de trabajo que deseamos que tenga, y posteriormente en cualquier lugar establecemos una clase que tenga de nombre el trabajo que acabamos de crear, para poder enlazarlo y que los paquetes puedan localizarlo y lanzarlo.

Dentro de esta clase establecemos tiempos y frecuencia para poder hacer que se ejecute en el tiempo. Por último, dentro del método escribimos la acción que queremos que haga este trabajo, en este caso, hacer copias de seguridad, lo cual indicamos de la siguiente manera:
`management.call_command(‘dbbackup’)`

Esto no es más que una llamada a este paquete que hemos instalado, como si lo ejecutáramos en una ventana del terminal.

Nada más ejecutarlo, se nos deposita un archivo de copia de seguridad en nuestra carpeta predefinida.

Se ha decidido simplificar el método de esta manera, y definir rutas y tiempos en el settings.py, ya que para cambiar tiempos y frecuencias, hay que parar los trabajos Cronjob, y volver a lanzarlos.

**Modificación del panel de votos con nuevos campos**

Para poder añadir más atributos a los votos vimos que teníamos que modificar su modelo, para ello se añadieron estos nuevos campos en el fichero de modelo asignándoles un formato y un valor por defecto como que la ciudad fuese un campo de texto y su valor Sevilla. Una vez tenemos esto se crean los archivos de migración para que los cambios que queremos hacer se apliquen a la base de datos que nos interesa, en este caso la de ‘store_vote’. Para que estos nuevos atributos no ocasionen ningún problema en la creación de un nuevo voto, puesto que no existe ninguna integración con otros módulos,  en el archivo de las vistas se han generado unos valores predefinidos y válidos para cada uno de ellos en el método ‘post’. 

En el archivo admin de nuestro módulo se ha modificado el modelo de administrador para que en el panel de los votos se puedan ver más campos de los que se mostraban anteriormente como la hora de votación, el sexo o la ip, una herramienta para filtrar según atributos de interés como el sexo o la ciudad, y una opción para ordenar según sexo e ips.

**Modificación de votos por parte del usuario**

Al impedir votar más de una vez, nos dimos cuenta que para un usuario no era posible reeditar un voto. Es por esto que decidimos crear una template (changevote.html) en la que el usuario pudiera loguearse y acceder, mostrada por pantalla, a el total de votaciones en las que ha participado. Como el voto está encriptado, y no hemos considerado oportuno descifrarlo, esta información no se muestra en la template. Para que el usuario pueda modificar su voto se ha creado un link para cada votación en la que el usuario haya participado el cual nos redireccionará a la cabina de voto con la diferencia de que en la url estamos pasando una variable. Esta variable es completamente inofensiva, no tiene valor alguno que no sea informar a la página de booth que debe pasar esta variable junto con el voto a las “views” de “store”.

Una vez en la vista de store se coge la variable pasada por booth (será un 0 si viene de booth, o será 41 si viene de changevote), y mediante una sencilla comprobación, si esta es 41 dejaremos al usuario sobreescribir el voto cuantas veces quiera. 

Esta implementación está enfocada sobretodo para evitar posibles colapsos en el guardado a la base de datos en horas puntas de votaciones. Una correcta utilización de esta implementación sería, por ejemplo, solo permitir acceder a la template changevote 24h después de cerrar las votaciones, evitando así la carga adicional que pueda ocasionar el que un usuario esté votando más de una vez.

Creemos muy importante esta funcionalidad puesto que un usuario con malas intenciones podría crear un script de forma muy sencilla en la que se estuviera modificando el voto constantemente, lo que podría sobrecargar el sistema.

**Integración continua**

Se prepara una configuración de integración continua en Travis CI para la realización de diferentes pruebas de funcionamiento y calidad, de modo que la aplicación pueda ser probada antes de su despliegue. Para ello se incluye el archivo ‘.travis.yml’ a la raiz del repositorio. En este archivo se le indica a Travis CI las diferentes acciones a realizar:
* Entorno de despliegue: Python 3.6, base de datos postgress 9.4 y rama ‘almacenamiento’ del repositorio git de nuestro proyecto.
* Acciones a realizar antes de ejecutar el script: añadir el contenido de ‘local_settings.travis.py’ al archivo ‘local_settings,py’ para el correcto funcionamiento de la aplicación y creación de la base de datos y de su superusuario. Además se instalan las dependencias establecidas en el archivo ‘requirements.txt’
* Ejecución del script: migración de la base de datos y ejecución del banco de pruebas.

**Pruebas de Calidad del Código**

Se incluye al archivo ‘.travis.yml’ una serie de comandos para ejecutar pruebas de estilo del código con Flake8 y Codacy. Usando estas herramientas se han corregido los defectos encontrados en todo el código del proyecto, no solo en la parte relacionada con nuestro equipo. Algunas de las diferentes incidencias solucionadas son las siguientes:

* E701 Multiple statement on one line (colon).
* W504 Line break occurred after a binary operator
* E127 Continuation line over-indented for hanging indent
* E128 Continuation line under-indented for hanging indent
* E251 Unexpected spaces around keyword / parameter equals

Con la realización de estas pruebas se han conseguido solucionar más de 100 incidencias, bajando un 15% la cantidad de issues detectadas por Codacy.

**Despliegue en Heroku**

Se incluye en el archivo ‘.travis.yml’ lo necesario para realizar un despligue en Heroku una vez realizado correctamente el build en Travis CI. Además se incluye el archivo ‘procfile’ donde se le indica a Heroku como preparar el repositorio para el despliegue y el comando para lanzar Decide.

La aplicación se despliega en la siguiente dirección: https://decide-giratina-almacenamiento.herokuapp.com

Las credenciales para acceder al panel de administración son:
* Usuario: root
* Contraseña: 1234root


## Visión global del proceso de desarrollo

Todo empezó en una reunión en horario de clase con todos los equipos de la organización. Donde sirvió de punto inicial para conocer a la gente que formaba parte de los otros módulos, también se empezaron a debatir las posibles integraciones entre todos los de Giratina. Al finalizar, llegamos al consenso de crear un fork del repositorio inicial y  crear una rama protegida para que ese fuese nuestro punto de unificación, ya que todos pensamos en integrarnos. Esta rama llamada ‘master2’ tenía asignado un miembro de cada módulo encargado de mergear cada módulo a ella, en nuestro caso Ángel. Y por último se creó, una rama por cada módulo la cual sería el punto de unión entre los integrantes de su respectivo equipo, en nuestro caso tenemos la rama almacenamiento.

Posteriormente, en otra reunión entre los miembros del Almacenamiento, se decidieron cuáles serían las nuevas implementaciones al sistema y dividimos el trabajo a realizar en grupos de dos y así distribuir la carga de trabajo, para ello se crearon subramas para poder trabajar de manera paralela (como se explica en la gestión del código). Así cada uno no crea conflictos de código con el resto hasta el momento realizar merge en nuestra rama principal de ‘almacenamiento’, de esta forma poder el equpipo puede trabajar de forma paralela. También se analizaron las posibilidades de integración con el resto de los módulos ya que así se había hablado, entonces vimos que en nuestra organización tendríamos que llegar a un acuerdo con votación y visualización, debido a la ausencia de cabina. Ya que uno de nuestros cambios era el obtener más datos de los que había a través del voto y realizar un posterior envió de estos.

Una vez pasado el M1 se presentó entre los miembros del equipo un formato de plantillas determinado para las ‘issues’ y a los ‘commits’ realizados ya que eso nos iba facilitar la evolución del proyecto y mejoraría la comunicación entre los programadores. 

En una nueva reunión con el resto de la organización, llegamos a un acuerdo con el módulo de Visualización para enviar ciertos datos que necesitaban de los votantes. Entonces nosotros contactamos con Votación, ya que eran el módulo con el que teníamos la dependencia directa. Al denegar la petición se decidió el no integrarse con el resto y así se lo comunicamos a Visualización. 

Pasado el M2 y sin previo aviso uno de los miembros abandonó, debido a que aprobó el examen de diciembre. Por eso decidimos reestructurar los equipos de dos, ya que Luis se había quedado solo, David Morales decidió ayudarle en todo lo posible en la migración a una base de datos no relacional, dejando así solo a Ángel, ya que tenían un poco avanzado su parte previamente.

En los siguientes días se crearon las ‘issues’ a hacer en nuestro proyecto de la organización, ya que hasta entonces se había hecho trabajo de manera local únicamente. 

Unos días antes al M3 se realizó una reunión para ver el estado de todas las implementaciones, las de Roger y David Sánchez estaban casi finalizadas a falta de pequeños arreglos, las cuales eran la ampliación de campos guardados en una votación y el cambio de voto en una votación respectivamente, sin embargo, el resto del equipo, excepto Ángel que tenía la creación de backups pero le faltaba la integración con la aplicación, no presentó nada funcional así que se decidió entregar en el M4.

En el momento en que ha aparecido algún problema dentro de la implementación, el miembro ha seguido los estándares establecidos en el equipo y se ha podido interactuar con el afectado, aunque ha habido algunos que no se han podido solventar.

Cuando cada miembro ha comprobado el correcto funcionamiento de su nueva implementación y pasando los tests respectivos, realiza un commit y push, se procede al merge entre ramas, en el caso de David y Roger(los encargados de las ramas almacenamiento_panel y almacenamiento_panel_roger). En este caso concreto han aparecido conflictos ya que se ha trabajado en un mismo archivo, por lo que una vez arreglados se ha realizado un commit y push nuevamente. Entonces una vez pasados las pruebas correspondientes, podemos dar el estado el ‘issue’ creado a terminado. Este sería el proceso utilizado para la integración entre cualquiera de las implementaciones de nuestro modulo. En el caso que nos hubiéramos integrado con el resto de la organización, una vez pasado este proceso en nuestra rama, se hubiese tenido que pasar por el encargado de nuestro equipo para hacer peticiones pull-request a la rama ‘master2’ y mergear los nuevos cambios.

Aquí están unas imágenes de las partes funcionales implementadas:

* [Página inicial](https://drive.google.com/open?id=1u65StkTOmJJZah_IGX3LdG-eemmX595e)
* [Listado de Backups](https://drive.google.com/open?id=1p56-KxaLYbNKjl3qdMkJ9rSpEM3FLDqS)
* [Listado para cambiar el voto](https://drive.google.com/open?id=1GUP5Y9y88ZVv2bj8WC6KttT0A-hSrtv9)
* [Panel de votos](https://drive.google.com/open?id=1zzgFpKRX3ei50LGx40LbyQ42TiSsmjce)


### Entorno de desarrollo

Todos los miembros de Devide-Giratina-Almacenamiento han utilizado una propia máquina virtual con Ubuntu Desktop 18.04.3 LTS, para ello hemos usado la versión 6.1.2 de VirtualBox como software de virtualización. 

Se eligió esta opción ya que todos los miembros tenemos un equipo con Windows 10 como sistema operativo nativo excepto uno que tenia Mac OS.

Una vez instaladas las máquinas con Ubuntu, necesitamos instalar la versión 3.6 o superior de python y la versión 3 de pip, lo que nos permite la instalación y administración de paquetes de software hechos en Python. Los pasos para obtenerlo a través del terminal son:

`sudo apt update`

`sudo apt install python3 python3-pip`

Entre todos decidimos que la mejor manera de trabajar sería en local con entornos virtuales debido a que teníamos bastantes problemas con docker. Cuando se crean los entornos virtuales

Como IDE hemos usado la versión 1.41 de Visual Studio Code, ya que la mayoría de los integrantes lo habían usado anteriormente y es de fácil aprendizaje.

Para empezar a trabajar, una vez iniciada la maquina Ubuntu y tener todo lo nombrado anteriormente instalado, se necesitarán seguir los siguientes pasos:

1. Crear un entorno virtual con el comando `python3 -m venv nombreEntorno`
2. Cargamos el entorno virtual ejecutando `source nombreEntorno/bin/activate`
3. Clonar el repositorio Git a la carpeta correspondiente.
4. Instalar las dependencias del proyecto `pip3 install -r requirements.txt`
5. Para crear nuestra base de datos y el usuario seguimos los siguientes comandos: `sudo su -postgres`, `psql-c "createuserdecide with password'decide'"` y `psql-c "createdatabasedecide ownerdecide"`
6. Crear el archivo local_settings.py, basandonos en el de ejemplo que esta ya en el repositorio.
7. Modificar las url del local_setting.py, para una posterior ejecuccion en el propio entorno.
8. Migrar la base de datos `python3 manage.py migrate` 
9. Crear un super usuario `python3 manage.py createsuperuser`
10. Ejecutar los modulos `python3 manage.py runserver`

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

Para desarrollar nuestro trabajo, cada uno de nosotros ha utilizado el entorno Visual Studio dentro de Linux Ubuntu. Debido a que algunos de nosotros ya estaban familiarizados con la herramienta, ha sido esta la opción escogida entre todas las ofertadas. Esta ha sido la utilidad empleada para editar todo el código fuente de la plataforma que hemos ido desarrollando.

Además de la edición del código, para gestionar las builds de nuestro proyecto, hemos recurrido al terminar de Linux, en concreto a las instrucciones pip3 o pip (dependiendo de la versión de Python que se use). Instalar módulos con el comando pip3 es muy sencillo, siendo simplemente necesario escribir “pip3 install” seguido del nombre del paquete que se desea instalar.

Ejecutando la sentencia en la consola de comandos en nuestros equipos, instala los paquetes de manera local en nuestro sistema. Para poder reflejar la instalación de estos paquetes en el entorno productivo (en el entorno de despliegue), es necesario especificar en el fichero “requirements.txt” los paquetes que se desean instalar, junto a su versión. Los paquetes necesarios para el desarrollo de nuestro proyecto han sido incluidos al final de dicho fichero. En concreto, los paquetes empleados son los siguientes (se van a incluir los paquetes que se han instalado junto una descripción del porqué se ha incluido):
* django-dbbackup: paquete utilizado para gestionar las copias de seguridad de bases de datos. Gracias a este paquete, somos capaces de realizar una copia de seguridad completa de una base de datos (o parcial, si así lo preferimos). Además, permite también restaurar una copia de seguridad previamente realizada con la propia herramienta, así que gracias a este paquete tenemos solventada la tarea de realizar copias de seguridad en la plataforma.

* django_cron y django-crontab: dos paquetes que añaden la funcionalidad de poder programar tareas dentro de Django. Se puede especificar el tiempo entre ejecuciones o si se desea ejecutar a ciertas horas todos o algunos días. Este paquete, junto al anterior, han hecho posible las copias de seguridad automáticas.

* django-heroku y gunicorn: este paquete es necesario para poder desplegar la aplicación en Heroku, cuando ya se finalicen con los desarrollos. Incorpora todas las funciones y utilidades para poder asignar un nombre e ID a nuestra app y subirla al servidor de Heroku, y allí ya ejecutarla para hacerla accesible a todo el mundo.

* djongo: este paquete hace posible la integración de Django con la base de datos no relacional de MongoDB.

Estos son todos los paquetes instalados requeridos para el funcionamiento de nuestra plataforma.
No hemos necesitado instalar más paquetes, ya que muchas de las funciones vienen incluidas dentro del propio Django (como las utilidades de “os”).

Además de los paquetes, hace falta incluir la versión del mismo que se ha utilizado para los desarrollos, ya que, de especificar el paquete sin su versión, en futuras actualizaciones es posible que el comportamiento de la utilidad deje de ser el mismo. Es por eso que en todas las importaciones que hemos hecho, incluimos las versiones. (añadiéndolas a la derecha del paquete de la siguiente manera: django-dbbackup==X.X.X, donde las X representan la versión que se desea utilizar.

Hemos realizado los desarrollos en un entorno virtual, para aislar las instalaciones de nuestro propio sistema y así tener todos los procesos, paquetes y desarrollos bajo control. Al principio quisimos optar por realizar el desarrollo en contenedores de Docker, pero debido a la dificultad añadida que suponía, además de que consumía más tiempo (por entender el uso de la tecnología y aplicar los conocimientos), dejamos para el despliegue final el utilizar Docker (tener la aplicación ya finalizada en Docker como prueba de su funcionamiento).

En lo referente a la integración continua, para la realización de los tests, primero utilizamos los tests integrados en Django para comprobar que los módulos funcionan correctamente, además de la funcionalidad base de la aplicación. Para la ejecución de los tests, lanzamos el siguiente comando en la consola Linux, en la carpeta de nuestro proyecto:

`python3 manage.py test`

Con este comando, se ejecutan todos los tests de la aplicación. Para ejecutar exclusivamente los tests de nuestro módulo (almacenamiento), basta con hacer añadir al comando el módulo sobre el que estamos trabajando:

`python3 manage.py test store`

Además de los tests que trae por defecto, añadimos uno que comprueba que la creación de la copia de seguridad de la base de datos es exitosa (es decir, que cuando se ejecuta el comando que deposita el fichero con todo el contenido de la base de datos, efectivamente, éste se crea).

A la hora de comprobar la calidad del código y también de realizar los testeos en despliegue, hemos utilizado Codacy para la primera labor, y Travis CI para la segunda.

Vinculando nuestro repositorio a Codacy, nos permite generar informes con la calidad de nuestro código redactado y el ya existente en la aplicación. Gracias a esta herramienta, podemos reforzar aquellas áreas de nuestros desarrollos que tienen margen de mejora, ya que nos muestran líneas de código con errores comunes (contraseñas fácilmente averiguadas, malas praxis y consejos para simplificación de código, entre otros).

Gracias a esta herramienta hemos editado líneas de nuestro módulo para reforzar y optimizar su funcionamiento y comprensión. Cuando hacemos un commit, la herramienta se encarga de evaluar los cambios y de actualizar su base de datos para evaluar de nuevo la plataforma. Así, podemos comprobar en tiempo real la mejora que ha supuesto el nuevo commit en materia de calidad de código.

Para que las personas designadas puedan acceder a Codacy, generamos un Project API para este propósito (token que ha permanecido privado tras haberlo generado el propietario, en este caso Ángel, para evitar que personas no deseadas accedan o alteren el repositorio y su contenido).

Para Travis CI (testeos de la aplicación), previamente hemos de modificar algunos archivos de nuestro proyecto para poder realizar los testeos una vez desplegado. Estos archivos son los siguientes:

* travis.yml: aquí modificamos la configuración empleada en la integración con la plataforma.

*local_settings.py: aquí especificamos la configuración que empleará Travis en su entorno. Es un archivo que hemos de crear nosotros (ya que no existía en el proyecto base).

Cuando queramos que Travis analice el código que hemos subido, hemos de hacer un pull request a una rama específica: la rama “almacenamiento”. Cuando se haga esta acción, entonces Travis ejecuta los comandos y las acciones especificadas en los ficheros. Si son exitosos, envía una notificación a lo(s) usuario(s) designado(s) para que conozcan en todo momento el resultado de las pruebas y de la ejecución de la herramienta.

Por último, el entorno utilizado para el despliegue en producción ha sido Heroku. Hemos creado una actividad nueva en Heroku donde poder almacenar nuestra aplicación, especificando una URL. La actividad la creamos en el propio portal de Heroku, y hacemos un push de nuestra app desde la consola de Linux (previamente hemos de instalar el cliente de Heroku en Linux, para poder habilitar una serie de comandos que nos permitirán desplegar en el entorno de esta plataforma).

Las instrucciones que le indican a Heroku cómo y dónde desplegar la aplicación se encuentran en un archivo Procfile.

Además, en Travis también hemos de indicar (en los ficheros de configuración que mencionamos anteriormente) la app de Heroku donde ha de desplegar la aplicación cuando finalicen las pruebas exitosamente, además de un token especial para poder hacerlo.

Como podemos comprobar, podemos configurar el entorno de tal forma que sólo cuando las validaciones y comprobaciones de Travis sean correctas, la aplicación se despliegue en Heroku. Esto es una clara ventaja, ya que sólo se desplegará la aplicación cuando no contengan los errores que contemple Travis.

Todo este proceso es prácticamente automático: la aplicación sólo aparecerá en producción cuando esté completa. Es una de las ventajas de realizar la integración continua de esta manera.

A continuación, mostraremos un esquema y un resumen de las fases por la que pasa nuestra aplicación antes de pasar a productivo:

* Primero, con Codacy, elaboramos unos informes con los errores y la calidad general de nuestro código, para entender y comprender mejor qué áreas de nuestra aplicación han de mejorarse, y porqué.

* A continuación, con Travis probamos diferentes casos de uso (de manera similar a las pruebas que nosotros ejecutamos de manera local en nuestro sistema) de la propia aplicación. Con esto, comprobamos que, efectivamente, la aplicación ejecuta las acciones que debe ejecutar, correctamente.

* Por último, si y sólo si las pruebas ejecutadas con Travis finalizan correctamente, la aplicación se “pushea” al entorno de Heroku, y allí ya queda accesible a todo el mundo a través de la URL que nosotros hemos establecido, la cual es la siguiente: https://giratina-almacenamiento.herokuapp.com/

Nota: como la cuenta a la que se ha subido la plataforma es gratuita, el ancho de banda es limitado, por lo que se pueden apreciar ralentizaciones y una respuesta muy lenta de las acciones. En general, la experiencia de usuario es mala con este tipo de cuenta, y hay algunas áreas de la plataforma que directamente no se pueden utilizar.

**Gestión de liberaciones y licencia de software**

Como se explicó anteriormente, el código que se ha ido desarrollando a lo largo del ciclo de vida del proyecto se ha ido publicando en distintas ramas, cada una con una finalidad distinta (inclusión de mejoras, en esencia). En total, el módulo de almacenamiento tiene una subrama de “master”, la cual es “almacenamiento”, que a su vez consta de las siguientes subramas:

* almacenamiento_backup
* almacenamiento_bd
* almacenamiento_bkp
* almacenamiento_mongo_luis
* almacenamiento_panel_roger
* almacenamiento_panel
* almacenamiento_travis

Cada rama posee sus propias modificaciones con respecto a la rama principal. No todas harán merge con la principal (almacenamiento), sólo las que se consideren con funcionalidad plena o con modificaciones satisfactoria reflejarán los cambios con la principal.

Para que una rama pueda hacer merge con la principal, el contenido de esta ha de considerarse apto para pasar a producción, por lo que el código que contiene no puede tener errores, de ningún tipo, que impidan su ejecución. Además, cabe destacar que no se modificarán otros módulos bajo ningún concepto, sólo el de almacenamiento.

A la hora de hacer merges, se revisarán todos los conflictos, y se solucionarán respetando en todo momento el código de las otras personas. Esto es: sólo se modificará el código de la persona que está haciendo el commit, y antes de tocar el código de otra persona, se le comunicará mediante las vías pertinentes (vía telefónica o a través de algún servicio de mensajería instantánea), justificando su acción.

Una vez se haga un merge con la rama principal, se testeará el funcionamiento de la aplicación y se comprobará que se ejecuta con el comportamiento esperado (accediendo a las distintas opciones de nuestro módulo).

Cuando todos los miembros del equipo hayan logrado hacer merge y se hayan resuelto todos los conflictos, nuestro compañero Ángel hará el último merge con la rama MASTER de Giratina, para así aplicar los cambios en el entorno de producción junto al resto de grupos, para así conglomerar todas las nuevas funcionalidades junto a las del resto de equipos.

Aplicaremos la misma política de merges internos con la rama principal: respetaremos siempre el código existente en la aplicación, modificando únicamente el nuestro, sólo modificando el de la otra parte si es estrictamente necesario (notificando a la otra parte y justificándolo).

Una vez realizado el merge con la rama principal, se comprobará el funcionamiento GLOBAL de la aplicación, no sólo de nuestro módulo, ya que se alterará código modificado por otras personas y nuestras modificaciones podrían entrar en conflicto con código ajeno.

La aplicación EGC-Giratina/decide es un fork de la aplicación EGCETSII/decide, que a su vez lo es de la aplicación principal wadobo/decide, por lo que los derechos originales de la aplicación pertenecen a Wadobo. Además, Wadobo ha sido otorgado con una licencia exclusiva por la GNU Affero General Public License 3.0 para poder usar decide para uso comercial, poder distribuir el software, modificarlo, patentar su uso y darle uso privado, con limitaciones en su responsabilidad y garantía otorgadas. Se puede acceder a la siguiente URL para obtener más información acerca de la licencia otorgada, así como lo anteriormente mencionado:

https://github.com/wadobo/decide/blob/master/LICENSE

Nosotros, al tener un fork de este proyecto, se nos concede esta misma licencia.

## Gestión de despliegue

Como se comentó anteriormente, para la etapa de desarrollo la aplicación se desplegó en un entorno virtual(virtualenv) para poder ir probando en un servidor local las modificaciones que se iban realizando en el código en tiempo real.

Esto se ha hecho así para comprobar de inmediato y revertir si fuera necesario, ya que se han modificado áreas críticas del proyecto (la base de datos y algunas áreas del módulo de visualización, además de añadir una página principal).

Para en entorno de pruebas, se utilizó Codacy y Travis asociado al repositorio en Git cuando se hicieron commits. Los commits que se han ido haciendo en las ramas que no han sido la principal han sido para ir subiendo el progreso de los desarrollos de manera constante. Cuando se finalizaron los desarrollos, los futuros commits han sido para acondicionar la plataforma para las pruebas (en cada una de las subramas). Hemos procurado hacer que cada una de las ramas que al final hicieron merge con la principal, superaran todas las pruebas que venían de base con la plataforma (en local), además de las de Travis y las que nosotros agregamos manualmente.

Esto fue posible ya que al inicio del proyecto se asociaron y vincularon las cuentas de Git, Travis y Codacy. Una persona (Ángel) fue el administrador de estas conexiones e integraciones, y fue quien otorgó permisos al resto de miembros para que pudieran operar con estas dos herramientas (proporcionándoles el token). Esto se decidió así para tener un mejor control de las pruebas de integración que se iban realizando.

Se procuró para el despliegue en productivo corregir todos los errores y que el análisis de la calidad realizado por Codacy fuera lo suficientemente satisfactorio.

Por último, para el despliegue en productivo, lo hicimos en Heroku ya cuando Travis pasara todas las pruebas correctamente. Travis tras ejecutar las pruebas envía los resultados por correo a las personas designadas. Si las pruebas pasan bien, Heroku automáticamente lanzará la aplicación y hará que sea accesible para todo el mundo, sin intervención por nuestra parte.

Cabe destacar, como se hizo anteriormente, que al ser una cuenta gratuita de Heroku, el rendimiento de la app es muy deficiente, en algunos casos siendo hasta imposible el interactuar con ella. Esto no es indicativo de que la aplicación no funcione por culpa de errores de desarrollo, sino que simplemente que la capacidad de Heroku es muy limitada para nuestro tipo de cuenta.

En total, se han hecho 3 tipos de despliegue: uno en local, en un entrono virtual (utilizado para el desarrollo, a cargo de cada uno), otro en el repositorio para Travis y Codacy (utilizado por aquellas personas que ejecuten pruebas de código y de funcionamiento de la aplicación) y por último, un despliegue en productivo ejecutado por Ángel tras hacer merge con todas las ramas, ya con la aplicación completamente operativa y funcional.

El orden de los despliegues es ese mismo: local en entorno virtual, Travis/Codacy y por último, productivo. Es imperativo haber realizado los anteriores antes de pasar al siguiente, como mínimo, para haber comprobado el funcionamiento de la aplicación.

Toda la gestión del despliegue fue aprobada por los miembros antes de la etapa del desarrollo, y después de conocer las herramientas a utilizar.

## Gestión de entregas

A lo largo del proyecto, se han realizado varias entregas de la aplicación por parte de todos los miembros: tanto externas como internas.

De manera interna, se han realizado entregas por cada rama que ha querido hacer merge con la principal (almacenamiento), para añadir funcionalidad.

Cuando la funcionalidad se consideraba finalizada, entonces se producía una entrega. La persona entonces anunciaba que había finalizado con el desarrollo. Al ser una entrega de nuestro equipo para nosotros mismos, se considera una entrega interna, y simplemente se hacía commit de ella en Git y se hacía merge de la rama finalizada con la principal de almacenamiento. Esta entrega se hacía para certificar que los desarrollos de funcionalidades habían finalizado.

Al no haber realizado integración con ningún equipo, no se han producido entregas externas con nadie durante la etapa del desarrollo. Si se hubiera producido alguna, entonces se hubieran documentado (se habría incluido la razón de la entrega, el grupo que recibe la entrega, el grupo que la cede y la fecha). Una entrega puede realizarse por integración para combinar funcionalidades, o simplemente por arreglar errores que hayan aparecido en otros módulos por una implantación que se haya realizado por nosotros en nuestro módulo.

Posteriormente, teníamos una entrega externa por cada rama también cuando se pasaban exitosamente las pruebas de Codacy y de Travis, recopilando el código en Git. Esta entrega tenía como fin hacerse para certificar que las pruebas eran exitosas. Esta entrega también es interna a nuestro proyecto, ya que no hay nadie más involucrado.

Por último, la última entrega se considera una entrega externa, ya que es fusionar todas las ramas a la principal de almacenamiento, y posteriormente a la master de Giratina. Una vez se hayan terminado todas las pruebas (y por consiguiente todos los desarrollos) y la aplicación se considere lista para el despliegue, se procederá subiéndola a Heroku, y se considerará realizada la entrega final, con el despliegue realizado en producción (listo para el último milestone, el M4).

Para esta última entrega, a aplicación ha debido pasar toda validación pertinente y haber superado todo requisito de pruebas, al menos de nuestro módulo (ya que no podemos controlar las pruebas y modificaciones que hacen el resto de los grupos tras haber hecho ellos merge en la rama master de Giratina).

Como podemos comprobar, la gestión de entregas está estrechamente vinculada a la gestión del despliegue, ya que una entrega bajo nuestro criterio se considera un despliegue realizado con éxito tras haber aplicado todas las modificaciones para cerrar una etapa (etapa de desarrollo, etapa de pruebas y etapa de producción).

## Ejercicio de propuesta de cambio

En este apartado se va a describir el procedimiento que se debe seguir para realizar un cambio en Decide-Giratina-Almacenamiento.

Los pasos que se deben seguir son los siguientes:

En primer lugar, luego de que el equipo tenga acordada la implementación del cambio, se creará un issue, añadiendo las etiquetas que correspondan. Este será asignado con la mayor brevedad posible a la persona escogida por el equipo para desarrollar el cambio en cuestión. La issue deberá añadirse al equipo correspondiente (EGC-Giratina-Almacenamiento) en la columna To do.

Si la persona del equipo designada para la issue no tiene ningún otro issue asignado deberá crear una rama (con un nombre orientativo a la issue) para trabajar en dicha rama. En caso de disponer ya de una rama de trabajo, el mismo valorará la posibilidad de crear una nueva o de seguir trabajando en la suya según la necesidad que considere oportuna. 

En cuanto la persona del equipo que tenga asignada dicha issue, empiece a trabajar en ella, se deberá mover la issue en GitHub Projects de To do a In progress.

Los commits solo se efectuarán una vez el issue esté arreglado, o en caso de ser una funcionalidad sea implementada. O en su defecto si una parte del issue o la implementación funcionan y están testadas se podrá realizar un commit como punto de “salvado”. 

Una vez terminada la issue, se procederá a comprobar que funciona correctamente desplegado en todos nuestros entornos de trabajo. Si el resultado es satisfactorio se procederá con el merge a la rama de la que dependa.

Para la realización del merge, es preciso primero realizar un git checkout “nombre de la rama de un nivel inferior” y se realizará un git pull origin “nombre de la rama a mergear”(NOTA: para el merge con nuestra rama principal “Almacenamiento”, solo Ángel González Pérez está autorizado para ello).

Una vez solucionados los posibles conflictos se realiza un commit para salvar la fusión de ramas. 

En el merge hacia nuestra rama principal (almacenamiento) Ángel González Pérez será el encargado de solventar los posibles conflictos con la ayuda si fuera necesaria del autor de dicho/s issue/s. Una vez solucionados los conflictos, se realizarán todo tipo de pruebas en servidor local para verificar que en el merge no se ha perdido ninguna funcionalidad o ha aparecido algún problema. Si existes algún problema Ángel González Pérez y el responsable del issue tratarán de resolverlo. 

Una vez comprobadas las funcionalidades se realizará un commit para salvar el merge y darlo por bueno.
 
Para finalizar el procedimiento, se moverá la issue en el project de GitHub de In progress a Done.

## Conclusiones y trabajo futuro

A lo largo de toda la carrera, esta es la primera vez en las que nos encontramos con que tenemos que trabajar con un proyecto de gran tamaño, incidiendo sólo en una parte de él (un módulo). Por lo que nos hemos visto obligados a realizar tareas de las que no teníamos conocimiento o que no estábamos familiarizados. 

En concreto, este proyecto nos ha servido para aprender nuevos aspectos en el desarrollo de software que la mayoría del equipo no conocíamos su existencia, como la automatización de pruebas(Travis, flake, Codacy o locust) o el despliegue en plataformas cloud como Heroku. Por otra lado, tuvimos que aprender Django, ya que ninguno había utilizado ese framework anteriormente, sin embargo hemos visto que la curva de aprendizaje es lenta inicialmente y una tenemos una buena base se puede avanzar más rápidamente.

Al no estar acostumbrados a trabajar con grupos de tanta gente, la comunicación con todos los miembros de la organización fue difícil, esto, junto a la falta de tiempo, hizo que la gran parte de equipos no se pudiera integrar el trabajo de cada módulo. Aunque dentro de nuestro módulo había una mejor comunicación, también tuvimos dificultades a la hora de reunirnos, ya que era difícil concertar un día y hora que nos fuese conveniente para todos los del equipo, aun así se han podido solventar la mayoría de problemas e incidencias que han ido surgiendo.

De todos modos, por la estructura seguida en clase hemos aprendido, aunque sea solo a grandes rasgos, el procedimiento y la carga de trabajo que ello significa. El mayor problema que hemos detectado es que en muchas opciones que teníamos de mejora, implicaba la integración con más de un equipo. Si la coordinación dentro de nuestro propio módulo ya era dificultosa por los distintos horarios y quehaceres, en cuanto sumamos la variable de la integración se dificulto más. 

Como conclusión, en la que coincidimos todo el equipo, sacamos una visión de lo que es un proyecto en común donde trabaja mucha gente. Por desgracia puede que no lleguemos a poder apreciar la magnitud de este sea por el escaso tiempo o por otras dificultades.

Esta simulación nos permite ver de antemano las dificultades con las que tendremos que lidiar el día de mañana en nuestro futuro lugar de trabajo. 

Una funcionalidad nueva que podría ser desarrollada para el siguiente año es el cambio en la identificación del usuario, actualmente se basa en generar un número de forma secuencial al crear uno nuevo, pero si se usara el DNI o otro documento de identificación(que nos asegurare que el usuario es único) por ejemplo 11111111A, y la obligatoriedad de guardar su edad. Estos cambios nos permitirían una mayor facilidad al administrar y visualizar los votos, por ejemplo se podrían realizar búsquedas en las votaciones según la edad o la nacionalidad,y también se podrían limitar por las mismas.

Otra funcionalidad que ha quedado pendiente de implementar ha sido el poder loguearse en la vista de “changevote” para poder acceder (de forma privada y segura) a el historial personal de votos, dada la falta de tiempo no ha sido posible implementar el login.
