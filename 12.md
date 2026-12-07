Q. Write a program using TCP Berkeley socket primitives for wired /wireless network for following.

Demonstrate the packets captured traces using Wireshark/Fiddler for traffic analysis tool in peer to peer mode.

a. Audio file transfer

b. Video file transfer

**ServerTCP.java**

```java
import java.io.*;
import java.net.*;


public class ServerTCP {


    static final int PORT = 5000;


    public static void main(String[] args) {


        System.out.println("Server started.");
        System.out.println("Waiting for peer connection...");


        try (
            ServerSocket serverSocket = new ServerSocket(PORT);
            Socket socket = serverSocket.accept();


            DataInputStream din =
                new DataInputStream(socket.getInputStream());


            DataOutputStream dout =
                new DataOutputStream(socket.getOutputStream());


            BufferedReader br =
                new BufferedReader(new InputStreamReader(System.in))
        ) {


            System.out.println("Peer connected: " +
                socket.getInetAddress().getHostAddress());


            while (true) {


                System.out.println("\n--- TCP PEER MENU ---");
                System.out.println("1. Audio File Transfer");
                System.out.println("2. Video File Transfer");
                System.out.println("3. Exit");
                System.out.print("Enter choice: ");


                String choice = br.readLine();


                // 1. Audio and Video File Transfer


                if (choice.equals("1") || choice.equals("2")) {


                    System.out.print("Enter file path: ");
                    String filePath = br.readLine();


                    File file = new File(filePath);


                    if (!file.isFile()) {
                        System.out.println("File not found.");
                        continue;
                    }


                    try (FileInputStream fis =
                             new FileInputStream(file)) {


                        if (choice.equals("1")) {
                            dout.writeUTF("AUDIO");
                        }
                        else {
                            dout.writeUTF("VIDEO");
                        }


                        // Send file information


                        dout.writeUTF(file.getName());
                        dout.writeLong(file.length());


                        // Send file contents


                        byte[] buffer = new byte[4096];
                        int bytesRead;


                        while ((bytesRead = fis.read(buffer)) != -1) {


                            dout.write(buffer, 0, bytesRead);
                        }


                        dout.flush();
                    }


                    System.out.println("File sent successfully.");


                    String response = din.readUTF();


                    System.out.println("Peer response: " + response);
                }


                // 3. Exit


                else if (choice.equals("3")) {


                    dout.writeUTF("EXIT");
                    dout.flush();


                    System.out.println("Connection closed.");
                    break;
                }


                else {
                    System.out.println("Invalid choice.");
                }
            }
        }


        catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}

```

**ClientTCP.java**

```java
import java.io.*;
import java.net.*;


public class ClientTCP {


    static final String SERVER_IP = "127.0.0.1";
    static final int PORT = 5000;


    public static void main(String[] args) {


        System.out.println("Connecting to peer/server...");


        try (
            Socket socket = new Socket(SERVER_IP, PORT);


            DataInputStream din =
                new DataInputStream(socket.getInputStream());


            DataOutputStream dout =
                new DataOutputStream(socket.getOutputStream())
        ) {


            System.out.println("Connected to peer/server.");


            while (true) {


                String command = din.readUTF();


                // 1. Audio and Video File Transfer


                if (command.equals("AUDIO") ||
                    command.equals("VIDEO")) {


                    // Receive file information


                    String fileName = din.readUTF();
                    long fileSize = din.readLong();


                    System.out.println("Receiving: " + fileName);
                    System.out.println("File size: " + fileSize + " bytes");


                    try (FileOutputStream fos =
                             new FileOutputStream("received_" + fileName)) {


                        byte[] buffer = new byte[4096];
                        int bytesRead;


                        long remaining = fileSize;


                        while (remaining > 0) {


                            bytesRead = din.read(
                                buffer, 0,
                                (int) Math.min(buffer.length, remaining)
                            );


                            if (bytesRead == -1) {
                                throw new EOFException("Incomplete file");
                            }


                            fos.write(buffer, 0, bytesRead);


                            remaining -= bytesRead;
                        }
                    }


                    System.out.println("File received successfully.");


                    dout.writeUTF("File received successfully.");
                    dout.flush();
                }


                // 2. Exit


                else if (command.equals("EXIT")) {


                    System.out.println("Server closed the connection.");
                    break;
                }
            }
        }


        catch (Exception e) {
            System.out.println("Connection error: " + e.getMessage());
        }
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-12> java ServerTCP

Server started.

Waiting for peer connection...

Peer connected: 127.0.0.1

- -- TCP PEER MENU ---

1. Audio File Transfer

2. Video File Transfer

3. Exit

Enter choice: 1

Enter file path: audio.mp3

File sent successfully.

Peer response: File received successfully.

- -- TCP PEER MENU ---

1. Audio File Transfer

2. Video File Transfer

3. Exit

Enter choice: 2

Enter file path: video.mp4

File sent successfully.

Peer response: File received successfully.

- -- TCP PEER MENU ---

1. Audio File Transfer

2. Video File Transfer

3. Exit

Enter choice: 3

Connection closed.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-12> java ClientTCP

Connecting to peer/server...

Connected to peer/server.

Receiving: audio.mp3

File size: 4614549 bytes

File received successfully.

Receiving: video.mp4

File size: 56665227 bytes

File received successfully.

Server closed the connection.
