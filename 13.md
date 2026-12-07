Q. Write a program using UDP Berkeley Sockets for wired/wireless network to enable file transfer (Script, Text, Audio and Video one file each) between two machines.

Demonstrate the packets captured traces using Wireshark/Fiddler for traffic analysis tool in peer to peer mode.

**UDPFilePeer.java**

```java
import java.io.*;
import java.net.*;


public class UDPFilePeer {


    static final int PORT = 5000;
    static final int BUFFER_SIZE = 1024;


    public static void main(String[] args) throws Exception {


        BufferedReader br = new BufferedReader(
                new InputStreamReader(System.in));


        while (true) {
            System.out.println("   UDP PEER-TO-PEER FILE APP");
            System.out.println("1. Send File");
            System.out.println("2. Receive File");
            System.out.println("3. Exit");
            System.out.print("Enter choice: ");


            int choice = Integer.parseInt(br.readLine());


            if (choice == 1) {
                sendFile(br);
            } else if (choice == 2) {
                receiveFile();
            } else if (choice == 3) {
                System.out.println("Program terminated.");
                break;
            } else {
                System.out.println("Invalid choice.");
            }
        }
    }


    static void sendFile(BufferedReader br) throws Exception {


        System.out.print("Enter receiver IP: ");
        String receiverIP = br.readLine();


        System.out.print("Enter file path: ");
        String filePath = br.readLine();


        File file = new File(filePath);


        if (!file.exists()) {
            System.out.println("File not found!");
            return;
        }


        DatagramSocket socket = new DatagramSocket();
        InetAddress receiver = InetAddress.getByName(receiverIP);


        // Send filename
        byte[] nameBytes = file.getName().getBytes();


        DatagramPacket namePacket = new DatagramPacket(
                nameBytes, nameBytes.length, receiver, PORT);


        socket.send(namePacket);


        System.out.println("Filename sent: " + file.getName());


        // Send file data
        FileInputStream fis = new FileInputStream(file);
        byte[] buffer = new byte[BUFFER_SIZE];


        int bytesRead;
        int packetNumber = 0;


        while ((bytesRead = fis.read(buffer)) != -1) {


            DatagramPacket packet = new DatagramPacket(
                    buffer, bytesRead, receiver, PORT);


            socket.send(packet);


            packetNumber++;


            System.out.println("Packet " + packetNumber +
                    " sent - " + bytesRead + " bytes");
        }


        fis.close();
        socket.close();


        System.out.println("\nFile transfer completed.");
        System.out.println("Total packets sent: " + packetNumber);
    }


    static void receiveFile() throws Exception {


        DatagramSocket socket = new DatagramSocket(PORT);


        byte[] buffer = new byte[BUFFER_SIZE];


        System.out.println("\nWaiting for file...");
        System.out.println("Listening on UDP port " + PORT);


        // Receive filename
        DatagramPacket namePacket = new DatagramPacket(
                buffer, buffer.length);


        socket.receive(namePacket);


        String fileName = new String(
                namePacket.getData(), 0, namePacket.getLength());


        System.out.println("Receiving: " + fileName);


        File directory = new File("received");


        if (!directory.exists()) {
            directory.mkdir();
        }


        File output = new File(
                directory, "received_" + fileName);


        FileOutputStream fos = new FileOutputStream(output);


        int packetNumber = 0;


        while (true) {


            DatagramPacket packet = new DatagramPacket(
                    buffer, buffer.length);


            socket.receive(packet);


            int length = packet.getLength();


            fos.write(packet.getData(), 0, length);


            packetNumber++;


            System.out.println("Packet " + packetNumber +
                    " received - " + length + " bytes");


            // In this basic demonstration, a packet smaller
            // than BUFFER_SIZE is treated as the final packet.
            if (length < BUFFER_SIZE) {
                break;
            }
        }


        fos.close();
        socket.close();


        System.out.println("\nFile received successfully.");
        System.out.println("Saved at: " +
                output.getAbsolutePath());
        System.out.println("Total packets received: " +
                packetNumber);
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-13> java UDPFilePeer

UDP PEER-TO-PEER FILE APP

1. Send File

2. Receive File

3. Exit

Enter choice: 1

Enter receiver IP: 127.0.0.1

Enter file path: sample-text.txt

Filename sent: sample-text.txt

Packet 1 sent - 16 bytes

File transfer completed.

Total packets sent: 1

UDP PEER-TO-PEER FILE APP

1. Send File

2. Receive File

3. Exit

Enter choice: 3

Program terminated.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-13> java UDPFilePeer

UDP PEER-TO-PEER FILE APP

1. Send File

2. Receive File

3. Exit

Enter choice: 2

Waiting for file...

Listening on UDP port 5000

Receiving: sample-text.txt

Packet 1 received - 16 bytes

File received successfully.

Saved at: D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-13\received\received_sample-text.txt

Total packets received: 1

UDP PEER-TO-PEER FILE APP

1. Send File

2. Receive File

3. Exit

Enter choice: 3

Program terminated.
