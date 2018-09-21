### CLIENTE/SERVIDOR
***
> En java no hay que preocuparse por el funcionamiento de los niveles de red y transporte que garantizan el establecimiento de una ruta entre emisor y receptor, sino de cómo utilizar los protocolos para establecer una conversación  ordenada entre 2 o más equipos de la red.
***
El esquema más utilizado para el intercambio de datos en una red es el esquema cliente/Servidor

***
## ¿Qué es cliente/servidor?

Es una arquitectura que nace en los 90´s como un requerimiento de competitividad 
Divide el procesamiento entre el cliente (GUI), un servidor,  y se conectan en red
El modulo llamador es el cliente, y el modulo llamado que es aquel que provee los servicios es el servidor.
***
## Proceso Cliente:

Interactúa con el usuario (front-end), y envia peticiones al servidor solicitándole que realice una tarea
Sus responsabilidades incluyen:
*	Manejo de GUI
*	Validación de datos
*	Despacho de solicitudes a los servidores
*	Interfaz entre el usuario y la aplicación
*	Manejo de recursos locales en la estación de usuario

Es considerado el elemento activo, ya que se encarga de iniciar la ejecución de todo el proceso de prestación de servicio
***
## Proceso Servidor:

Es considerado el elemento pasivo, ya que necesita un estímulo por parte del usuario y dar una respuesta a la petición
Sus responsabilidades son:
*	Recepción de solicitudes
*	Ejecución de solicitudes
*	Despacho de solicitudes
*	Manejo de la lógica del negocio
*	Back-end para tareas
***
El servidor puede ser de varios tipos:
•	Servidores de impresión
•	Servidores de archivos
•	Servidores de bases de datos
•	Servidores de groupware (trabajo en grupo simultaneo con lo mismos datos, documentos o modelos)
•	Servidores web
•	Etc.

***
## Tipos de arquitectura cliente/servidor

# Arquitectura de 2 niveles:

El cliente se comunica directamente con el proceso servidor y consta de 2 computadoras: un cliente y un servidor.


