Q. Write a program to simulate Selective Repeat Modes of Sliding Window Protocol in peer to peer mode and demonstrate the packets captured traces using Wireshark Packet Analyzer Tool for peer to peer mode. 

**SelectiveRepeat.java**

```java
import java.util.Scanner;


public class SelectiveRepeat {


    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);


        System.out.print("Enter number of frames: ");
        int n = sc.nextInt();


        System.out.print("Enter window size: ");
        int windowSize = sc.nextInt();


        System.out.print("Enter frame number to simulate loss: ");
        int lostFrame = sc.nextInt();


        int base = 0;


        System.out.println("\n--- Selective Repeat Simulation ---");


        while (base < n) {


            int end = Math.min(base + windowSize, n);


            System.out.println("\nSending window:");


            for (int i = base; i < end; i++) {


                System.out.println("Sending Frame " + i);


                if (i == lostFrame) {


                    System.out.println("Frame " + i + " LOST!");


                } else {


                    System.out.println("Frame " + i + " received and buffered");


                    System.out.println("ACK " + i + " received");
                }
            }


            if (lostFrame >= base && lostFrame < end) {


                System.out.println("\nTimeout for Frame " + lostFrame);


                System.out.println("Selective Repeat: Retransmitting ONLY Frame "+ lostFrame);


                System.out.println("Retransmitting Frame " + lostFrame);


                System.out.println("ACK " + lostFrame + " received");


                lostFrame = -1;
            }


            base = end;
        }


        System.out.println("\nAll frames transmitted successfully.");


        sc.close();
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-7> javac .\SelectiveRepeat.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-7> java SelectiveRepeat

Enter number of frames: 6

Enter window size: 4

Enter frame number to simulate loss: 1

- -- Selective Repeat Simulation ---

Sending window:

Sending Frame 0

Frame 0 received and buffered

ACK 0 received

Sending Frame 1

Frame 1 LOST!

Sending Frame 2

Frame 2 received and buffered

ACK 2 received

Sending Frame 3

Frame 3 received and buffered

ACK 3 received

Timeout for Frame 1

Selective Repeat: Retransmitting ONLY Frame 1

Retransmitting Frame 1

ACK 1 received

Sending window:

Sending Frame 4

Frame 4 received and buffered

ACK 4 received

Sending Frame 5

Frame 5 received and buffered

ACK 5 received

All frames transmitted successfully.



Network Codes (Wireshark TCP)

**SenderSR.java**

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;


public class SenderSR {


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


        dout.writeInt(n);
        dout.flush();


        boolean[] acked = new boolean[n];


        int base = 0;


        while (base < n) {


            int end = Math.min(base + windowSize, n);


            while (base < end) {


                System.out.println("\nSending window:");


                for (int i = base; i < end; i++) {


                    if (!acked[i]) {


                        System.out.println("Sending Frame " + i);


                        dout.writeUTF("FRAME " + i);
                        dout.flush();
                    }
                }


                try {


                    while (base < end) {


                        String str = din.readUTF();


                        System.out.println(str + " received");


                        int ack = Integer.parseInt(str.split(" ")[1]);


                        acked[ack] = true;


                        while (base < end && acked[base]) {
                            base++;
                        }
                    }


                } catch (SocketTimeoutException e) {


                    System.out.println("\nTimeout for Frame " + base);


                    System.out.println(
                            "Retransmitting unacknowledged frames only");
                }
            }
        }


        dout.writeUTF("stop");
        dout.flush();


        System.out.println("\nAll frames transmitted successfully.");


        s.close();
        sc.close();
    }
}

```

**ReceiverSR.java**

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;


public class ReceiverSR {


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


        int n = din.readInt();


        boolean[] received = new boolean[n];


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


            if (!received[frame]) {


                received[frame] = true;


                System.out.println("\nFrame " + frame +
                        " received and buffered");


            } else {


                System.out.println("\nDuplicate frame discarded");
            }


            dout.writeUTF("ACK " + frame);
            dout.flush();


            System.out.println("ACK " + frame + " sent");


            while (expected < n && received[expected]) {


                System.out.println("Frame " + expected + " delivered");


                expected++;
            }
        }


        s.close();
        ss.close();
        sc.close();


        System.out.println("Receiver stopped.");
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-7> javac .\SenderSR.java .\ReceiverSR.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-7> java SenderSR

Enter number of frames: 6

Enter window size: 4

Sending window:

Sending Frame 0

Sending Frame 1

Sending Frame 2

Sending Frame 3

ACK 0 received

ACK 2 received

ACK 3 received

Timeout for Frame 1

Retransmitting unacknowledged frames only

Sending window:

Sending Frame 1

ACK 1 received

Sending window:

Sending Frame 4

Sending Frame 5

ACK 4 received

ACK 5 received

All frames transmitted successfully.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-7> java ReceiverSR

Enter frame number to simulate loss: 1

Waiting for sender...

Sender connected!

Frame 0 received and buffered

ACK 0 sent

Frame 0 delivered

Frame 1 LOST!

Frame 2 received and buffered

ACK 2 sent

Frame 3 received and buffered

ACK 3 sent

Frame 1 received and buffered

ACK 1 sent

Frame 1 delivered

Frame 2 delivered

Frame 3 delivered

Frame 4 received and buffered

ACK 4 sent

Frame 4 delivered

Frame 5 received and buffered

ACK 5 sent

Frame 5 delivered

Receiver stopped.
