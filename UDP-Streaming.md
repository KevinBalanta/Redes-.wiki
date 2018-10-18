UDP para la transmisión de audio o video es eficiente y una perdida de paquetes minima no va a ocasionar demasiados problemas.
ilustraremos esta tecnica con el streaming de audio. Un server UDP capturará el sonido del microfono y lo enviará al cliente. El cliente UDP recibirá el audio y lo reproducirá en los parlantes del sistema.
La idea del streaming UDP es enviar el audio por paquetes. El cliente recibirá estos paquetes y los unira de nuevo.
Para tratar el audio son necesarias algunas clases de java en el paquete javax.sound.sampled:

* AudioFormat: esta clase especifica las caracteristicas del formato de audio que será usado. Debido a que hay demasiados formatos de audio, se debe especificar cual sera el usado.
* AudioInputStream: esta clase representa el audio que esta siendo grabado o reproducido.
* AudioSystem: esta clase provee acceso a los dispositivos de audio y recursos del sistema. 
* DataLine: Esta interface controla operaciones aplicadas sobre el stream, tales como iniciar o detener el stream.
* SourceDataLine: esta representa el destino del sonido, tales como un parlante.
* TargetDataLine: representa la fuente que proporciona el sonid, ej: un microfono.

## implementación de un servidor UDP de audio

la declaración de el AudioUDPServer es la siguiente. Usa una TargetDataLine instancia para la fuente de audio. Es declarada como una variable global ya que es utilizada en distintos métodos. El constructor usa el método setupAudio para inicializar el audio y broadcastAudio para enviar este audio a un cliente:

> public class AudioUDPServer{
   private final byte audioBuffer[] = new byte[1000];
   private TargetDataLine targetDataLine;
   public AudioUDPServer(){
       setupAudio();
       broadcastAudio();
}
//....
public static void main(String[] args){
   new AudioUDPServer();
}
}

***

el siguiente es el método getAudioFormat, que es **usado en ambos** en el cliente y en el servidor **para especificar el audio-stream caracteristicas** . La señas analoga del audio es configurada en 1600 veces por segundo. cada sample es configurada a 16-bit-number. La variable de los canales es asignada en 1, significa que el audio es mono. el orden de los bytes en el sample es importante configurarlo a big endian.

> private AudioFormat getAudioFormat(){
    float sampleRate = 16000F;
    int sampleSizeInBits = 16;
    int channels = 1;
    boolean signed = true;
    boolean bigEndian = false;
    return new AudioFormat(sampleRate, sampleSizeInBits, channels, signed, bigEndian);
}

Big endian y little endian se refiere al orden de los bytes. Big endian significa que el byte más significativo de una palabra es guardado en la dirección más pequeña de la memoria y el byte menos significante en la dirección más grande de memoria. Little endian es el orden al reves. diferentes arquitecturas de computadores utilizan ordenes diferentes.

***
El método **setupAudio** inicializa el audio. La clase DataLine.Info usa la información del formato de audio para crear una linea de representación de audio. El método getLine de la clase AudioSystem retorna una linea de dato correspondiente al microfono. la linea se abre y empieza:

> private void setupAudio() {
   try{
       AudioFormat audioFormat = getAudioFormat();
       DataLine.Info dataLineInfo = new DataLine.Info(TargetDataLine.class, audioFormat);
targetDataLine = (TargetDataLine) AudioSystem.getLine(dataLineInfo);
targetDataLine.open(AudioFormat);
targetDataLine.start();
}catch(Exception e){
e.printStackTrace();
System.exit(0);
}
}

   

