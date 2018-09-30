### Seguridad:
***
## SSL Server
> se creará un servidor de escucha seguro, no difiere mucho de uno no seguro. Sin embargo, hay mucho pasando detrás para poder que funcione.
public class SSLServerSocket {
    public static void main(String[] args) {        try {            SSLServerSocketFactory ssf =  (SSLServerSocketFactory)                 SSLServerSocketFactory.getDefault();            ServerSocket serverSocket =                 ssf.createServerSocket(8000);            System.out.println("SSLServerSocket Started");            try (Socket socket = serverSocket.accept();                    PrintWriter out = new PrintWriter(                            socket.getOutputStream(), true);                    BufferedReader br = new BufferedReader(                        new InputStreamReader(                        socket.getInputStream()))) {                System.out.println("Client socket created");                String line = null;                while (((line = br.readLine()) != null)) {                    System.out.println(line);                    out.println(line);                }

 br.close();                System.out.println("SSLServerSocket Terminated");            } catch (IOException ex) {                // Handle exceptions            }        } catch (IOException ex) {            // Handle exceptions        }    } } 
***
## SSL Client

> es similar al cliente no seguro. Se utiliza la clase SSLSocketFactory de quien _getDefault()_ retorna una instancia que crea un socket que se conecta al Secure Server.

public class SSLClientSocket {
    public static void main(String[] args) throws Exception {        System.out.println("SSLClientSocket Started");        SSLSocketFactory sf =             (SSLSocketFactory) SSLSocketFactory.getDefault();        try (Socket socket = sf.createSocket("localhost", 8000);                PrintWriter out = new PrintWriter(                       socket.getOutputStream(), true);                BufferedReader br = new BufferedReader(                       new InputStreamReader(                       socket.getInputStream()))) {            Scanner scanner = new Scanner(System.in);            while (true) {                System.out.print("Enter text: ");                String inputLine = scanner.nextLine();                if ("quit".equalsIgnoreCase(inputLine)) {                    break;                }                out.println(inputLine);                System.out.println("Server response: " +                     br.readLine());            }            System.out.println("SSLServerSocket Terminated");        }    } }
***
si se ejecutan tal como estan, se abortará la conexión, debido a que no hemos proveeido un conjunto de keys que la aplicación puede compartir y usar para proteger los datos que comparten entre ellos.
***
##  Cómo Generar las Secure Keys

> para proveer las keys necesarias, necesitamos crear un keystore para mantener las keys.

Adentro del directorio bin de java SE SDK existe un programa llamado _keytool_. este es un programa de nivel de comando que generará las keys necesarias y las almacena en un archivo key. EN WINDOWS, se necesitará ejecutar un comando y navegar hasta el directorio raiz de los recursos.
***


 