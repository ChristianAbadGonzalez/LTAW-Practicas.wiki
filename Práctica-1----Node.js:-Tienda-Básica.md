![](https://github.com/ChristianAbadGonzalez/LTAW-PRACTICAS/blob/main/P1/Wiki/Portada.png)  

# Documentación técnica  

**Servidor Web**
El servidor web se ha implementado utilizando nodejs. Dicho servidor se encuentra en el archivo server.js.  

Además se lleva a cabo la siguiente estructura:

* Implementación de los módulos-dependencias: 
* * url  

* * http  

* * fs  

La declaración del servidor web, que es donde esta esperando cualquier petición al cliente, esta alojado en el puerto **9090**.  

El servidor web, ha sido creado con la dependencia de **http** y **createServer** en función de retrollamada.  

Se analiza el recurso que el cliente solicita, donde se comprueba su extensión y así poder asignarle el mime correspondiente. Además, estos datos son mostrados por pantalla.  

Con la estructura **fs.readFile** se lleva a cabo la lectura asíncrona de los ficheros, donde devuelve dos tipos de repuesta:  

* 404 Not Found --> si no encuentra el recurso solicitado.  

* 200 OK si la recibe, para esto se utiliza **res.writeHead()**.  

Para lanzar el servidor se utilizan alguna de las dos instrucciones:  

* Usando npm: npm start  

* Usando node: node server.js   

**Navegador**  

El **front-end** de la tienda, es una tienda de ordenadores portátiles, formado por una página principal index.html, la cual tiene su propio archivo **css** para así definir el estilo de la misma (master.css). Dentro de esta página principal hay un total de **15** productos disponibles, donde cada uno tiene su propio fichero **html** y un **css** común para todos **(portatil.css)**.  

# Manual de Usuario  

Hola Usuari@, bienvenido a mi portal de compra de ordenadores portátiles.  

Antes de poder acceder al servidor web de compra de ordenadores portátiles, debes cumplir una serie de requisitos para poder acceder:  

* Instalar **node.js** en la versión más estable por el momento. la versión utilizada en el momento del desarrollo de las prácticas fue **16.14.2**.  

* Una vez instalado debes ejecutar el servidor con esta orden:
* * node server.js  

En el terminal donde hayas ejecutado dicha orden te deberían salir lo siguiente:  

* console.log('Port: ' + port)  

* console.log('Index URL: http://localhost:' + port + '/\n\n')  

Haciendo **ctrl + click** en el enlace/acceso del terminal o bien copiando dicha iteración en cualquier navegador web, te debería redirigir a dicho servidor web donde podrás realizar cualquier consulta de información de los productos.  

![Servidor Web](https://github.com/ChristianAbadGonzalez/LTAW-Practicas/blob/main/P1/Wiki/Captura%20de%20pantalla%202022-05-11%20113901.png)

# Autores  
* [Christian Abad González](https://github.com/ChristianAbadGonzalez)

![](https://github.com/ChristianAbadGonzalez/LTAW-PRACTICAS-21-22/blob/main/P1/Wiki/Logo%20URJC-GSyC.png)  

# Licencia  
![](https://github.com/ChristianAbadGonzalez/LTAW-PRACTICAS-21-22/blob/main/P1/Wiki/attribution-share-alike-creative-commons-license.png)  
