Q. Write a program to simulate One Bit ARQ of Sliding Window Protocol in peer to peer mode and demonstrate the packets captured traces using Wireshark Packet Analyzer Tool for peer to peer mode. 

**OneBitARQ.java**

```java
import java.util.Scanner;


public class OneBitARQ {


    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);


        System.out.print("Enter number of frames: ");
        int n = sc.nextInt();


        System.out.print("Enter frame number whose ACK is lost: ");
        int lostFrame = sc.nextInt();


        int base = 0;
        int seq = 0;
        int expected = 0;


        System.out.println("\n--- One Bit ARQ Simulation ---");


        while (base < n) {


            System.out.println("\nSending Frame " + base +
                    " (Seq " + seq + ")");


            if (seq == expected) {


                System.out.println("Frame " + base + " received");
                expected = 1 - expected;


            } else {


                System.out.println("Duplicate frame discarded");
            }


            if (base == lostFrame) {


                System.out.println("ACK " + seq + " LOST!");
                System.out.println("Timeout for Frame " + base);
                System.out.println("Retransmitting Frame " + base);


                lostFrame = -1;
                continue;
            }


            System.out.println("ACK " + seq + " received");


            base++;
            seq = 1 - seq;
        }


        System.out.println("\nAll frames transmitted successfully.");


        sc.close();
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-5> java OneBitARQ

Enter number of frames: 4

Enter frame number whose ACK is lost: 1

- -- One Bit ARQ Simulation ---

Sending Frame 0 (Seq 0)

Frame 0 received

ACK 0 received

Sending Frame 1 (Seq 1)

Frame 1 received

ACK 1 LOST!

Timeout for Frame 1

Retransmitting Frame 1

Sending Frame 1 (Seq 1)

Duplicate frame discarded

ACK 1 received

Sending Frame 2 (Seq 0)

Frame 2 received

ACK 0 received

Sending Frame 3 (Seq 1)

Frame 3 received

ACK 1 received

All frames transmitted successfully.



Network Codes (Wireshark tcp)

**SenderARQ.java**

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;


public class SenderARQ {


    public static void main(String[] args) throws Exception {


        Scanner sc = new Scanner(System.in);


        Socket s = new Socket("127.0.0.1", 3333);


        s.setSoTimeout(2000);


        DataInputStream din = new DataInputStream(s.getInputStream());


        DataOutputStream dout = new DataOutputStream(s.getOutputStream());


        System.out.print("Enter number of frames: ");
        int n = sc.nextInt();


        int base = 0;
        int seq = 0;


        while (base < n) {


            System.out.println("\nSending Frame " + base + " (Seq " + seq + ")");


            dout.writeUTF("FRAME " + base + " " + seq);
            dout.flush();


            try {


                String ack = din.readUTF();


                System.out.println(ack + " received");


                if (ack.equals("ACK " + seq)) {


                    base++;
                    seq = 1 - seq;
                }


            } catch (SocketTimeoutException e) {


                System.out.println("Timeout for Frame " + base);
                System.out.println("Retransmitting Frame " + base);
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

**ReceiverARQ.java**

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;


public class ReceiverARQ {


    public static void main(String[] args) throws Exception {


        Scanner sc = new Scanner(System.in);


        ServerSocket ss = new ServerSocket(3333);


        System.out.print("Enter frame number whose ACK is lost: ");
        int lostFrame = sc.nextInt();


        System.out.println("Waiting for sender...");


        Socket s = ss.accept();


        System.out.println("Sender connected!");


        DataInputStream din = new DataInputStream(s.getInputStream());


        DataOutputStream dout = new DataOutputStream(s.getOutputStream());


        int expected = 0;


        while (true) {


            String str = din.readUTF();


            if (str.equals("stop")) {
                break;
            }


            String[] parts = str.split(" ");


            int frame = Integer.parseInt(parts[1]);
            int seq = Integer.parseInt(parts[2]);


            if (seq == expected) {


                System.out.println("\nFrame " + frame + " received (Seq " + seq + ")");


                expected = 1 - expected;


            } else {


                System.out.println("\nDuplicate frame discarded");
            }


            if (frame == lostFrame) {


                System.out.println("ACK " + seq + " LOST!");


                lostFrame = -1;
                continue;
            }


            dout.writeUTF("ACK " + seq);
            dout.flush();


            System.out.println("ACK " + seq + " sent");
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

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-5> javac SenderARQ.java ReceiverARQ.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-5> java SenderARQ

Enter number of frames: 4

Sending Frame 0 (Seq 0)

ACK 0 received

Sending Frame 1 (Seq 1)

Timeout for Frame 1

Retransmitting Frame 1

Sending Frame 1 (Seq 1)

ACK 1 received

Sending Frame 2 (Seq 0)

ACK 0 received

Sending Frame 3 (Seq 1)

ACK 1 received

All frames transmitted successfully.

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-5> java ReceiverARQ

Enter frame number whose ACK is lost: 1

Waiting for sender...

Sender connected!

Frame 0 received (Seq 0)

ACK 0 sent

Frame 1 received (Seq 1)

ACK 1 LOST!

Duplicate frame discarded

ACK 1 sent

Frame 2 received (Seq 0)

ACK 0 sent

Frame 3 received (Seq 1)

ACK 1 sent

Receiver stopped.

![Screenshot_2026-12-05_024000.png](assets/Screenshot_2026-12-05_024000.png)

**Understanding**

Comparison between One bit ARQ, Go back N and Selective Repeat

| **Feature** | **One Bit ARQ** | **Go-Back-N** | **Selective Repeat** |
|---|---|---|---|
| Sender window size | 1 | Multiple | Multiple |
| Receiver window size | 1 | 1 | Multiple |
| Multiple outstanding frames | No | Yes | Yes |
| Sequence numbers | 0, 1 | Multiple | Multiple |
| Retransmission | Current frame | Lost frame and subsequent unacknowledged frames | Only missing frames |
| Out-of-order buffering | No | No | Yes |

![Screenshot_2026-12-05_024133.png](assets/Screenshot_2026-12-05_024133.png)
