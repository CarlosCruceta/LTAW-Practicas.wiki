![Portada](https://github.com/CarlosCruceta/LTAW-Practicas/blob/main/P0/P1.jpg)
# Índice

* [Manual de usuario](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-1/#Manual-de-usuario)
* [Documentación técnica](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-1/#Documentación-técnica)
* [Enlace Repositorio P1](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-1/#Enlace-Repositorio-P1)
* [Licencias](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-1/#Licencias)

# Manual de usuario
En esta práctica he desarrollado una aplicación web que funciona como tienda on-line. La tienda se llama Touch&Groove y ofrece tres productos diferentes. Estos tres productos son máquinas de producción musical digital de uso profesional.
Para poder abrir la aplicación, sigue los siguientes pasos:

* Instala Node.js en tu ordenador.
* Descarga la carpeta P1 del repositorio en local, abre una terminal en ella y escribe "node tienda.js".
* Introduce en cualquier navegador (Chrome,Firefox,etc...) la URL: http://localhost:9090/

Una vez estamos dentro de la aplicación podremos observar cada producto con su imagen y precio. Si pasamos el cursor por encima de cualquiera de ellos aparecerá un botón que nos redirigirá a la propia página del producto. Dentro de la página del producto podremos observar una breve descripción, así como un carrusel de cuatro imágenes, cada una asociada a un texto que describe las características del producto. Para navegar por las distintas imágenes solo tenemos que seleccionar los diferentes botones que pueden observarse debajo de las imágenes. 
En la parte superior derecha encontramos un desplegable que nos permitirá volver a la página principal o la página del resto de productos.

Además, si introducimos el recurso /ls, que es una puerta trasera, se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal. Si introducimos cualquier otro recurso la aplicación nos devolverá una página de Error 404 Not Found.

# Documentación técnica
## Mejoras
* Puerta trasera. Si introducimos el recurso /ls,se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.
* Diseño Front-end avanzado. Se han añadido transicciones y efectos hover para las imágenes y botones mediante css. También, mediante JS, se han gestionado las animaciones de las imágenes y textos del carrusel de cada producto.
## Ficheros
* tienda.js: JS de nuestro servidor, se encarga del backend de la página.
* index.html: HTML de la página principal.
* styles.css: CSS de la página principal.
* error.html: HTML de la página de error 404 Not Found.
* error.css: CSS de la página de error 404 Not Found.
* akai.css: CSS de la página del producto Akai MPC X SE.
* akai.html: HTML de la página del producto Akai MPC X SE.
* akai.js: JS de la página del producto Akai MPC X SE.
* maschine.css: CSS de la página del producto NI Maschine MK3.
* maschine.html: HTML de la página del producto NI Maschine MK3.
* maschine.js: JS de la página del producto NI Maschine MK3.
* novation.css: CSS de la página del producto Novation Circuit Tracks.
* novation.html: HTML de la página del producto Novation Circuit Tracks.
* novation.js: JS de la página del producto Novation Circuit Tracks.
* fonts: Fuentes utilizadas para el estilo de las páginas.
* imagenes: Imágenes utilizadas en las distintas páginas. 

# Enlace Repositorio P1
[Enlace Repositorio P1](https://github.com/CarlosCruceta/LTAW-Practicas/tree/main/P1)

# Licencias
![Licencia](https://github.com/CarlosCruceta/LTAW-Practicas/blob/main/P0/licencia.png)

