### Conmutación de la capa de enlace de datos
***
> Los **puentes** operan en la capa de enlace de datos, por lo que **examinan las direcciones de la capa de enlace de datos para reenviar tramas**. Como no tienen que examinar el campo de carga útil de las tramas que reenvían, pueden manejar paquetes IP al igual que otros tipos de paquetes, como AppleTalk. En contraste, los enrutadores examinan las direcciones de los paquetes y realizan su trabajo de  enrutamiento con base en ellas, por lo que sólo funcionan con los protocolos para los cuales se diseñaron.
***
## Usos de los puentes
> veamos algunas situaciones comunes en las cuales se utilizan los puentes:

* universidades y departamentos corporativos tienen sus propias redes LAN para conectar sus propias computadoras personales, servidores y dispositivos como impresoras. Dado que los objetivos de los distintos departamentos difieren.

*  la organización puede estar distribuida geográficamente en varios edificios, separados por distancias considerables. Puede ser más económico tener redes LAN independientes en cada edificio y conectarlas mediante puentes y unos cuantos enlaces de fibra óptica de larga distancia que tender todos los cables hacia un solo switch central.

*  tal vez sea necesario dividir lo que por lógica es una sola LAN en varias redes LAN individuales (conectadas mediante puentes) para manejar la carga


***
los puentes actúan como puertas contra incendios en un edificio, pues evitan que un solo nodo errático haga fallar todo el sistema
***
## 4.8.2 Puentes de aprendizaje

> dos redes LAN multiderivación (por ejemplo, redes Ethernet clásicas) se unen mediante una estación especial (el puente) que se sitúa entre ambas redes LAN.

los puentes pueden conectarse con estaciones punto a punto, o redes LAN multiderivación.
***

> Cuando se conectan por primera vez los puentes, todas las tablas de hash están vacías. Ninguno de los puentes sabe dónde se encuentran los destinos, por lo que utilizan un algoritmo de inundación: todas las tramas que llegan con un destino desconocido se envían por todos los puertos a los que está conectado el puente, excepto por el que llegaron. Con el paso del tiempo, los puentes aprenden dónde están los destinos. Una vez conocido un destino, las tramas destinadas para él se colocan sólo en el puerto apropiado; no se inundan

***

El algoritmo que usan los puentes es el de aprendizaje hacia atrás. Como ya mencionamos, los puentes funcionan en modo promiscuo y de esta manera pueden ver todas las tramas que se envían por cualquiera de sus puertos. 
***
Un proceso en el puente analiza de manera periódica la tabla de hash y purga todas las entradas que tengan más de algunos minutos de antigüedad. De esta manera, si una computadora se desconecta de su LAN, se traslada a otro lugar del edificio y se vuelve a conectar en algún otro lugar, en pocos minutos volverá a funcionar con normalidad, sin necesidad de intervención manual. Este algoritmo también significa que si una máquina está inactiva durante algunos minutos, el tráfico destinado a ella se inundará hasta que la máquina misma envíe una trama. 
***

