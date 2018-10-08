## DATAGRAMAS
Algunas aplicaciones que se escriben para el intercambio de información a través de la red, no requieren un canal pto a pto confiado como el ofrecido por TCP.

En lugar de ello, estas aplicaciones pueden beneficiarse de un modo de comunicación que envíe mensajes independientes de información, cuya llegada y orden de llegada no estén garantizados.

El **Protocolo UDP** proporciona un modo de comunicación en red, por medio del cual las aplicaciones intercambian paquetes de datos.

Un **datagrama** es un mensaje independiente y auto-contenido, que se envía a través de la red, y cuyo arribo, tiempo de arribo y contenido no están garantizados. Las clases DatagramPacket y DatagramSocket del paquete java.net implementan la comunicación mediante datagramas independientes del sistema, utilizando UDP.
***
## El protocolo UDP
proporciona comunicación NO GARANTIZADA entre dos aplicaciones a través de la red. UDP no es orientado a conexión como TCP.

En una comunicación basada en datagramas, como UDP, cada paquete contiene el número de puerto de su destino y UDP enruta el paquete hacia la aplicación apropiada.

los números de puertos al igual que en TCP van de 0 a 65535, de 0 a 1024 están restringidos para su uso. Debe tenerse claro que los números de puerto TCP y UDP son totalmente independientes. se puede tener un servidor TCP y un UDPP escuchando el mismo número de puerto.
***


