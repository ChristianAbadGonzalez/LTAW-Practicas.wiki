# Índice
  * Documentación Técnica.  
    * Back End.  
    * Front End.  
    * Mejoras Introducidas.  

  * Manual de Usuario.  
  * Autor.  
  * Licencia.  

# DOCUMENTACIÓN TÉCNICA  
En esta práctica hemos realizado un Mini-Chat, para dicha práctica hemos implementado:  
1. Servidor - (server.js).
2. Cliente - (client.js).
3. Chat - (chat.html).
4. Diseño - (chat.css).  

## Back End  
  **Servidor**  
  
  El servidor web programado hace uso de las siguientes dependencias:  

  * **express**  
  * **app**  
  * **http**  
  * **socket.io**  

  El servidor web tiene actuación o esta alojado en el puerto **9090**.  
  
  Dicho servidor web tiene programadas una serie de respuestas animadas para cada uno de los siguientes iteraciones:  

    /help: el servidor envía todos los comandos disponibles.  

    /list: el servidor responde con el número de usuarios conectados.  

    /date: el servidor envía la fecha.  

    /hello: el servidor responde con un saludo personalizado.

    /user-list: el servidor responde con los nombres de los usuarios conectados.


  En el caso de que el comando no exista, el servidor responderá con:  
  
  **no command named /COMANDO try with /help to see all commands**  

  Siendo **COMANDO** el comando enviado por el usuario.  

  Si un usuario abandona la sala, el servidor informa a todos los usuarios de su marcha.  

**Cliente**

En la parte del cliente hemos obtenido los elementos de la interfaz, hemos declarado la variable audio con el sonido que se reproducirá cada vez que llegue un mensaje y la variable user, que es el nombre del usuario que está en el chat, por defecto si no se introduce ningún nombre es **undefined**.

Después creamos el websocket, recibimos el mensaje, lo muestra por pantalla.  

El envio de mensajes entre clientes esta implementados de las siguiente manera:  

 y ejecuta el sonido. Al pulsa intro, se envía mensaje al servidor y el mensaje actual se borra del display para seguir mandando mensajes.


## MANUAL DE USUARIO  
Ante de comenzar a realizar cualquier operación u ver el contenido de esta práctica,  
debes tener en cuenta, que debes tener instalados esta serie de **paquetes-dependencias**. 
Debido a que se trata de un **servidor web**, el cual esta construido con **nodejs**.

    * npm i websocket  
    * npm i socket.io  
    * npm i express  
    * npm i start  
    * npm i test  

Todos y cada uno de estos paquetes de **nodejs**, los puedes instalar desde el propio terminal  
de **Visual Studio Code**.

Para ejecutar el servidor web debes utilizar estos comandos:

    * Usando npm: npm start  

    * Directamente con node: node server.js  
 
Tras lanzar el servidor podemos acceder al chat haciendo **ctrl + click** desde la siguiete url  
o bien copiando dicha url en tu navegador web:

**http://localhost:9090/**  

Podras ver un servidor web como este:  

![](https://github.com/ChristianAbadGonzalez/LTAW-Practicas/raw/main/P3/Chat/wiki/chat-1.png)

Para poder acceder como usuario al chat, deberas introducir  
un nick de usuario para que los demás usuarios que esten conectados puedan identificarte.  

Como puedes ver en la siguiente representacion:  

[Representación Visual](https://github.com/ChristianAbadGonzalez/LTAW-Practicas/raw/main/P3/Chat/wiki/video.mp4)  

El usuario podrá realizar peticiones al servidor con información varia, estas peticiones vendrán precedidas de / seguidas de un comando, los comandos aceptados son:

    /help: el servidor envía todos los comandos disponibles.  

    /list: el servidor responde con el número de usuarios conectados.  

    /date: el servidor envía la fecha.  

    /hello: el servidor responde con un saludo personalizado.

    /user-list: el servidor responde con los nombres de los usuarios conectados.

En el caso de que el comando no exista, el servidor responderá con:

**no command named /COMANDO try with /help to see all commands**  

Siendo **COMANDO** el comando enviado por el usuario.  

Si un usuario abandona la sala, el servidor informa a todos los usuarios de su marcha.

Para enviar mensajes se acepta:  

1. Botón **ENVIAR**.
2. Tecla **ENTER**.  

## Tipos de mensaje:

> hello: el mensaje que envia el cliente al servidor, con el nick que se quiere utilizar.  

> welcome: mensaje que envia el servidor como respuesta al mensaje hello,  
  si el nickname que envia el cliente no se repite.  

> used: mensaje que envia el servidor como respuesta al mensaje hello,  
  si el nickname que envia el cliente se repite.  

> msg: mensaje que envia el cliente al resto de clientes.  

> cmd: mensaje para el uso de los comandos descritos arriba.  

> disconnect: mensaje que envia el cliente al servidor cuando se desconecta,  
  el servidor envia un mensaje msg a todos los clientes indicando su marcha.