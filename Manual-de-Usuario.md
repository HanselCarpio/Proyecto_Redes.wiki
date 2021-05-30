El software contiene dos proyectos: CLIENT_TFTP y SERVER_TFTP.

* CLIENT_TFTP cuenta con la parte gráfica y es donde los usuarios se pueden conectar al servidor, registrarse como nuevos usuarios, iniciar sesión y interactuar enviando y descargando imágenes desde / hacía el servidor.

* SERVER_TFTP cuenta con algoritmos para poder levantar un servidor TFTP y llevar a cabo las peticiones de los diferentes usuarios.

# Requerimientos

* Java Development Kit (Java SE 16): https://www.oracle.com/java/technologies/javase-jdk16-downloads.html

* Se puede utilizar cualquier ide para desarrollar en Java y en este caso, se desarrolló y ejecutó dicho lenguaje en Netbeans 12.4: https://www.apache.org/dyn/closer.cgi/netbeans/netbeans/12.4/Apache-NetBeans-12.4-bin-windows-x64.exe

* De igual forma, tambien se puede utilizar Visual Studio Code v1.56: https://code.visualstudio.com/Download

# Manual para Descargar y Preparar Proyecto

Teniendo los requerimientos necesarios instalados en la pc, procederemos a descargar la versión más reciente del proyecto, para ello es necesario dar clic en la fecha que esta ubicada en el botón de color verde "CODE" y luego de que se desplegué el menú, darle clic a al opción "DOWNLOAD ZIP"

![](https://user-images.githubusercontent.com/38017780/120114545-dc1cb700-c13c-11eb-9758-920782f3e380.png)

Luego de descargar correctamente el proyecto, lo colocamos en la ubicación de preferencia y se precede a descomprimir el .zip y se obtendrán los siguientes archivos

![](https://user-images.githubusercontent.com/38017780/120114737-cc51a280-c13d-11eb-8a57-b440a34da834.png)

Donde en la carpeta llamada "Proyecto Redes (B63727_B40425)" se encontrarán los archivos correspondientes al proyecto java

![](https://user-images.githubusercontent.com/38017780/120114807-16d31f00-c13e-11eb-875c-1776d4e3029e.png)

Luego de esto, abriremos Apache Netbeans y daremos en la siguiente opción para poder cargar los proyectos

![](https://user-images.githubusercontent.com/38017780/120115725-47b55300-c142-11eb-9bfe-9535477f6f57.png)

Luego, buscaremos la ubicación donde tenemos nuestro proyecto correspondiente

![](https://user-images.githubusercontent.com/38017780/120115831-daee8880-c142-11eb-9b6b-ed1cbcd62c5b.png)

El siguiente paso a seguir es el de seleccionar uno de esos dos proyectos, en este caso empezaremos con Client_TFTP, donde al abrirlo se desplegará una ventana emergente con una advertencia sobre librerías faltantes

![](https://user-images.githubusercontent.com/38017780/120116001-3fa9e300-c143-11eb-8151-a6895929fcd8.png)

En este punto debemos seleccionar la opción de solucionar problemas (Resolve Problems), donde nos aparecerá el siguiente cuadro

![](https://user-images.githubusercontent.com/38017780/120116027-5f410b80-c143-11eb-9b27-60e08957f331.png)

Una vez ahí seleccionamos el primer problema y le daremos a la casilla de resolver (Resolve) y se nos desplegará otra venta donde vamos a buscar la carpeta "MySQL Jar" que esta dentro de la carpeta que descomprimimos al principio

![](https://user-images.githubusercontent.com/38017780/120116177-163d8700-c144-11eb-88e0-73a4152a59fa.png)

Dentro de esa carpeta habrán 2 archivos de extención.jar que son las librerías faltantes, elegimos la opción correcta del problema a resolver y le damos a la opción de "Open"

![](https://user-images.githubusercontent.com/38017780/120116222-60266d00-c144-11eb-82ef-b13ab6adca7b.png)

Una vez realizado esto, repetimos los pasos para resolver el otro problema de faltante de librería

![](https://user-images.githubusercontent.com/38017780/120116347-fce90a80-c144-11eb-88e9-b72387408eaf.png)

Donde elegimos el otro archivo .jar que nos detalla en el margen superior, la misma ventana de búsqueda

![](https://user-images.githubusercontent.com/38017780/120116394-2bff7c00-c145-11eb-8fda-1f67b1f03a4a.png)

Luego de esto, se verá reflejado en la ventana, con un check, que los dos problemas ya están solucionados

![](https://user-images.githubusercontent.com/38017780/120116424-52bdb280-c145-11eb-8735-4b416552f64f.png)

Luego de terminado esto, procedemos a buscar el otro proyecto, que sería el de Server_TFTP

![](https://user-images.githubusercontent.com/38017780/120116474-8ef11300-c145-11eb-90ee-bbfe84334322.png)

Cuando abrimos este, se nos desplegara la misma ventana que nos indica los mismos errores de faltante de librerías

![](https://user-images.githubusercontent.com/38017780/120116499-b2b45900-c145-11eb-8557-446bce50f5dd.png)

Para resolver estos, tenemos que realizar los mismos pasos que con el Client_TFTP...

Una vez realizado, procedemos a verificar que todo este correcto, donde en la parte derecha de Apache Netbeans estará el menú de los dos proyectos y su respectivo despliegue de archivos. Aquí nos iremos a la opción de "Libraries" y tiene que aparecer de la siguiente manera

![](https://user-images.githubusercontent.com/38017780/120116619-340beb80-c146-11eb-8fd6-e6e7a3f0d90a.png)

Como parte del proyecto, estos archivos con extencion .jar son utilizados para la conexión desde java se necesita un Java Database Connectivity, más conocida por sus siglas JDBC, que es una API que permite la ejecución de operaciones sobre bases de datos desde el lenguaje de programación Java.

# Manual de Uso 

Una vez seguido todos los procedimientos para descargar e instalar el software , se esta listo para empezar a utilizarlo. Este manual de usuario es una guía paso a paso para que los usuarios puedan aprender de manera sencilla y rápida como hacer uso del programa.

## Ejecutar Servidor TFTP

El primer paso que debemos realizar para poder utilizar el software es ejecutar el servidor TFTP , para esto debemos seleccionar el proyecto en el IDE instalado y dar clic en ejecutar. Una vez ejecutado el proyecto el servidor se va a ejecutar en segundo plano y va a estar listo y a la espera de clientes mandando peticiones para enviar y/o recibir imágenes. 

## Ejecutar cliente TFTP




