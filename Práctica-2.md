![Portada](https://github.com/CarlosCruceta/LTAW-Practicas/blob/main/P0/P2.jpg)
# Índice

* [Manual de usuario](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-2/#Manual-de-usuario)
* [Documentación técnica](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-2/#Documentación-técnica)
* [Enlace Repositorio P2](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-2/#Enlace-Repositorio-P2)
* [Licencias](https://github.com/CarlosCruceta/LTAW-Practicas/wiki/Práctica-2/#Licencias)

# Manual de usuario
En esta práctica he desarrollado una aplicación web que funciona como tienda on-line. Es una mejora de nuestra tienda de la P1 Touch&Groove, la cual amplía sus características. En mi caso, se han añadido las siguientes características:
* Base de datos y páginas dinámicas
* Login
* Carrito de compra

Para poder abrir la aplicación, sigue los siguientes pasos:

* Instala Node.js en tu ordenador.
* Descarga la carpeta P2 del repositorio en local, abre una terminal en ella y escribe "node tienda.js".
* Introduce en cualquier navegador (Chrome,Firefox,etc...) la URL: http://localhost:9090/

Una vez estamos dentro de la aplicación podremos observar cada producto con su imagen y precio. Si pasamos el cursor por encima de cualquiera de ellos aparecerá un botón que nos redirigirá a la propia página del producto.

En la parte superior derecha de nuestra página principal encontramos un botón de *Login*. Si lo pulsamos se nos redirigirá a un formulario que nos pedirá un nombre de usuario. En nuestra base de datos ya contamos con dos usuarios previamente registrados para hacer las pruebas:

* root
* KaseO

En el caso de introducir un usuario correcto volveremos a la página principal pero esta vez registrados, por lo que la página nos dará la bienvenida con nuestro nombre en la parte superior derecha. Además, al estar registrados, cuando accedamos a la página de cada producto, además de observar su imagen, precio  y descripción (extraidos de la base de datos) encontraremos un botón que nos permitirá añadir el producto en cuestión a anuestro carrito de la compra. Cada vez que añadimos un producto al carrito el precio total aumentará, mostrando la suma total de los productos que hemos añadido al carro. También podremos eliminar productos del carrito.

En el caso de introducir un usuario incorrecto la página nos avisará y nos dará la opción de volver a la página principal o al formulario de login de nuevo. Cuando no estemos registrados y accedamos a la página de un producto no tendremos la opción de añadirlo al carrito.

Además, si introducimos el recurso /ls, que es una puerta trasera, se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal. Si introducimos cualquier otro recurso la aplicación nos devolverá una página de Error 404 Not Found.

# Documentación técnica
## Funcionalidades implementadas
* Base de datos y páginas dinámicas
* Login
* Carrito de compra

## Mejoras
* Puerta trasera. Si introducimos el recurso /ls,se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.
* Diseño Front-end avanzado. Se han añadido transicciones y efectos hover para las imágenes y botones mediante css.
## Ficheros
* tienda.js: JS de nuestro servidor, se encarga del backend de la página.
* index.html: HTML de la página principal sin registrarse.
* styles.css: CSS de la página principal sin registrarse.
* error.html: HTML de la página de error 404 Not Found.
* error.css: CSS de la página de error 404 Not Found.
* akai.css: CSS de la página del producto Akai MPC X SE sin registrarse.
* akai.html: HTML de la página del producto Akai MPC X SE sin registrarse.
* akai.js: JS de la página del producto Akai MPC X SE sin registrarse.
* maschine.css: CSS de la página del producto NI Maschine MK3 sin registrarse.
* maschine.html: HTML de la página del producto NI Maschine MK3 sin registrarse.  
* maschine.js: JS de la página del producto NI Maschine MK3 sin registrarse.
* novation.css: CSS de la página del producto Novation Circuit Tracks sin registrarse.
* novation.html: HTML de la página del producto Novation Circuit Tracks sin registrarse.
* novation.js: JS de la página del producto Novation Circuit Tracks sin registrarse.
* fonts: Fuentes utilizadas para el estilo de las páginas.
* imagenes: Imágenes utilizadas en las distintas páginas. 
* index_user.css: CSS de la página principal tras registrarse.
* index_user.html: HTML de la página principal tras registrarse.
* index_user.js: JS de la página principal tras registrarse.
* login.css: CSS de la página de login.
* login.html: HTML de la página de login.
* error_login.css: CSS de la página de fallo de login.
* error_login.html: HTML de la página de fallo de login.
* akai_user.html: HTML de la página del producto Akai MPC X SE tras registrarse.
* akai_user.js: JS de la página del producto Akai MPC X SE tras registrarse.
* maschine_user.html: HTML de la página del producto NI Maschine MK3 tras registrarse.
* maschine_user.js: js de la página del producto NI Maschine MK3 tras registrarse.
* novation_user.html: HTML de la página del producto Novation Circuit Tracks tras registrarse.
* novation_user.js: JS de la página del producto Novation Circuit Tracks tras registrarse.
* product_styles.css: CSS de las páginas de los tres productos sin registrarse.
* user_products_style.css: CSS de las páginas de los tres productos tras registrarse.
* tienda.json: Base de datos en JSON de la tienda, cuenta con usuarios, productos y pedidos.


# Enlace Repositorio P2
[Enlace Repositorio P2](https://github.com/CarlosCruceta/LTAW-Practicas/tree/main/P2)

# Licencias
![Licencia](https://github.com/CarlosCruceta/LTAW-Practicas/blob/main/P0/licencia.png)
