## Multihilos
***
> El enfoque anterior de esperar todas las solicitudes mediante **el uso de un ciclo tiene un problema**, y es que no se puede atender los clientes de manera concurrente sino secuencial, para solucionar esto se utiliza el manejo de hilos.
***
***
## Sistemas operativos

> Todo programa se ejecuta en forma de un proceso, y el sistema operativo es el **encargado de la ejecución de los servicios** para los programas, de los recursos y de los comandos digitados por el usuario
***
## Administración de los recursos del sistema

Como administrador de los recursos del sistema, el **S.O** se encarga entre otras, de las siguientes actividades: 
* gestión de procesos 
* gestión de memoria 
* comunicación y sincronización entre procesos 
* gestión de los procesos de E/S 
* gestión de archivos
***

## Tipos de recursos

Existen diferentes clasificaciones para los recursos:
*	Físicos (dispositivos de entrada o salida, por ejemplo)  no físicos (como datos)
*	Que pueden ser compartidos o que no pueden ser compartidos

Una impresora es un recurso físico no compartido

Los recursos que no son físicos pueden ser o no compartidos

Los datos modificables deben de tener una restricción ya que si 2 tareas tratan de modificar un campo, no se garantiza la integridad de ésta
***
## Gestión de procesos

El S.O maneja una serie de operaciones que permiten definir y controlar la vida de un proceso, estas operaciones cambian el **estado del proceso** y brindan la información necesaria para que el S.O pueda realizar la tarea definida por el proceso.
Los diferentes estados que se manejan son: 
*	Nuevo (reconocido por el sistema, pero no posee recursos para iniciar su ejecución).
*	Listo (tiene los recursos, pero debe esperar el procesador).
*	En ejecución (se ejecuta). 
*	En espera (en espera de recursos, en este punto se necesita de una E/S).
*	Terminado (termina su ejecución y devuelve los recursos asignados)
Cuando una tarea deja de ejecutarse, es porque vuelve al estado listo o va a en espera o se termina.
***
## Gestión de memoria

Tenemos varias clases de memoria:

*	ROM: es la memoria que contiene las instrucciones básicas que el computador puede realizar (**sólo lectura**)
*	RAM: Es la mejora de trabajo, en ella se guarda la información del software que está en ejecución (**incluido sistema operativo**) y sus datos. **Modificable** en forma temporal (mientras el programa está en ejecución) y **volátil**, pues se pierde cuando no hay energía de alimentación.
*	Memoria secundaria: es permanente (disco duro) o temporal (usb), además se puede modificar, crear o eliminar información dentro de ella. 

> El **administrador de memoria** presta servicios, generalmente relacionados con el **uso de memoria RAM**:
*	Solicitar memoria
*	Liberar memoria (dejar en recursos disponibles)
*	Compartir memoria (memoria compartida para comunicación entre programas)

***

## Comunicación y sincronización entre procesos:

Un usuario puede hacer que el computador haga varias cosas para él:
*	Ejecutar un programa que haga varias cosas simultaneas
*	Ejecutar varios programas al mismo tiempo
*	Un programa que a su vez realice más tareas simultáneamente
 
> Para esto debe de existir cierto tipo de interacción o comunicación entre procesos Ej: GUI.
***
## Construcción y ejecución de los programas:

El código escrito por un desarrollador se traduce a un lenguaje que entiende el S.O, y éste se encarga de convertirlo en lenguaje máquina con instrucciones que pueden ser ejecutadas por el hardware.
La ejecución de un programa utiliza : **procesador y memoria**
***

## Multihilos:

Multihilos permite que un programa haga varias cosas simultáneamente
La **diferencia entre multihilo y multiproceso**: cada proceso tiene un conjunto completo de variables, mientras que los hilos las comparten.

***

¿Que son hilos?

Un computador que parece estar haciendo cosas simultáneamente en realidad lo que hace es correr un proceso en cierto tiempo, guardar el estado y seguir con otro de una manera muy rápida, poco visible para el ojo humano.
Un hilo puede encargarse de multiples funciones
Son muy útiles a la hora de manejar varias acciones y para el **procesamiento en paralelo** ( varios procesos ejecutándose simultáneamente en una máquina) 

***

## Multihilos en java

Java hace uso de múltiples hilos en:
*	Activar el recolector de basura, mientras se ejecutan aplicaciones de usuario.
*	Separar la GUI de las funcionalidades.

> Java permite el uso de varios hilos para los procesos en paralelo y que puedan compartir recursos para su funcionamiento.

> Clases en java para implementar Hilos:
*	Java.lang.Thread
*	Java.lang.Runnable

***
## La clase Thread:

Pertenece al paquete java.lang, **permite crear clases que se pueden ejecutar como un hilo independiente**  dentro de la máquina virtual de java y el S.O , además contiene todos los métodos para controlar los estados de la clase.

Cuando se desea que una clase tenga su propio hilo de ejecución, se debe heredar de la clase Thread.
Su ejecución ya no depende del main sino del run()

 >  class Hilo extends Thread {
Public void run(){
Instrucciones que debe realizar el hilo
}
}
***

## Constructores:
Al heredarse de la clase Thread:

*	Thread()
Construye un nuevo hilo, sobreescribir el método run() para especificar operaciones a realizar.
*	Thread(String nombre)
Especifica un nombre para el hilo
*	Thread(Runnable objetivo)
El objeto runnable se convierte en un objeto de la clase Thread, asi se pueden utilizar todos los métodos de Runnable y el run() va a pertenecer al objeto.
*	Thread(Runnable obj, String name)
***
## Métodos:

**Métodos de la clase Thread** que permiten controlar el estado del hilo en su tiempo de vida.

*	void run()
se sobreescribe, adicionando el código que se quiere ejecutar.
*	void start()
es el encargado de separar los recursos necesarios para la ejecución del hilo
*	static void sleep(long miliseg)
*	boolean isAlive()
*	final void join(): **obliga al hilo principal a esperar el hilo que invocó éste método**
*	final synchronized void join(long miliseg)
*	void interrupt(): sólo genera un interrumpted exception cuando el hilo está sleep
*	static boolean interrupted()
*	boolean isInterrupted()
*	boolean isInterrupted(boolean clearInterrupted)
*	void setPriority(int nuevaPrioridad): mínima, normal, máxima
*	static void yield(): el hilo renuncia si hay otros de mayor prioridad seleccionados para ejecución
*	final void wait(): espera hasta que otro hilo llame al método notify().

***
## La interfaz Runnable

**Otra forma de crear un hilo**

* 	class Hilo2 implements Runnable{
public void run(){
}
}
Sólo posee el método run(), razón por la cual es necesario “**embeber**” los objetos de esta clase en una instancia de la clase Thread, para que se permita utilizar métodos como start(), stop() para el control del hilo.
* 	Thread hiloContenedor = new Thread(new Hilo2());
Una práctica común es iniciar el hilo en una misma declaración:
* 	new Thread(new Hilo2()).start()


>	la clase Thread puede proporcionar métodos que la interfaz Runnable no, por lo que se realiza la implementación de la interfaz cuando la clase del hilo necesita heredarse de otra clase.
***
## Los ESTADOS de un hilo son:

*	new (nuevo)
*	runnable (ejecutable)
*	blocked (bloqueado)
*	dead (muerto)
***
## Hilos nuevos:
Se crea el hilo pero aun no se ejecuta
## Hilos ejecutables:
Una vez que se ha invocado el método start(), no significa que ya está en ejecución, sólo que esta listo para que el S.O le asigne tiempo en el procesador para ejecutarse.

## Hilos bloqueados:
*	alguien llama al método sleep del hilo
*	el hilo llama una operación que genera un bloqueo de E/S, una operación que dependa de estos recursos.
*	El hilo trata de agarrar un objeto que ya ha sido agarrado por otro.
>	Un hilo puede pasar de bloqueado a ejecutable terminando la actividad que lo tenia bloqueado.
Se puede arrojar una excepción IllegalThreadStateException si se invoca un método en el hilo que es incompatible con su estado.

## Hilos muertos:
*	Su método run termino de ejecutarse (muerte natural)
*	Una excepción no capturada (muerte abrupta)
***
## Interrupción de los hilos:

> Un hilo no trabaja continuamente, ya que puede estar en estado bloqueado para dar a otros hilos la posibilidad de que hagan sus trabajos, y no se da cuenta si debe terminar, aquí es donde el método interrupt() entra en acción.
Un hilo interrumpido debe decidir cómo reacciona frente a la interrupción, dando las instrucciones en la parte del catch.
UN HILO DEBE DE ESTAR DORMIDO PARA QUE SE PRODUZCA LA INTERRUMPED EXCEPTION
***
Agregarle synchroized a un método hace que no pueda ser modificado por más de uno a la vez
