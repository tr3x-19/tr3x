Q. Write a program using TCP Berkeley socket primitives for wired /wireless network for following.

Demonstrate the packets captured traces using Wireshark/Fiddler for traffic analysis tool in peer to peer mode.

a. Calculator (Arithmetic)

b. Calculator (Trigonometry)

**ServerTCP.java**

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
                System.out.println("1. Arithmetic Calculator");
                System.out.println("2. Trigonometry Calculator");
                System.out.println("3. Exit");
                System.out.print("Enter choice: ");


                String choice = br.readLine();


                // 1. Calculator (Arithmetic)


                if (choice.equals("1")) {


                    System.out.print(
                        "Enter first number: "
                    );


                    double num1 =
                        Double.parseDouble(br.readLine());


                    System.out.print(
                        "Enter operator (+ - * /): "
                    );


                    String operator = br.readLine();


                    System.out.print(
                        "Enter second number: "
                    );


                    double num2 =
                        Double.parseDouble(br.readLine());


                    dout.writeUTF("ARITHMETIC");


                    dout.writeDouble(num1);
                    dout.writeUTF(operator);
                    dout.writeDouble(num2);


                    dout.flush();


                    String result = din.readUTF();


                    System.out.println(
                        "Result from peer: " + result
                    );
                }






                // 2. Calculator (Trigo)


                else if (choice.equals("2")) {


                    System.out.println("1. sin");
                    System.out.println("2. cos");
                    System.out.println("3. tan");


                    System.out.print("Enter choice: ");


                    String trigChoice = br.readLine();


                    String function;


                    if (trigChoice.equals("1")) {
                        function = "sin";
                    }
                    else if (trigChoice.equals("2")) {
                        function = "cos";
                    }
                    else if (trigChoice.equals("3")) {
                        function = "tan";
                    }
                    else {
                        System.out.println(
                            "Invalid choice."
                        );
                        continue;
                    }


                    System.out.print(
                        "Enter angle in degrees: "
                    );


                    double angle =
                        Double.parseDouble(br.readLine());


                    dout.writeUTF("TRIGONOMETRY");


                    dout.writeUTF(function);


                    dout.writeDouble(angle);


                    dout.flush();


                    String result = din.readUTF();


                    System.out.println(
                        "Result from peer: " + result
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


                // 1. Calculator (Arithmetic)


                if (command.equals("ARITHMETIC")) {


                    double num1 =
                        din.readDouble();


                    String operator =
                        din.readUTF();


                    double num2 =
                        din.readDouble();


                    double result;


                    switch (operator) {


                        case "+":


                            result =
                                num1 + num2;


                            break;


                        case "-":


                            result =
                                num1 - num2;


                            break;


                        case "*":


                            result =
                                num1 * num2;


                            break;


                        case "/":


                            if (num2 == 0) {


                                dout.writeUTF(
                                    "Error: Division by zero"
                                );


                                dout.flush();


                                continue;
                            }


                            result =
                                num1 / num2;


                            break;


                        default:


                            dout.writeUTF(
                                "Error: Invalid operator"
                            );


                            dout.flush();


                            continue;
                    }


                    System.out.println(
                        "Calculating: " +
                        num1 + " " +
                        operator + " " +
                        num2
                    );


                    dout.writeUTF(
                        "Result = " + result
                    );


                    dout.flush();
                }


                // 2. Calculator (Trigo)


                else if (
                    command.equals("TRIGONOMETRY")
                ) {


                    String function =
                        din.readUTF();


                    double angle =
                        din.readDouble();


                    // Convert degrees to radians
                    double radians =
                        Math.toRadians(angle);


                    double result;


                    switch (function) {


                        case "sin":


                            result =
                                Math.sin(radians);


                            break;


                        case "cos":


                            result =
                                Math.cos(radians);


                            break;


                        case "tan":


                            result =
                                Math.tan(radians);


                            break;


                        default:


                            dout.writeUTF(
                                "Error: Invalid trigonometric function"
                            );


                            dout.flush();


                            continue;
                    }


                    System.out.println(
                        "Calculating " +
                        function +
                        "(" +
                        angle +
                        " degrees)"
                    );


                    dout.writeUTF(
                        "Result = " +
                        String.format(
                            "%.6f",
                            result
                        )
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

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-11> java ServerTCP

Server started.

Waiting for peer connection on port 5000...

Peer connected: 127.0.0.1

- -- TCP PEER MENU ---

1. Arithmetic Calculator

2. Trigonometry Calculator

3. Exit

Enter choice: 1

Enter first number: 10

Enter operator (+ - * /): *

Enter second number: 25

Result from peer: Result = 250.0

- -- TCP PEER MENU ---

1. Arithmetic Calculator

2. Trigonometry Calculator

3. Exit

Enter choice: 2

1. sin

2. cos

3. tan

Enter choice: 1

Enter angle in degrees: 30

Result from peer: Result = 0.500000

- -- TCP PEER MENU ---

1. Arithmetic Calculator

2. Trigonometry Calculator

3. Exit

Enter choice: 3

Connection closed.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-11> java ClientTCP

Connecting to peer/server...

Connected to peer/server.

Calculating: 10.0 * 25.0

Calculating sin(30.0 degrees)

Server closed the connection.


