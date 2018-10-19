### NAT (NETWORK ADDRESS TRANSLATION)

> se crea debido a la escasez de IPv4

funciona de forma en que un proveedor (isp) asigna una sola IP a un hogar, y el NAT permite que todos los equipos de esta red interna utilicen la misma IP para salir a internet.
las IP privadas (internas LAN) hacen uso de 3 rangos de direcciones IP:
* 10.0.0.0 - 10.255.255.255/8 (16,777,216 hosts)
* 172.16.0.0 - 172.16.255.255/12 (1,048,576 hosts)
* 192.168.0.0 - 192.168.255.255/16 (65,536 hosts)

La caja NAT realiza las transformaciones de las direcciones ip privadas a la ip publica asignada por el isp, además le asigna un puerto de conexión al host que sale a internet.

### CIDR (CLASSLESS INTERDOMAIN ROUTING)

> es utilizado para reducir los tamaños de las tablas de enrutamiento

se combinan varios prefijos pequeños en prefijos más grandes 


### Protocolos de Internet

> Además el IP que se utiliza para la tranferencia de datos, internet tiene varios protocolos de control complementarios que se utilizan en la capa de red, como ICMP, ARP, DHCP. 
***
## ICMP: Protocolo de mensajes de control en internet

ICMP informa al emisor en caso de que algun paquete que haya enviado haya tenido problemas inesperados en el procesamiento en el enrutador. TIME EXCEEDED/ PARAMETER PROBLEM/ ECHO - ECHO REPLY...

> Es un protocolo que informa sobre un evento inesperado en el procesamiento de un paquete en un enrutador.

## ARP: Protocolo de resolución de direcciones

> Encargado de encontrar la dirección MAC que corresponde a una determinada dirección IP. (las máquinas luego de ejecutar ARP guardan los resultados en su caché)

## DHCP: Protocolo de configuración dinámica de host

Es un protocolo de red de tipo cliente/servidor en el cual el servidor le asigna una dirección IP de forma dinamica, es decir, una dirección aleatoria y de manera temporal.