Q. Analyze packet formats of Ethernet, IP, TCP and UDP captured using Wireshark/Fiddler for traffic analysis tool in peer to peer mode for wired and wireless networks. 

**Server.java**

```java
import java.io.*;
import java.net.*;


public class Server {


    public static void main(String[] args) throws Exception {


        // TCP Communication
        ServerSocket serverSocket = new ServerSocket(5000);
        DatagramSocket udpSocket = new DatagramSocket(6000);


        System.out.println("Waiting for TCP connection...");


        Socket socket = serverSocket.accept();


        DataInputStream din =
            new DataInputStream(socket.getInputStream());


        DataOutputStream dout =
            new DataOutputStream(socket.getOutputStream());


        System.out.println("TCP Client: " + din.readUTF());


        dout.writeUTF("Hello from TCP Server");


        socket.close();
        serverSocket.close();


        // UDP Communication
        System.out.println("Waiting for UDP packet...");


        byte[] buffer = new byte[1024];


        DatagramPacket packet =
            new DatagramPacket(buffer, buffer.length);


        udpSocket.receive(packet);


        String message = new String(
            packet.getData(), 0, packet.getLength()
        );


        System.out.println("UDP Client: " + message);


        byte[] reply = "Hello from UDP Server".getBytes();


        DatagramPacket response = new DatagramPacket(
            reply, reply.length,
            packet.getAddress(), packet.getPort()
        );


        udpSocket.send(response);


        udpSocket.close();
    }
}

```

**Client.java**

```java
import java.io.*;
import java.net.*;


public class Client {


    public static void main(String[] args) throws Exception {


        String IP = "127.0.0.1";


        // TCP Communication
        Socket socket = new Socket(IP, 5000);


        DataInputStream din =
            new DataInputStream(socket.getInputStream());


        DataOutputStream dout =
            new DataOutputStream(socket.getOutputStream());


        dout.writeUTF("Hello from TCP Client");


        System.out.println("TCP Server: " + din.readUTF());


        socket.close();


        // UDP Communication
        DatagramSocket udpSocket = new DatagramSocket();


        byte[] data = "Hello from UDP Client".getBytes();


        DatagramPacket packet = new DatagramPacket(
            data, data.length,
            InetAddress.getByName(IP), 6000
        );


        udpSocket.send(packet);


        byte[] buffer = new byte[1024];


        DatagramPacket response =
            new DatagramPacket(buffer, buffer.length);


        udpSocket.receive(response);


        String message = new String(
            response.getData(), 0, response.getLength()
        );


        System.out.println("UDP Server: " + message);


        udpSocket.close();
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-14> java Server

Waiting for TCP connection...

TCP Client: Hello from TCP Client

Waiting for UDP packet...

UDP Client: Hello from UDP Client

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-14> java Client

TCP Server: Hello from TCP Server

UDP Server: Hello from UDP Server

![Screenshot_2026-12-07_123256.png](assets/Screenshot_2026-12-07_123256.png)

![Screenshot_2026-12-07_122419.png](assets/Screenshot_2026-12-07_122419.png)
