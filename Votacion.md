# Decide-Giratina-Votacion

## Miembros del grupo:
* [Juan Antonio de la Cruz Charro](https://github.com/Juanant1998)
* [Manuel Recio Real](https://github.com/ManuelRecio) 
* [Jose Manuel Minuesa Reyes](https://github.com/Minuke)

## Secciones

0. Diario del Equipo
1. Indicadores del Proyecto
2. Integración con Otros Equipos
3. Descripción del Sistema
4. Visión Global del Proceso de Desarrollo
5. Entorno de Desarrollo
6. Gestión de Incidencias
7. Gestión del Bodigo Fuente
8. Gestión de la Construcción e Integración Continua
9. Gestión de Liberaciones, Despliegue y Entregas
10. Ejercicio de Propuesta de Cambio
11. Conclusiones y Trabajo Futuro

# 0. Diario del Equipo

A continuación se muestran las reuniones del equipo para organizar y desarrollar el proyecto Decide:

**Reunión 1 - anterior al M1:**
***

En la reunión se llevaron a cabo los siguientes puntos:

* Organización y división las tareas del proyecto de manera equitativa.   
* Lectura de documentación y aclaración de conceptos del proyecto.  
* Formas de gestionar la coordinación con otros equipos.  


**Reunión 2 - posterior M1:**
***

Hicimos un nuevo reparto de tareas entre los miembros que quedaron del grupo inicial (empezamos como cinco miembros y acabamos con tres). Esto supuso una mayor carga para todos, tanto de documentación como de código. Intentamos repartir las tareas de manera que cada uno se encargase de un incremento del proyecto y su documentación relacionada para facilitar así la elaboración de las tareas.

**Reunión 3 - posterior M2:**
***

Se habló de las dificultades que habíamos tenido a la hora de hacer nuestras tareas y posibles soluciones de estas para el avance del proyecto. También se habló con otros miembros de otros módulos para organizar la manera de integrarse de cara al M3.

# 1. Indicadores del proyecto
| Miembro del equipo | Horas| Commits| Issues | LoC | Test| Incremento|
| :------- | :------: | :-----: | :-------: | :------: | :-----: | :-----: 
| [Recio Real, Manuel](https://github.com/ManuelRecio)    | 30 | 0 | 4  | 0| 0 | X |
| [De la Cruz Charro, Juan Antonio](https://github.com/Juanant1998)   | 60 | 21   | 4 | ~120 | 4 | Votaciones binarias |
| [Minuesa Reyes, Jose Manuel](https://github.com/Minuke) | 30 | 0  | 6 | 0 | 0 | X |


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

- Commits: Commits realizados por los miembros del equipo
- LoC (líneas de código): Lineas producidas por el equipo (se incluye el símbolo ~ para indicar una medición aproximada).
- Test: Test realizados por el equipo.
- Issues: Issues gestionadas dentro del proyecto y que han sido gestionadas por el equipo. Contamos una issue cuando un usuario ha trabajado de manera activa en la misma, independientemente de su creador.
- Incremento: Principal incremento funcional del que se ha hecho cargo el miembro del proyecto

# 2. Integración con otros equipos
El término "integración" hace referencia a una actividad de desarrollo de software que combina componentes de software diferentes en un sistema común. La integración deriva en su complejidad por el tamaño de cambios realizados en cada uno de los sistemas. Además, si dependemos directamente de otro módulo para completar nuestra implementación, su nivel de necesidad aumenta considerablemente. En nuestro sistema (giratina) hemos decido realizar una integración conjunta entre todos los módulos que lo componen independientemente de la necesidad, es decir, puede que el módulo censo no dependa directamente de votación, pero decidimos unir los sistemas para aumentar las funcionalidad general del proyecto.

En cuanto a la integración directa, el módulo de almacenamiento nos solicitó  permisos para integración directa. 

# 3. Descripción del Sistema
Decide es una plataforma virtual donde podemos gestionar múltiples votaciones. Podemos crear votaciones, registrarlas en un censo concreto, habilitarla y cerrarla en cualquier momento. La variedad de posibilidades para diseñar las distintas votaciones enriquecen nuestro sistema, de tal forma que podemos diseñar preguntas simple de si y no como respuesta, hasta cuestiones complejas con múltiples respuestas.

El sistema se desarrolla en la plataforma administrador de Django, y el lenguaje implementado para su desarrollo ha sido Python3. 

# 4. Visión global del entorno de desarrollo

El proceso de desarrollo se ha visto en distintas fases, de las cuales la relación objetivo – tiempo no ha sido la mas satisfactoria posible. El proceso contiene una finalidad objetiva con el fin de conseguir el cambio propuesto a implementar. El control de versiones es indispensable para el buen desarrollo del mismo. La herramienta empleada para ello ha sido el sistema de repositorios GitHub. La implementación del proyecto se ha llevado a cabo por el administrador Django y el lenguaje usado para ello ha sido Python3. Los cambios se han desarrollado de forma local, de esta forma podemos comprobar la compatibilidad del código implementado con el sistema, así no añadimos código innecesario al sistema. Conforme avanzamos, realizamos los commits pertinentes.

# 5. Entorno de desarrollo

Todos compartimos el mismo fichero de configuración en el repositorio común (requirements.txt) para poner en funcionamiento el proyecto:

- Django==2.0
- pycryptodome==3.6.6
- djangorestframework==3.7.7
- django-cors-headers==2.1.0
- requests==2.18.4
- django-filter==1.1.0
- psycopg2==2.7.4
- django-rest-swagger==2.2.0
- coverage==4.5.2
- django-nose==1.4.6
- jsonnet==0.12.1

Para poner en funcionamiento el proyecto Decide cada uno de los miembros del grupo hemos tenido que instalar y configurar postgres en cada uno de nuestros ordenadores, para ello creamos un rol que se llama 'decide' y le damos permisos para crear una base de datos llamada también 'decide'. Luego instalamos todo lo necesario presente en el fichero requirements.txt y para ello ejecutamos el comando `pip install -r requeriments.txt`. Ademas también tenemos que configurar el archivo `'/decide/local_settings.py'` tal y como vimos en la practica de configuración de Decide. Una vez hecho esto tenemos que crearnos un superusario con el comando `python3 ./manage.py createsuperuser` e introducimos las credenciales.

Para crear el entorno virtual nos dirigimos a '/decide/decide' y ejecutamos el comando: `python3 -m venv <nombre>`. Una vez creado nos vamos dentro del carpeta creada y nos metemos en la carpeta 'bin', usando `cd bin`  y ejecutamos el comando `source activate` (para salir del entorno virtual, debemos utilizar el comando `exit`). Tras eso, nos dirigimos a la carpeta en la que se encuentra Decide y ejecutamos `python3 ./manage.py makemigratons`, `python3 ./manage.py migrate` y `python3 ./manage.py runserver`.

El **IDE** que hemos usado ha sido el mismo para todos los miembros del equipo el cual ha sido _Visual Studio Code_, usando todos una maquina virtual con imagen de _Ubuntu_ (version 18.04)

# 6. Gestión de incidencias

Las incidencias en nuestro proyecto pueden surgir por el desarrollo del subsistema votación, de la integración con otros sistemas, depuración o refactorización del código. El proceso de incidencia sigue estos pasos:

1. Identificación de la incidencia.  
1. Documentar la incidencia lo máximo que se pueda con informes de error y posibles causas.  
1. Evolución de la incidencia.  
1. Cierre de la incidencia.  

**DESARROLLO DE UNA INCIDENCIA:**
***


- Cuando un usuario encuentra una _incidencia_, lo primero que debe hacer es dejar constancia de la misma, aportando documentación y posibles causas por las que dicha incidencia ocurre. Luego esa _incidencia_ es asignada al usuario o usuarios responsables y se marca una prioridad que puede ser baja, media o alta, teniendo mayor preferencia aquellas _incidencias_ con una etiqueta de prioridad alta, y una preferencia mas baja aquellas _incidencias_ con una etiqueta de prioridad baja. 

- Una _incidencia_ empieza siempre en la columna "To Do", cuando empieza a ser desarrollada se mueve a la columna "In progress" y cuando se acaba dicha incidencia se mueve hacia la columna "Done".

- Si durante el desarrollo de la _incidencia_ surgen nuevos problemas, hay que ir comentándolo en la tarea de dicha _incidencia_, para dejar constancia y para que otros miembros del grupo vean los problemas y puedan ayudar en caso de que el usuario responsable no sea capaz de solucionar el error. 

- Una vez que la _incidencia_ se ha solucionado, documentar que pasos se ha llevado a cabo para su solución por si en algún futuro le vuelve a ocurrir la misma _incidencia_ a otro usuario que le sirva de apoyo y pueda completar la tarea mucho mas rápido.

- En el caso de que sea un incidencia relacionada con otro subsistema, solo realizar los dos primeros pasos.



# 7. Gestión del Código fuente

Nuestro método para la gestión del código fuente esta basado en GitFlow, con diferencias para aplicarlo a nuestro modelo de gestión.

A raíz de la rama máster se ha creado una rama "**Votacion-develop**" de la cual surgirán todas las ramas de desarrollo del proyecto, asignando un nombre propio a cada una con el siguiente el patrón: "**Votacion-Usuario-feature**", donde Usuario es el nombre del desarrollador y feature es la característica nueva que implementa.

Los pasos a seguir para un desarrollador (llamemos a este usuario Usuario) que quiere implementar una funcionalidad nueva en el sistema (llamemos a esa funcionalidad votación dicotomica) son las siguientes: 

**1.** Crear una rama a partir de la rama Votacion-develop, llamada "Votacion-Usuario-VotacionDicotomica".  
**2.** Cuando acabe de implementar su funcionalidad, y ésta se haya probado adecuadamente, hacer un push y mergear con la rama Votacion-develop.  
**3.** Probar que funciona en la rama Votacion-develop y solucionar los conflictos o errores que se puedan generar (Si todo se ha hecho correctamente, no debería haberse generado ningún conflicto o error).  
  
_Cuando su sistema este completo y no tenga errores_, mergear la rama Votacion con la rama Master.

# 8. Gestión de la Construcción e Integración Continua
## Gestión de la Construcción

Para la gestión de la construcción, hemos basado el proyecto en la metodología "Git Flow", adaptando ciertos aspectos a nuestro caso concreto. En primer lugar, cada uno de los cambios que el equipo haga dentro del proyecto deberá crearse en una rama que se denominará de la forma: "Votación-Creador-Cambio", donde Votación es para que el resto de módulos puedan identificar fácilmente esa característica con nuestro módulo, "Creador" corresponde al nombre del usuario encargado de la característica que se implementa y "Cambio" es un nombre corto que se asocia a la característica en cuestión. Una vez que estas características se implementan y se prueban con resultado positivo (tanto pruebas en local como en Travis CI (ver sección de Integración Continua), se incluyen en la rama "Votacion-Develop" mediante un pull request.


## Gestión de la Integración Continua

Para la integración continua, como el resto de módulos de Giratina, usamos Travis CI.

### ¿Qué es Travis CI?

Travis CI es un servicio de integración continua que nos permite construir y probar nuestros proyectos. Es una herramienta muy util, pues además de permitirnos conocer si nuestros commits provocan fallos en la aplicación, permite acelerar los pull requests simplemente viendo si la rama que se intenta añadir es aceptada por Travis, para estar seguros de que el código que estamos metiendo en nuestra rama es estable.

### ¿Cómo funciona Travis CI?

Configurar Travis es muy simple, tan solo hay que seguir los siguientes pasos:
1. Desde la web de Travis CI, debemos asegurarnos de que nuestro repositorio está activado.
![Image](https://user-images.githubusercontent.com/43990163/72209190-061ffb80-34ac-11ea-8193-d7a49af67317.png)
2. Configurar el archivo .travis.yml, que debemos crear dentro de ./decide. El siguiente código es un ejemplo de un posible .travis.yml:
![image](https://user-images.githubusercontent.com/43990163/72209268-d6bdbe80-34ac-11ea-8319-dfe8670e80bf.png)
De este archivo, las secciones más importantes son:
* `Before_script`: En esta sección, podemos definir cualquier cosa que queramos que ocurra antes de que el script del archivo empiece a ejecutarse. En este caso, estamos estableciendo el usuario de la base de datos y asignándole un rol.
* `Install`: Esta sección nos permite instalar cualquier dependencia que vayamos a necesitar para la ejecución del script principal. En nuestro caso está instalando los requisitos que se localizan en el archivo "requirements.txt", y codacy-coverage, que es necesaria para ejecutar las pruebas en este ejemplo.
* `Script`: Aquí se ejecuta las órdenes principales de travis: podemos ver que es donde se ejecutan las pruebas (En el archivo que hemos tomado como ejemplo, las mismas se ejecutan usando codacy-coverage).

Podemos ajustar muchos parámetros dentro de este .travis.yml, como por ejemplo cómo queremos recibir notificaciones acerca del estado de nuestras builds, o ajustar Travis para que despliegue automáticamente en algún servicio.

3. Hacemos commit de nuestro .travis.yml y lo subimos al repositorio, entonces, Travis empezará automáticamente a probar la build correspondiente. Si entramos en la web de Travis durante el proceso, podremos ver el log, y ver en tiempo real las ejecuciones del mismo.
Una vez terminado el build, puede haber fallado o haber pasado las pruebas. En caso de que haya pasado las pruebas, saldrá en color verde:
![image](https://user-images.githubusercontent.com/43990163/72209424-4aac9680-34ae-11ea-8920-ef139b7fee57.png)
Y si no ha pasado:
![image](https://user-images.githubusercontent.com/43990163/72209442-792a7180-34ae-11ea-8668-f5beef21bf68.png)
Cuando nuestra build no pasa las pruebas de Travis, podemos encontrar 3 tipos de errores:
* `Errored`: La build ha fallado antes de llegar a la fase de Script.
* `Failed`: La build ha fallado durante la fase de Script
* `Cancelled`: El usuario ha cancelado la ejecución.

# 9: Gestión de liberaciones, despliegues y entregas

## Gestión de liberaciones y entregas 
Para las liberaciones y entregas del proyecto, seguimos el esquema de milestones que nos da la asignatura, marcando así cuatro fechas importantes:
1. M0: Inscripción de los grupos
 * V 18 Oct
1. M1: Sistema funcionando con incremento
 * L 21 Oct
2. M2: Taller de automatización
 * Semana del 16 de Diciembre 
3. M3: Entrega y defensa de proyectos
 * Lunes 13 de Enero 
4. M4: Mejoras
 * 31 Enero 

Para cada una de esos milestones, se preparará una versión del proyecto, correctamente anotada para identificarla.

### Nombrado de los entregables
Para nombrar los entregables, usamos el siguiente esquema:

DD-MM_vX_Votacion_giratina

Donde:
* DD representa el día de la entrega
* MM representa el mes de la entrega
* X representa el milestone correspondiente a la entrega.
# Gestión de despliegue
Para la gestión del despliegue, utilizamos Heroku.

## ¿Qué es Heroku?
Heroku es una plataforma como servicio (PaaS) que nos permite construir y operar con nuestras operaciones directamente en la nube. Además, puede funcionar de manera conjunta a Travis CI para asegurar una integración contínua completa: Al desplegar en nuestro repositorio, Travis empezará a analizar el build asociado, y si es correcto mandará a Heroku el despliegue de la aplicación.

## Como configurar Heroku
Primero, vamos a ver cómo configurar heroku sin la integración con Travis.

### Paso 1. Crear la aplicación
Lo primero es crear la aplicación en la que desplegaremos nuestro sistema. Esto podemos hacerlo directamente desde la consola de comandos, haciendo: 

`cd ruta_de_nuestro_repositorio`

`heroku create "nombre_deseado"`

Con esto, previo inicio de sesión en Heroku, se nos creará una aplicación con el nombre que hayamos escogido, y se asociará automáticamente a nuestro repositorio.

### Paso 2. Procfile

Heroku necesita un Procfile para funcionar. En este archivo, se pueden definir muchas cosas, como el servidor web de la aplicación, cosas que ejecutar antes del despliegue de la misma... A continuación, vemos un ejemplo de Procfile:
![image](https://user-images.githubusercontent.com/43990163/72209732-cd832080-34b1-11ea-9a7b-ee0081890567.png)

### Paso 3. Desplegar Decide

Una vez hechos los pasos anteriores, desplegar en Heroku es tan fácil como ejecutar:

`git push heroku master`

Y con este comando se desplegará, desde la rama master de nuestro proyecto, la aplicación.
NOTA: Si quisieramos desplegar desde otra rama distinta de nuestro repositorio, podríamos hacerlo usando:

`git push heroku rama_distinta:master`

### Paso 4. Terminar configuración de Decide

Una vez tengamos desplegado decide en Heroku, observaremos que no tenemos ninguna cuenta de administrador, por lo que no podremos loguearnos dentro del sistema. Para solucionar esto, es necesario crear una, y podemos hacer eso mismo desde la consola de comandos, accediendo a:

`$ heroku run -a nombre-app bash`

`$ ./decide/manage makemigrations`

`$ ./decide/manage migrate`

`$ ./decide/manage createsuperuser`

Con esto, accederemos a la consola de la aplicación y crearemos un superusuario que nos permitirá ejecutar nuestra labor de administrador correctamente.

## Integración con Travis.

Para integrar Travis y Heroku, es necesario realizar una serie de cambios, tanto en nuestro .travis.yml como en el archivo settings.py encontrado dentro de ./decide/decide.

### Archivo .travis.yml
En este archivo necesitaremos añadir, como mínimo, el nombre de nuestra aplicación en Heroku, el proveedor del servicio de despliegue (heroku), la estrategia a seguir (Git), y una api key que conectará las dos aplicaciones. A continuación, un ejemplo de un archivo .travis.yml:

![image](https://user-images.githubusercontent.com/43990163/72209832-315a1900-34b3-11ea-982d-8166f9e9afdd.png)

Además de lo anteriormente mencionado, el apartado On: Branch: permite seleccionar qué ramas son las que, al tener un build válido, deben ser desplegadas en Heroku.
NOTA: La api key se añade automáticamente al archivo .travis.yml si ejecutamos el siguiente comando:
`travis encrypt $(heroku auth:token) --add deploy.api_key` (Primero debemos haber creado la aplicación Heroku, para ello, podemos seguir los pasos que vimos anteriormente en la guía de despliegue sin integración con Travis).

### Archivo settings.py

En este archivo, será necesario ejecutar varios cambios, que citamos a continuación (los cambios han sido sacados de nuestro commit para permitir la integración entre Travis y Heroku):
![image](https://user-images.githubusercontent.com/43990163/72209872-d4129780-34b3-11ea-9c63-3d0279b0b8dc.png)

### Archivo travis_local_settings.py
Necesitaremos, por último, crear este archivo. Como base, podemos usar el archivo local_settings.py, encontrado dentro de ./decide.

Una vez hayamos efectuado estos cambios, tan sólo debemos hacer un commit con los cambios y subirlos al repositorio, y dejar que Travis haga el resto. Una vez el despliegue se haya ejecutado correctamente, debemos remitirnos al paso 4 de la guía de Heroku sin integración con Travis para terminar de configurar Decide.

# 10. Ejercicio de propuesta de cambio


Analizaremos todos los pasos que hay que seguir en nuestro proyecto para poder llevar a cabo un cambio y añadir una nueva funcionalidad al propio sistema. Todos los pasos que abarcamos desde la propia propuesta de cambio, alabada por el equipo de desarrollo, hasta su completa implementación al final del proceso.

El equipo crea un repositorio para gestionar las versiones y controlar el procedimiento. En GitHub podemos “forkear” y luego clonar un repositorio ya existente con la última versión de nuestro sistema, listo para añadir nuevas funcionalidades. 

La herramienta usada para gestionar el código es VisualStudio (con Python3) y un entorno virtual donde arrancar el servidor en localhost:8000. Con la configuración apropiada del local_settings.py ya podemos desplegar para comprobar que los cambios aplicados en el código de nuestro sistema. Aquí aplicamos un proceso iterativo: Si el cambio aplicado produce un resultado objetivo, podemos dar por concluido el proceso de programación, si no, debemos volver al entorno de desarrollo anteriormente mencionado para ejecutar un nuevo proceso de programación que acabe consiguiendo el cambio  deseado inicialmente. 

Una vez obtenido el cambio el proceso es bastante mecánico. Debemos actualizar nuestro repositorio para poder configurar la última versión del proyecto en cuestión.  Además en este proceso añadiremos una serie de pruebas que se ejecutarán con la herramienta Travis. Estas pruebas son archivos python, cuando utilizamos Heroku como herramienta de despliegue, accedemos mediante Travis, ejecuta estos archivos de prueba y dará una valoración de las mismas, donde se verán si son o no los resultados esperados por estas. 

En caso de “luz verde”, Heroku desplegará la ultima versión de nuestro sistema en ese commit y ya estará nuestra aplicación lista con el cambio propuesto implantado.



No todos los cambios son iguales

El proceso de cambio descrito anteriormente es a groso modo, un proceso general de cambio, aplicable a cualquiera, pero debemos tener precaución en este aspecto. El tamaño del cambio propuesto es una propiedad a tener en cuenta cuando valoramos esta posibilidad. Si el tamaño excede, los tiempos cambian considerablemente y los problemas que podemos encontrar a lo largo del desarrollo aumentan exponencialmente. En tal caso, una solución posible es la subdivisión de la misma en tareas mas simples a repartir entre todo el equipo de desarrollo. Esto a priori simplifica el cambio y consigue reducir el coste de tiempo y el conflicto.

Todo lo que ganamos dividiendo el cambio en varias tareas también se pierde a nivel de integración. Ahora tenemos que interactuar con el resto de miembros y sus respectivos cambios, cada miembro irá “commiteando” en su rama personal para después “pullrequest” a la rama master con el fin de unificar todas las subtareas en el cambio que originariamente se propuso.

Aquí se puede apreciar mucho mejor el significado de Integración Continua, aplicando sus reglas para poder llevar a cabo esta nueva funcionalidad de la mejor forma posible, interactuando correctamente con el resto del equipo evitando pisar otras versiones posteriores y no “aplastar” el código de otra subtarea diferente.

En estos commits debemos añadir como en el caso de una tarea simple una serie de pruebas a validar por Travis, cuando esté el proyecto en “luz verde” podemos mergear a master para unificar las diferentes partes de la tarea original. Aplicamos los mismos pasos y desplegamos en Heroku el proyecto actualizado con la nueva funcionalidad implementada.

# 11. Conclusiones y trabajo futuro

Las conclusiones finales sobre el trabajo realizado son bastantes positivas respecto al método de gestión que hemos usado a lo largo de su desarrollo. Aprendimos nuevas técnicas de gestión de tareas, además de poner en práctica el proceso de integración. La integración es sumamente importante cuando se trabaja con grandes proyectos y sobre todo con distintos equipos de trabajo, como ha pasado en nuestro caso. Con ello hemos descubierto que la limpieza y la buena gestión en las versiones del repositorio son básicas para el correcto planteamiento y posterior desarrollo de un buen proyecto software.

En cuanto al trabajo futuro, en caso de querer añadir futuras funcionalidades, el trabajo realizado nos servirá de base para ejecutar cualquiera de las mismas, siempre respetando los métodos de gestión y configuracón aprendidos.
