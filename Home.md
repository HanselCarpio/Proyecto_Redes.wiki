# Descripción del Proyecto

El presente proyecto es elaborado con el fin de realizar un programa que sea capaz de enviar imágenes, de cualquier formato y cualquier tamaño mediante una conexión cliente / servidor. Es importante recalcar que las imágenes se envían haciendo uso del protocolo TFTP y que a la hora del envío, las imágenes seleccionadas se dividen en n partes de forma aleatoria y cada parte se transmite de forma individual tanto desde el cliente como el servidor. 

Dicho software se realiza para la multinacional Corporación Límite Infinito, dado a que están necesitando un sistema para realizar copias automáticas de los archivos de los usuarios, y los últimos cambios que se realizan a los archivos. 

La Corporación Límite Infinito es una multinacional dedicada a la venta de productos básicos de alimentación y cuenta con una cadena de supermercados en Costa Rica, Chile, Japón, Holanda y Canadá. Las oficinas centrales de la empresa se encuentran en Berlín, Alemania. 

El software realizado en el lenguaje de programación JAVA , contiene dos proyectos: CLIENT_TFTP y SERVER_TFTP.

CLIENT_TFTP cuenta con la parte gráfica y es donde los usuarios se pueden conectar al servidor, registrarse como nuevos usuarios, iniciar sesión y interactuar enviando y descargando imágenes desde / hacía el servidor.

SERVER_TFTP cuenta con algoritmos para poder levantar un servidor TFTP y llevar a cabo las peticiones de los diferentes usuarios.

