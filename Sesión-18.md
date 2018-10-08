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

1) Al utilizar UDP no se cuenta con un "canal" confiable de comunicaciones 





