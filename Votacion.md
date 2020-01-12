# Decide-Giratina-Votacion

## Miembros del grupo:
* [Juan Antonio de la Cruz Charro](https://github.com/Juanant1998)
* [Manuel Recio Real](https://github.com/ManuelRecio) 
* [Jose Manuel Minuesa Reyes](https://github.com/Minuke)

## Secciones

1. [Indicadores del Proyecto](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Indicadores-del-Proyecto)
2. [Integracion con Otros Equipos](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Integracion-con-Otros-Equipos)
3. [Descripcion del Sistema](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Descripcion-del-Sistema)
4. [Vision Global del Proceso de Desarrollo](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Vision-Global-del-Proceso-de-Desarrollo)
5. [Entorno de Desarrollo](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Entorno-de-Desarrollo)
6. [Gestiond de Incidencias](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Gestion-de-Incidencias)
7. [Gestion del Codigo Fuente](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Gestion-del-Codigo-Fuente)
8. [Gestion de la Construccion e Integracion Continua](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Gestion-de-la-Construccion-e-Integracion-Continua)
9. [Gestion de Liberaciones, Despliegue y Entregas](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Gestion-de-Liberaciones,-Despliegue-y-Entregas)
10. [Ejercicio de Propuesta de Cambio](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Ejercicio-de-Propuesta-de-Cambio)
11. [Conclusiones y Trabajo Futuro](https://github.com/EGC-GIRATINA/decide/wiki/votacion/Conclusiones-y-Trabajo-Futuro)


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
