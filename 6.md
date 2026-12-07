Q. Write a program to simulate Go back N of Sliding Window Protocol in peer to peer mode and demonstrate the packets captured traces using Wireshark Packet Analyzer Tool for peer to peer mode. 

**GoBackN.java**

```java
import java.util.Scanner;


public class GoBackN {


    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);


        System.out.print("Enter number of frames: ");
        int n = sc.nextInt();


        System.out.print("Enter window size: ");
        int windowSize = sc.nextInt();


        System.out.print("Enter frame number to simulate loss: ");
        int lostFrame = sc.nextInt();


        int base = 0;


        System.out.println("\n--- Go-Back-N Simulation ---");


        while (base < n) {


            int end = Math.min(base + windowSize, n);


            System.out.println("\nSending window:");


            for (int i = base; i < end; i++) {


                System.out.println("Sending Frame " + i);


                if (i == lostFrame) {


                    System.out.println("Frame " + i + " LOST!");


                } else if (i > lostFrame && lostFrame >= base) {


                    System.out.println("Frame " + i + " received but discarded (waiting for Frame " + lostFrame + ")");


                } else {


                    System.out.println("ACK " + i + " received");
                }
            }


            if (lostFrame >= base && lostFrame < end) {


                System.out.println("\nTimeout for Frame " + lostFrame);


                System.out.println("Go-Back-N: Retransmitting from Frame " + lostFrame);


                for (int i = lostFrame; i < end; i++) {


                    System.out.println("Retransmitting Frame " + i);
                    System.out.println("ACK " + i + " received");
                }


                base = end;
                lostFrame = -1;


            } else {


                base = end;
            }
        }


        System.out.println("\nAll frames transmitted successfully.");


        sc.close();
    }
}
```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-6> javac .\GoBackN.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-6> java GoBackN

Enter number of frames: 6

Enter window size: 4

Enter frame number to simulate loss: 1

- -- Go-Back-N Simulation ---

Sending window:

Sending Frame 0

ACK 0 received

Sending Frame 1

Frame 1 LOST!

Sending Frame 2

Frame 2 received but discarded (waiting for Frame 1)

Sending Frame 3

Frame 3 received but discarded (waiting for Frame 1)

Timeout for Frame 1

Go-Back-N: Retransmitting from Frame 1

Retransmitting Frame 1

ACK 1 received

Retransmitting Frame 2

ACK 2 received

Retransmitting Frame 3

ACK 3 received

Sending window:

Sending Frame 4

ACK 4 received

Sending Frame 5

ACK 5 received

All frames transmitted successfully.



Network Codes (Wireshark TCP)

**SenderGBN.java**

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;


public class SenderGBN {


    public static void main(String[] args) throws Exception {


        Scanner sc = new Scanner(System.in);


        Socket s = new Socket("127.0.0.1", 3333);


        s.setSoTimeout(2000);


        DataInputStream din =
                new DataInputStream(s.getInputStream());


        DataOutputStream dout =
                new DataOutputStream(s.getOutputStream());


        System.out.print("Enter number of frames: ");
        int n = sc.nextInt();


        System.out.print("Enter window size: ");
        int windowSize = sc.nextInt();


        int base = 0;


        while (base < n) {


            int end = Math.min(base + windowSize, n);


            while (base < end) {


                System.out.println("\nSending window:");


                for (int i = base; i < end; i++) {


                    System.out.println("Sending Frame " + i);


                    dout.writeUTF("FRAME " + i);
                    dout.flush();
                }


                try {


                    while (base < end) {


                        String str = din.readUTF();


                        System.out.println(str + " received");


                        int ack = Integer.parseInt(str.split(" ")[1]);


                        if (ack >= base && ack < end) {


                            base = ack + 1;
                        }
                    }


                } catch (SocketTimeoutException e) {


                    System.out.println("\nTimeout for Frame " + base);


                    System.out.println(
                            "Go-Back-N: Retransmitting from Frame " + base);
                }
            }
        }


        dout.writeUTF("stop");
        dout.flush();


        System.out.println("\nAll frames transmitted successfully.");


        din.close();
        dout.close();
        s.close();
        sc.close();
    }
}

```

**ReceiverGBN.java**

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;


public class ReceiverGBN {


    public static void main(String[] args) throws Exception {


        Scanner sc = new Scanner(System.in);


        ServerSocket ss = new ServerSocket(3333);


        System.out.print("Enter frame number to simulate loss: ");
        int lostFrame = sc.nextInt();


        System.out.println("Waiting for sender...");


        Socket s = ss.accept();


        System.out.println("Sender connected!");


        DataInputStream din =
                new DataInputStream(s.getInputStream());


        DataOutputStream dout =
                new DataOutputStream(s.getOutputStream());


        int expected = 0;


        while (true) {


            String str = din.readUTF();


            if (str.equals("stop")) {
                break;
            }


            int frame = Integer.parseInt(str.split(" ")[1]);


            if (frame == lostFrame) {


                System.out.println("\nFrame " + frame + " LOST!");


                lostFrame = -1;
                continue;
            }


            if (frame == expected) {


                System.out.println("\nFrame " + frame + " received");


                expected++;


            } else {


                System.out.println("\nFrame " + frame +
                        " discarded (waiting for Frame " + expected + ")");
            }


            dout.writeUTF("ACK " + (expected - 1));
            dout.flush();


            System.out.println("ACK " + (expected - 1) + " sent");
        }


        din.close();
        dout.close();
        s.close();
        ss.close();
        sc.close();


        System.out.println("Receiver stopped.");
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-6> javac .\SenderGBN.java .\ReceiverGBN.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-6> java SenderGBN

Enter number of frames: 6

Enter window size: 4

Sending window:

Sending Frame 0

Sending Frame 1

Sending Frame 2

Sending Frame 3

ACK 0 received

ACK 0 received

ACK 0 received

Timeout for Frame 1

Go-Back-N: Retransmitting from Frame 1

Sending window:

Sending Frame 1

Sending Frame 2

Sending Frame 3

ACK 1 received

ACK 2 received

ACK 3 received

Sending window:

Sending Frame 4

Sending Frame 5

ACK 4 received

ACK 5 received

All frames transmitted successfully.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-6> java ReceiverGBN

Enter frame number to simulate loss: 1

Waiting for sender...

Sender connected!

Frame 0 received

ACK 0 sent

Frame 1 LOST!

Frame 2 discarded (waiting for Frame 1)

ACK 0 sent

Frame 3 discarded (waiting for Frame 1)

ACK 0 sent

Frame 1 received

ACK 1 sent

Frame 2 received

ACK 2 sent

Frame 3 received

ACK 3 sent

Frame 4 received

ACK 4 sent

Frame 5 received

ACK 5 sent

Receiver stopped.
