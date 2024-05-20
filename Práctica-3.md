![Portada](https://github.com/CarlosCruceta/LTAW-Practicas/blob/main/P0/P3.jpg)
# Índice

* [Manual de usuario](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-3/#Manual-de-usuario)
* [Documentación técnica](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-3/#Documentación-técnica)
* [Enlace Repositorio P3](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-3/#Enlace-Repositorio-P3)
* [Licencias](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-3/#Licencias)

# Manual de usuario
En esta práctica he desarrollado una aplicación de chat web donde múltiples usuarios pueden hablar entre sí a través del navegador. que funciona como tienda on-line. Para el intercambio de datos entre los clientes y el servidor he utilizado la biblioteca socket.io. Además, la aplicación web se ha desarrollado utilizando el paquete express de Node. 

Para poder abrir la aplicación, sigue los siguientes pasos:

* Instala Node.js en tu ordenador.
* Descarga la carpeta P3 del repositorio en local e instala la aplicación junto a todas sus dependencias(Express,Socket.io,Colors). Para ello, abre una terminal en el directorio de la carpeta y escribe "npm i".
* Ejecuta el servidor, para ello, escribe "node chat.js" en el terminal.
* Introduce en cualquier navegador la URL: http://localhost:9090/

Una vez estamos dentro de la aplicación se nos dará la bienvenida y podremos observar un botón para acceder al chat. Tras pulsarlo se nos pedirá que introduzcamos un nickname. Este nickname no puede ser el mismo que esté usando ya un miembro del chat, en caso de introducir un nickname ocupado el programa nos avisará pidiéndonos que introduzcamos uno diferente.

Tras introducir un nickname correcto entramos al chat. En la parte central encontraremos un cuadro dedicado a los mensajes recibidos, el primero que observaremos será un mensaje del servidor que solo veremos nosotros dándonos la bienvenida de forma personalizada. Justo debajo encontraremos una entrada de texto donde escribiremos los mensajes que queremos enviar. Para enviarlos podemos pulsar en el botón *Enviar* o simplemente pulsar la tecla *Enter*.
Cada vez que enviemos un mensaje o lo recibamos del servidor o de otro usuario, lo visualizaremos en el cuadro superior, identificando al transmisor. También recibiremos un mensaje del servidor cada vez que alguien entre o salga del chat. Tdos los mensajes recibidos van acompañados de un sonido de notificación. *SI NO CONSIGUES ESCUCHARLO, COMPRUEBA QUE TU NAVEGADOR NO ESTÁ BLOQUEANDO EL AUDIO*, es algo bastante común.

Además, podemos enviar comandos especiales al servidor, estos mensajes solo los recibirá él y nos dará la respuesta oportuna, que, por supuesto, solo veremos nostros. Los comandos son los siguientes:

* /help: Muestra una lista con todos los comandos soportados
* /list: Devuelve el número de usuarios conectados
* /hello: El servidor nos devuelve el saludo (¡Hola!)
* /date: Nos devuelve la fecha

Para terminar, en la parte izquierda del chat encontraremos una zona donde aparecerán los usuarios que están dentro del chat en ese momento.

# Documentación técnica
## Funcionalidades implementadas
* Conexión al chat y comunicación entre usuarios
* Comandos especiales

## Mejoras
* Permitir que los usuarios tengan nicknames, únicos en cada sesión del chat.
* Sonidos incluidos cuando se reciben mensajes.
* Mostrar los usuarios que están conectados.
## Ficheros
* chat.js: JS de nuestro socket server
* chat.html: HTML de la página del chat
* client.js: JS encargado de manejar los clientes del socket
* login.html: HTML de la página de login
* package.json: Fichero JSON con la información del proyecto
* package-lock.json: Fichero JSON con las dependencias a instalar del proyecto
* styles.css: CSS de la página del chat
* sonido_notificacion.mp3: sonido de notificación que aparece al recibir un mensaje.

# Enlace Repositorio P3
[Enlace Repositorio P3](https://github.com/CarlosCruceta/LTAW-Practicas/tree/main/P3)

# Licencias
![Licencia](https://github.com/CarlosCruceta/LTAW-Practicas/blob/main/P0/licencia.png)
