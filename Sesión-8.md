***
## Líneas Eléctricas
***
> Existe un tipo común de cableado además de los de telefonía y televisión, éste cableado es el de la línea eléctrica, estas líneas transportan energía eléctrica a las casas, y el cableado eléctrico se distribuye en las distintas tomas de corriente.
Tiempo atrás se pensó en la forma de usar las líneas eléctricas para la comunicación de datos (PLC Power Line Communication). Las compañías de electricidad han utilizado las líneas eléctricas para la comunicación de baja velocidad durante varios años.

 * La señal de datos está sobrepuesta en la señal eléctrica de baja frecuencia. 

 * Las señales eléctricas se envían a 50-60 Hz (frecuencia) y el cableado atenúa las señales de frecuencia mucho más altas (MHz) que se necesitan para la comunicación de datos de alta velocidad.

Las corrientes transitorias que se producen al encender y apagar los electrodomésticos crean ruido eléctrico a través de un amplio rango de frecuencias. A pesar de estas dificultades, es práctico enviar por lo menos 100 Mbps a través del cableado eléctrico en el hogar mediante el uso de esquemas de comunicación que resisten las frecuencias dañadas y las ráfagas de errores.


![](https://www.monografias.com/trabajos102/plc-power-line-communication/img15.png)
***
## Fibra óptica
***
> Tiene 3 componentes:
 *	La fuente de luz
 *	El medio de transmisión
 *	El detector
***
> Su funcionamiento:
Un pulso de luz indica un bit 1 y la ausencia de luz indica un bit 0

![](https://mgmdenia.files.wordpress.com/2014/01/reflexiontotal_2.jpg)

* es **Sistema de transmisión de datos unidireccional**
***
> El detector genera un pulso eléctrico cuando la luz incide en el
 * La fuente de luz genera los destellos que viajan y llegan al receptor, el receptor convierte la luz en un pulso eléctrico

**Fibra multimodal**: muchos rayos rebotan con ángulos diferentes.

**Fibra monomodal**: la luz se propaga en línea recta.

***

## Las fibras se pueden conectar de 3 maneras:
***
* Primera, pueden terminar en conectores e insertarse en clavijas de fibra. Los conectores pierden entre un 10 y 20% de la luz, pero facilitan la reconfiguración de los sistemas.
* Segunda, se pueden empalmar en forma mecánica. Los empalmes mecánicos simplemente acomodan los dos extremos cortados con cuidado, uno junto a otro en una manga especial y los sujetan en su lugar.
* Tercera, se pueden fusionar (fundir) dos piezas de fibra para formar una conexión sólida. Un empalme por fusión es casi tan bueno como una sola fibra, pero incluso en este caso se produce una pequeña cantidad de atenuación.

***
> En los tres tipos de empalmes se pueden producir reflejos en el punto del empalme; además la energía reflejada puede interferir con la señal.

Se utilizan 2 tipos de fuente de luz:
*	LED (Diodo Emisor de Luz)
*	Láseres semiconductores

![](https://qtxasset.com/files/sensorsmag/nodes/2015/19175/FIG_8_TABLE.jpg)


Comparación entre la fibra óptica y el alambre de cobre:

Fibra: 
*	Puede manejar anchos de banda mucho mayores que el cobre
*	Baja atenuación, repetidores cada 50 km
*	No afectan sobrecargas de energía, interferencia electromagnética ni los cortes en el suministro de energía, no afectan las sustancias corrosivas en el aire
*	Delgada y ligera
*	No tienen fugas de luz
*	Difíciles de intervenir

***
## Transmisión inalámbrica 
***
Solución para los dispositivos personales 
***
## El espectro electromagnético:
***
> Cuando los electrones se mueven, crean ondas electromagnéticas que se pueden propagar por el espacio (incluso en el vacío).
El físico inglés James Clerk Maxwell predijo estas ondas en 1865 y el físico alemán Heinrich Hertz las observó por primera vez en 1887.

**Frecuencia** : # de oscilaciones por segundo de una onda Hz (f)

**Longitud de onda**: espacio entre 2 máximos o mínimos consecutivos (λ)
***
> Al conectar una antena del tamaño apropiado a un circuito eléctrico, las ondas electromagnéticas se pueden difundir de manera eficiente y un receptor las puede captar a cierta distancia. **Toda la comunicación inalámbrica se basa en este principio**.
***
En el vacío, todas las ondas electromagnéticas viajan a la misma velocidad: **velocidad de la luz**, (**c**), y es de aproximadamente 3 3 108 m/seg.
***
En el cobre o la fibra, la velocidad baja a casi 2/3 de este valor y se vuelve ligeramente dependiente de la frecuencia.
La relación fundamental entre f, λ y c (en el vacío) es :  f.λ = c
## Espectro disperso
Segunda forma de **espectro disperso**: Espectro disperso de secuencia direccional la cual utiliza una secuencia de códigos para dispersar los datos sobre una banda de frecuencia ancha.
Su uso comercial es muy popular como una forma espectralmente eficiente de permitir que múltiples señales compartan la misma banda de frecuencia.

pueden recibir distintos códigos, un método conocido como CDMA (Acceso Múltiple por División de Código, del inglés Code Division Multiple Access)
*	CDMA forma la base de las redes de telefonía móvil 3G y también se utiliza en sistemas GPS 
## UWB (Banda - ultra ancha)
Un **tercer método de comunicación** con una banda más ancha es la comunicación **UWB** (Banda Ultra-Ancha). La UWB envía una serie de pulsos rápidos, los cuales varían sus posiciones para comunicar la información.
*	UWB se define como señales que tienen un ancho de banda de por lo menos 500 MHz o de al menos 20% de la frecuencia central de su banda de frecuencia.
*	la UWB tiene muy poca energía en cualquier frecuencia dada cuando se utiliza para **la transmisión de corto rango**
*	se utiliza en redes PAN (red de área personal) inalámbricas que operan hasta a 1 Gbps




