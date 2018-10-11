### Capa de Transporte

## Los protocolos de transporte de internet: TCP
> UDP es un protocolo simple utilizado para las interacciones cliente/servidor y multimedia, pero no es confiable (no orientado a conexión - no se garantiza la llegada de los datos), por lo que en internet se usa más otro protocolo TCP.
***

## Introducción a TCP

el Protocolo de Control de Transmisión se diseñó para proporcionar flujo de bytes confiable de extremo a extremo a través de una interred no confiable. TCP se diseño para adaptarse de manera dinámica a las propiedades de la interred y sobreponerse a muchos tipos de fallas.

* cada máquina que soporta TCP tiene una entidad de transporte TCP , ya sea una biblioteca, un proceso de usuario o sea parte del kernel. En todos los casos maneja los flujos TCP e interactúa con la capa IP.

***
## El modelo del servicio TCP
***
## El protocolo TCP
***
## El encabezado del segmento TCP
***
## Establecimiento de una conexión TCP
En tcp las conexiones se establecen mediante el acuerdo de tres vías.
Para establecer una conexión, uno de los lados espera en forma pasiva una conexión entrante mediante la ejecución de las primitivas LISTEN,ACCEPT en ese orden.
Las conexiones en TCP son full-duplex es decir, en ambas direcciones



