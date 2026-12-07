Q. Write a program using TCP Berkeley socket primitives for wired /wireless network for Multithreaded chat. Demonstrate the packets captured traces using Wireshark/Fiddler for traffic analysis tool in peer to peer mode.

**TCPChat.java**

```java
import java.io.*;
import java.net.*;

public class TCPChat {

    static final int PORT = 5000;

    public static void main(String[] args) throws IOException {

        if (args[0].equals("server")) {

            ServerSocket server = new ServerSocket(PORT);
            System.out.println("Waiting for connection...");

            Socket socket = server.accept();
            chat(socket);

            server.close();

        } else {

            Socket socket = new Socket(args[1], PORT);
            chat(socket);
        }
    }

    static void chat(Socket socket) throws IOException {

        BufferedReader din = new BufferedReader(
            new InputStreamReader(socket.getInputStream()));

        PrintWriter dout = new PrintWriter(
            socket.getOutputStream(), true);

        BufferedReader br = new BufferedReader(
            new InputStreamReader(System.in));

        System.out.println("Connected! Type exit to stop.");

        // Sender thread
        Thread sender = new Thread(() -> {
            try {
                String msg;

                while ((msg = br.readLine()) != null) {

                    dout.println(msg);

                    if (msg.equalsIgnoreCase("exit"))
                        break;
                }

                socket.shutdownOutput();

            } catch (IOException e) {
                System.out.println("Sender disconnected.");
            }
        });

        sender.setDaemon(true);
        sender.start();

        // Receiver (main thread)
        String msg;

        while ((msg = din.readLine()) != null) {

            System.out.println("Peer: " + msg);

            if (msg.equalsIgnoreCase("exit"))
                break;
        }

        socket.close();
    }
}
```

Output

```powershell
PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-18> java TCPChat server
Waiting for connection...
Connected! Type exit to stop.
Hello Client
Peer: Hey, how are you?
I am fine. How are you?
Peer: great
exit

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-18> java TCPChat client 127.0.0.1
Connected! Type exit to stop.
Peer: Hello Client
Hey, how are you?
Peer: I am fine. How are you?
great
Peer: exit
```

Then in wireshark

```powershell
tcp.port == 5000
```
