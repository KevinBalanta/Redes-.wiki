### MULTICAST SOCKETS

Además de la clase DatagramSocket, el paquete java.net también provee la clase MulticastSocket. La cual es utilizada para escuchar los paquetes que el servidor envía en modo multicast hacia múltiples clientes.

***

## ¿Qué es MultiCast?

> para la transmisión de mensajes a través de una red de comunicaciones, existen 2 tipos principales:

* punto a punto: donde los mensajes son enviados directamente desde un equipo origen a un destino específico.
* Broadcast: donde los mensajes son enviados desde el origen hacia todos los host conectados en la red. TCP soporta broadcasting, pero éste está limitado a la red local o subred.

> la transmisión **multicast** es un punto intermedio, ya que permite la transmisión desde el origen hacia una cantidad de host limitada, es decir, no lo envía hacia todos los host de la red.

IP soporta el servicio Multicast, utilizando las direcciones IP de clase D, las cuales se encuentran en el rango de 224.0.0.0 a 239.255.255.255. Cada una de estas direcciones identifica a un grupo de computadoras.
***
## Grupos Multicast IP

 la pertenencia a un **grupo** **Multicast** IP es un proceso dinámico. Un equipo puede unirse o abandanar un grupo en cualquier momento. Además un host puede ser miembro de un grupo indeterminado de grupos de multidifusión. Un equipo puede enviar datagramas hacia un grupo de multidifusión sin ser un miembro.

cada grupo de multidifusión tiene una dirección única, que pueden o no ser permanentes, las direcciones permanentes son asignadas por la autoridad de internet y estos grupos siempre existe, aún cuando no tengan miembros. Estas son llamadas "bien conocidas", pero además, existen las temporales, las cuales corresponden a grupos transitorios de multidifusión, este grupo es desechado cuando el número de integrantes llega a cero.

Existen además, unos niveles definidos para determinar el alcance del multicast. Esos niveles son:

0. No se soporta Multicast
1. Se  soporta el envío de mensajes multicast, pero no su recepción
2. Soporte total para multicast IP 

Cuando un proceso envía un paquete a un grupo Multicast, éste se envía a todos los host del grupo, pero **no se garantiza su recepción**.

***

## La clase MulticastSocket

para implementar la transmisión tipo Multicast, java utiliza la clase MulticastSocket, la cual hereda de DatagramSocket.

Un MulticastSocket equivale a un DatagramSocket con capacidades adicionales para unirse a los **grupos** de otros equipos multicast en internet.
***
## Constructores:

* MulticastSocket()throws IOException: crea un socket multicast, pero utiliza un puerto aleatorio para su funcionamiento.
* MulticastSocket(int puerto)throws IOException: crea un socket multicast y lo asocia a un puerto especifico.
***
## Métodos de instancia

* public void joinGroup(InetAddress direccionMulticast)throws IOException 💯  

permite a un equipo que se una  aun grupo multicast. (la dirección IP que se utiliza como parámetro debe ser de clase D, en el caso de IPv4 se encuentran en un rango de 224.0.0.1 a 239.255.255.254).

Cuando un equipo se une a un grupo multicast, este toma la dirección del grupo, es decir, recibirá todos los mensajes que vayan tanto a la dirección original (unicast) y su dirrección multicast.

* public synchronized void send(DatagramPacket paquete, byte ttl)throws SocketException, IOException 

para enviar los mensajes al grupo multicast, correspondiente a la dirección del paquete. El segundo parámetro se refiere al tiempo que va a durar el paquete en la red,a la espera de un receptor válido, luego de esto el paquete se descartará.

Recuerda: para enviar un paquete a un grupo multicast NO es necesario hacer parte del grupo multicast, si se quiere recibir los paquetes que llegan al grupo SI es necesario hacer parte de éste.

* public void leaveGroup(InetAddress direcMulticast)throws SocketException

//socket.leaveGroup(group);

Recuerda: un host puede pertenecer a varios grupos multicast a la vez

* public void setInterface(InetAddress direccionIP)throws SocketException

Este método se utiliza para los host con más de una tarjeta de red, el cual les permite definir la dirección IP que desea utilizar para las comunicaciones multicast.

* public InetAddress getInterface()throws SocketException

permite obtener la dirección IP a la que se encuentra ligado el MulticastSocket.
***

## Creación de aplicaciones Multicast con java

cuando se van a enviar datos a un grupo multicast, la implementación es similar a como se hace con Datagramas, con **la única diferencia de que es posible asignar un tiempo de vida para los paquetes.**

Para poder recibir paquetes multicast, el equipo debe tener creado un MulticastSocket por medio del cual pueda unirse a la dirección IP que identifica al grupo. 

**la recepción de los paquetes es igual** a DatagramSockets, con la diferencia de que **al finalizar las operaciones, debe abandonarse el grupo y cerrar el MulticastSocket.**





 




***

***
