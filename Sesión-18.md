## DATAGRAMAS
Algunas aplicaciones que se escriben para el intercambio de información a través de la red, no requieren un canal pto a pto confiado como el ofrecido por TCP.

En lugar de ello, estas aplicaciones pueden beneficiarse de un modo de comunicación que envíe mensajes independientes de información, cuya llegada y orden de llegada no estén garantizados.

El **Protocolo UDP** proporciona un modo de comunicación en red, por medio del cual las aplicaciones intercambian paquetes de datos.

Un **datagrama** es un mensaje independiente y auto-contenido, que se envía a través de la red, y cuyo arribo, tiempo de arribo y contenido no están garantizados. Las clases DatagramPacket y DatagramSocket del paquete java.net implementan la comunicación mediante datagramas independientes del sistema, utilizando UDP.
***
## El protocolo UDP
proporciona comunicación NO GARANTIZADA entre dos aplicaciones a través de la red. UDP no es orientado a conexión como TCP.

En una comunicación basada en datagramas, como UDP, cada paquete contiene el número de puerto de su destino y UDP enruta el paquete hacia la aplicación apropiada.

los números de puertos al igual que en TCP van de 0 a 65535, de 0 a 1024 están restringidos para su uso. Debe tenerse claro que los números de puerto TCP y UDP **son totalmente independientes**. se puede tener un servidor TCP y un UDPP escuchando el mismo número de puerto.
***
## Que es un DATAGRAMA?

En contraste, las aplicacione que se comunican utilizando datagramas envía y reciben paquetes de información completamente independientes. No necesitan un canal punto a punto dedicado. El envío y entrega de los datagramas a su destino no está garantizado. como tampoco, el orden de su arribo.

En gral, un **datagrama UDP** es un mensaje independiente y auto-contenido, que se envía a través de la red, y cuyo arribo, tiempo de arribo y contenido no están garantizados.

El paquete java.net contiene 3 clases que ayudan a la escritura de programas java que utilizan datagramas para enviar y recibir mensajes a través de la red:

* DatagramSocket
* DatagramPacket
* MulticastSocket

Diferencias de la implementción de comunicación Cliente/Servidor utilizando TCP Y UDP:

1) Al utilizar UDP no se cuenta con un "canal" confiable de comunicaciones, (no sockets). Por esta razón, es necesario el uso de la clase **DatagramPacket**, que se encarga de empaquetar muy bien la información que se va a "colocar" en la red. 

2) La segunda es que se conserva el concepto de Socket, como "puerta lógica" por donde entra y sale información, pero ahora se habla de sockets UDP, para esto se utiliza la clase **DatagramSocket**.

3) La tercera es que a pesar de que también se utilizan las dos clases tanto para cliente como para servidor (DatagramPacket y DatagramSocket) lo que varía son sus parámetros de creación, dependiendo de la acción que se este haciendo (enviando o recibiendo).

* una aplicación puede enviar y recibir DatagramPackets a través de un DatagramSocket.

## DatagramPacket

permite empaquetar los mensajes, ya que representa una unidad de información con todos los datos necesarios para que pueda llegar a su destino final.

1.  Constructores:

*  DatagramPacket(byte buf[], int long): se utiliza para recibir datos a través de un DatagramSocket. Un buzón de entrada de datos.

*  DatagramPacket(byte buf[], int long, InetAdress dir, int puerto): es utilizada por un DatagramSocket para determinar a donde se enviarán los datos del paquete. Un buzón de salida de datos.


2. Métodos de instancia:

Es posible obtener información del estado interno de un DatagramPacket. Permiten un acceso completo a la dirección de destino y número de puerto de un paquete, además de sus datos y su longitud:

*  InetAdress getAdress(): devuelve la dirección IP del destino. se utiliza habitualmente para envíos.
* int getPort(): devuelve el número del puerto remoto hacia el cual va dirigido el DatagramPacket.
* byte[] getData(): devuelve el arreglo de bytes con los datos contenidos en el datagrama. Se utiliza para recuperar los datos del datagrama después de haberlo recibido.
* int getLength(): devuelve la longitud de los datos válidos contenidos en el arreglo de bytes, que se obtendrían con el método _getData()_ .


## DatagramSocket

Esta clase se utiliza tanto para enviar, como para recibir DatagramPackets. Luego de crear un DatagramSocket, se pueden enviar y recibir paquetes.

Como UDP es no orientado a conexión, sólo se utiliza un único DatagramSocket para enviar paquetes a diferentes destinos y recibirlos. No hay forma de controlar los equipo de los cuales se enviará el mensaje, simplemente se reciben todos los que esten direccionados hacia el puerto y dirección del computador.


1. Constructores

* DatagramSocket() throws SocketException: Crea un DatagramSocket con un número de puerto elegido de forma aleatoria, generalmente se utiliza del lado cliente.
* DatagramSocket(int puerto) throws SocketException: crea un DatagramSocket, esta vez se asigna el # de puerto, generalmente se utilizado de lado del servidor.
"para enlazar un puerto libre aleatorio, el parámetro del número de puerto es igual a cero"

* DatagramSocket(int puerto, InetAdress local) throws SocketException: crea un DatagramSocket que escucha en el puerto especificado y se enlaza a la dirección local "local". Este constructor es útil cuando el servidor tiene más de una tarjeta de red y se desea especificar a la aplicación cúal de ellas se desea utilizar.

2. Métodos de instancia

la clase DatagramSocket proporciona métodos para enviar y recibir DatagramPackets, y métodos para cerrar el DatagramSocket, obtener información acerca de la dirección local y fijar un tiempo límite de recepción.

* void send(DatagramPacket paquete) throws IOException

Envía el paquete "paquete" hacia la red. si se intenta enviar paquetes hacia un destino inalcanzable, es posible que se genere una IOException.

* void receive(DatagramPacket paquete) throws IOException

Recibe un único paquete UDP, dentro del DatagramPacket especificado en el parámetro "paquete". Se espera que el paquete determine la dirección IP y el puerto de su origen, su contenido y la longitud de los datos. Este método espera hasta recibir correctamente un paquete o hasta que se alcance el timeout.

el método receive va a utilizar un DatagramPacket vacío ("buzon de entrada") el cual se encargará de recibir al DatagramPacket que es enviado desde el emisor.

* InetAdress getLocalAdress(): Devuelve la dirección local a la cual se encuentra enlazado el DatagramSocket.
* int getLocalPort(): Devuelve el número del puerto en el cual el DatagramSocket está escuchando.
* void close(): cierra el DatagramSocket.
* InetAddress getInetAddress(): Este método devuelve la InetAddress a la cual está conectado el DatagramSocket, o null en caso de que el DatagramSocket no este conectado.

* int getPort(): Devuelve el puerto al cual está conectado el DatagramSocket, o -1.


Existen diversos protocolos que usan UDP:

* Real Time Streaming Protocol(RTSP): este protocolo es usado para el control del media Streaming.
* Routing Information Protocol(RIP): determina la ruta que es usada para transmitir paquetes
* Domain Name System(DNS): este protocolo busca un nombre de dominio de internet y retorna su dirección IP
* Network Time Protocol(NTP): este protocolo sincroniza relojes en internet


Además de los métodos adicionales para modificar los valores por defecto que esté utilizando el protocolo UDP 


