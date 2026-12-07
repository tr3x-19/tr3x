Q. Write a program using TCP Berkeley socket primitives for wired /wireless network for following.

Demonstrate the packets captured traces using Wireshark/Fiddler for traffic analysis tool in peer to peer mode.

a. Say Hello to Each other

b. File transfer

**SenderTCP.java**

```java
import java.io.*;
import java.net.*;


public class ServerTCP {


    static final int PORT = 5000;


    public static void main(String[] args) {


        System.out.println("Server started.");
        System.out.println(
            "Waiting for peer connection on port " + PORT + "..."
        );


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


            System.out.println(
                "Peer connected: " +
                socket.getInetAddress().getHostAddress()
            );


            while (true) {


                System.out.println();
                System.out.println("--- TCP PEER MENU ---");
                System.out.println("1. Say Hello");
                System.out.println("2. File Transfer");
                System.out.println("3. Exit");
                System.out.print("Enter choice: ");


                String choice = br.readLine();


                // 1. Hello


                if (choice.equals("1")) {


                    System.out.print("Enter message: ");
                    String message = br.readLine();


                    dout.writeUTF("HELLO");


                    dout.writeUTF(message);


                    dout.flush();


                    String response = din.readUTF();


                    System.out.println(
                        "Peer: " + response
                    );
                }


                // 2. File Transfer


                else if (choice.equals("2")) {


                    System.out.print("Enter file path: ");
                    String filePath = br.readLine();


                    File file = new File(filePath);


                    if (!file.exists() || !file.isFile()) {


                        System.out.println("File not found.");


                        dout.writeUTF("FILE_ERROR");
                        dout.flush();


                        continue;
                    }


                    dout.writeUTF("FILE");


                    dout.writeUTF(file.getName());


                    dout.writeLong(file.length());


                    dout.flush();


                    try (
                        FileInputStream fis =
                            new FileInputStream(file)
                    ) {


                        byte[] buffer = new byte[4096];


                        int bytesRead;


                        while (
                            (bytesRead = fis.read(buffer)) != -1
                        ) {
                            dout.write(
                                buffer,
                                0,
                                bytesRead
                            );
                        }
                        dout.flush();
                    }


                    System.out.println(
                        "File sent successfully."
                    );


                    String response = din.readUTF();


                    System.out.println(
                        "Peer response: " + response
                    );
                }


                // 3. Exit


                else if (choice.equals("3")) {


                    dout.writeUTF("EXIT");
                    dout.flush();


                    System.out.println(
                        "Connection closed."
                    );


                    break;
                }




                else {


                    System.out.println(
                        "Invalid choice."
                    );
                }
            }


        }
        catch (Exception e) {


            System.out.println(
                "Error: " + e.getMessage()
            );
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


        System.out.println(
            "Connecting to peer/server..."
        );


        try (
            Socket socket =
                new Socket(SERVER_IP, PORT);


            DataInputStream din =
                new DataInputStream(
                    socket.getInputStream()
                );


            DataOutputStream dout =
                new DataOutputStream(
                    socket.getOutputStream()
                )
        ) {


            System.out.println(
                "Connected to peer/server."
            );


            while (true) {


                String command = din.readUTF();


                // 1. Hello


                if (command.equals("HELLO")) {


                    String message = din.readUTF();


                    System.out.println(
                        "Message received: " + message
                    );


                    dout.writeUTF("Hello");
                    dout.flush();
                }


                // 2. File Transfer


                else if (command.equals("FILE")) {


                    String fileName =
                        din.readUTF();


                    long fileSize =
                        din.readLong();


                    System.out.println(
                        "Receiving file: " + fileName
                    );


                    System.out.println(
                        "File size: " +
                        fileSize +
                        " bytes"
                    );


                    String receivedFileName =
                        "received_" + fileName;


                    try (
                        FileOutputStream fos =
                            new FileOutputStream(
                                receivedFileName
                            )
                    ) {


                        byte[] buffer =
                            new byte[4096];


                        long remaining =
                            fileSize;


                        while (remaining > 0) {


                            int bytesToRead =
                                (int) Math.min(
                                    buffer.length,
                                    remaining
                                );


                            int bytesRead =
                                din.read(
                                    buffer,
                                    0,
                                    bytesToRead
                                );


                            if (bytesRead == -1) {


                                throw new EOFException(
                                    "Connection closed while receiving file."
                                );
                            }


                            fos.write(
                                buffer,
                                0,
                                bytesRead
                            );


                            remaining -= bytesRead;
                        }
                    }


                    System.out.println(
                        "File received: " +
                        receivedFileName
                    );


                    dout.writeUTF(
                        "File received successfully."
                    );


                    dout.flush();
                }


                // 3. Exit


                else if (command.equals("EXIT")) {


                    System.out.println(
                        "Server closed the connection."
                    );


                    break;
                }
            }


        }
        catch (Exception e) {


            System.out.println(
                "Connection error: " +
                e.getMessage()
            );
        }
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-10> java ServerTCP

Server started.

Waiting for peer connection on port 5000...

Peer connected: 127.0.0.1

- -- TCP PEER MENU ---

1. Say Hello

2. File Transfer

3. Exit

Enter choice: 1

Enter message: Hey Client

Peer: Hello

- -- TCP PEER MENU ---

1. Say Hello

2. File Transfer

3. Exit

Enter choice: 2

Enter file path: D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3\crc\crc.cpp

File sent successfully.

Peer response: File received successfully.

- -- TCP PEER MENU ---

1. Say Hello

2. File Transfer

3. Exit

Enter choice: 3

Connection closed.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-10> java ClientTCP

Connecting to peer/server...

Connected to peer/server.

Message received: Hey Client

Receiving file: crc.cpp

File size: 2010 bytes

File received: received_crc.cpp

Server closed the connection.
