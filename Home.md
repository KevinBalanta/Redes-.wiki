***
# Qué es una Red?
***
## "Es un sistema de comunicación que permite el intercambio de información entre un conjunto de dispositivos autónomos"
***
### en una red se puede compartir:
***
información, BD, gráficos, entre otros.
***
## Ventajas del trabajo en una red
***
* reducción del costo y tiempo
* comunicación corta y a distancia
* mejora de la disponibilidad de la información
* mejora los procesos de la organización y las comunicaciones
***
## sus componentes
***
* servidores: proporcionan recursos compartidos
* clientes: solicitan y tienen acceso a recursos compartidos
* medios: forma como se conectan los dispositivos
* recursos: archivos, impresoras, computadores, ....
***
## Clasificación de las redes
***
* Redes de área local (LAN)
* Redes de área amplia (WAN)
* Redes metropolitanas (MAN)
***
## Estructura de una red
***
### patrón geométrico que se da entre la conexión de los enlaces y los nodos
***
## Componentes:
***
* Host: nodos que son completamente funcionales (propósito general)
* Nodo: pueden ser computadores, impresoras, equipos de conexión (enrutadores, switches,..)
* Enlaces: unen los nodos, gralmente son cables o una red inálambrica
***
## Tipos de redes
***
* punto a punto: todos los equipos son semejantes "iguales", no existe un administrador.
* Redes basadas en servidor: funciona con un servidor dedicado, el cual es el nodo que presta servicio a todos los demás.
***
## INTERREDES (conectar redes)
* Equipos asilados: satisface las necesidades de las personas
* Equipos en red: Resuelve problemas de áreas funcionales
* Red institucional: Resuelve problemas de la organización
* Red de redes: Resuelve problemas de las organizaciones
*surge el termino INTERNETWORKING, el cual permite conectar redes distintas.
***
## Redes Basadas en Niveles (proceso de intercambiar datos)
la estructura de la red se puede pensar como un conjunto de niveles que entre todos resuelven un problema.
la idea es que cada capa brinde servicios a las capas superiores.
***
## Modelo de referencia
herramienta conceptual o esquema que permite definir el alcance, la estructura y la arquitectura de un sistema.
(Define los niveles y la forma en que se interrelacionan los niveles)
## Protocolo de comunicaciones
es un conjunto de reglas y procedimientos ya establecidos por una red para que se presente comunicación con otra.

Existen muchos protocolos con diversas tareas y propósitos, que poseen diferentes ventajas y desventajas.

Los protocolos pueden funcionar en diversos niveles OSI y cada nivel establece que función debe cumplir el protocolo.
***
### Pila de protocolos: cuando varios protocolos funcionan juntos.
***
Para transmitir los datos sobre una red, se debe dividir en pasos sistemáticos cada paso tiene sus protocolos, en el equipo emisor los pasos deben hacerse de arriba hacia abajo y en el receptor de abajo hacia arriba.
***
## Equipo emisor:
> Se divide los datos en paquetes más pequeños para ser manejados por el protocolo, y se agrega información de direccionamiento en los paquetes, y prepara los datos para su transmisión a través de a tarjeta de red. 
***
## Equipo receptor:
> Se realizan los mismos pasos, pero en orden contrario, saca del cable los paquetes de datos, trae los paquetes de datos por la tarjeta de red y elimina de los paquetes de datos toda la información agregada por los emisores, copia los datos, y pasa los datos reagrupados en formato utilizable.
***
## PROTOCOLOS MAS IMPORTANTES:
1.	Protocolos ISO
2.	Arquitectura de redes de sistemas
3.	DECnet de digital
4.	Netware de novell
5.	AppleTalk de apple
6.	Protocolos TCP/IP
***
## Tipos de niveles:

1.	Nivel de aplicación
2.	Nivel de presentación 
3.	Nivel de sesión 
4.	Nivel de transporte
5.	Nivel de red
6.	Nivel de alcance
7.	Nivel físico

***
## Capas de red:  
Cada capa es un nivel diferente de abstracción entre el lo físico como los cables y la información que se transmite, las capas solo se comunican con la inmediatamente de arriba y la de abajo
***
* IP: fue un protocolo de desarrollo militar que permitía múltiples rutas
* Dirección IP: es un numero de 4 bytes, cuando se transmiten datos el paquete contiene la dirección de destino y la dirección de dominio
* Nombre de dominio: Nombre único que identifica a un sitio web
* Puerto: es una interfaz que permite comunicarse con un programa a través de una red.
***
## OSI (Open Systems Interconnection)
> es un modelo de referencia para la interconexión de sistemas abiertos, se convirtió en un estándar internacional que sirve como guia para la conectividad en red.
tiene 7 niveles:
***
## Niveles OSI
1. Nivel de aplicación: es el  que el usuario utiliza para interactuar con el software y hardware en la red, este se encarga de los servicios como:
* transferencia de archivos
* conexión remota a otros sistemas
* correo electrónico

2. Nivel de presentación: (traductor de red), éste se encarga del formato con el cual los mensajes se intercambian en el proceso, desde el emisor el convierte el mensaje en un formato intermedio, luego desde el receptor el los convierte en un formato útil para el nivel de aplicación de ese equipo, asi el usuario no se da cuenta en las diferencias de longitud de palabra, distintos caracteres, o diferentes formas de representación de información.

### Aquí se puede hacer la compresión de datos, para minimizar el número de datos que se deben transmitir. 

3.	Nivel de sesión: las sesiones se establecen cuando un equipo necesita recursos informáticos de otro, es una interfaz entre usuario y la red, gestionando la conexión de procesos remotos, además reconoce nombres y funciones para permitir que dos aplicaciones se conecten por la red.

### Aquí también se lleva a cabo el control de dialogo, controlando que lado transmite cuándo y por cuanto tiempo transmite

4.	Nivel de transporte: Establece controla y libera las conexiones de transporte, la unidad de datos que manejan son los PAQUETES O SEGMENTOS, aquí se aísla las capas más altas de los detalles de la comunicación, proporciona un canal libre de errores, aquí se divide mensajes grandes en paquetes y estos se ponen en otro paquete mejorando la eficiencia sobre la red. También está presente en la solución de problemas con la transmisión y recepción de paquetes

### El control de flujo: consiste en que los equipos transmitan la información a la misma velocidad, para que un equipo rápido no sature a un equipo más lento

5.	Nivel de red (3): se encarga del direccionamiento de mensajes y convierte las direcciones y nombre lógicos en direcciones físicas, define el enrutamiento desde el equipo de origen al destino, aquí la unidad de información que maneja son los datagramas, aquí las direcciones lógicas identifican un equipo en la red.

6.	Nivel de enlace (2): la unidad de transmisión que maneja son las tramas, y proporciona una transmisión libre de errores. En el emisor envía los datos desde el nivel de red al nivel físico, y en el receptor empaqueta los bits en tramas, este proporciona la transferencia sin errores de tramas de un equipo a otro, al enviar la trama se espera una confirmación del receptor, además hace supervisión física, corrige y retransmite.
* TRAMA: estructura lógica que contiene datos

7.	Nivel físico (1):  crea el circuito físico para que la información se mueva a través de él, la unidad de información que maneja son bits, se encarga esencialmente de transmitir los bits de un equipo a otro, además se especifican características físicas, eléctricas y funcionales, descripción de cables y conectores número de pines o la técnica de transmisión

•	Los niveles inferiores definen el medio físico, como colocar los bits en las tarjetas de datos y el cable de red, mientras que los superiores definen como tienen acceso las aplicaciones a los servicios de comunicación.
•	Los niveles están separados por limites llamados interfaces, las peticiones pasan de un nivel a otro por medio de la interfaz

***
## Direcciones IP
Permite identificar cada equipo dentro de una red o una red de redes.
Una vez se identifica el emisor y el receptor, se debe determinar en que forma se van a enviar los mensajes y la ruta que deben seguir.

### la versión 4 del protocolo IP es la más utilizada actualmente por las organizaciones,  

### 