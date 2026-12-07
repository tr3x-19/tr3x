Q. Write a program for error detection and correction using CRC. Demonstrate the packets captured traces using Wireshark Packet Analyzer Tool for peer to peer mode 

**crc.cpp**

```c++
#include <iostream>
using namespace std;


// Perform XOR division
void divide(int data[], int gen[], int n, int k) {


    for (int i = 0; i <= n - k; i++) {


        if (data[i] == 1) {


            for (int j = 0; j < k; j++) {
                data[i + j] = data[i + j] ^ gen[j];
            }
        }
    }
}


int main() {
    int n, k;
    int data[100], gen[100];


    cout << "Enter length of data word: ";
    cin >> n;


    cout << "Enter data bits: ";
    for (int i = 0; i < n; i++) {
        cin >> data[i];
    }


    cout << "Enter length of generator: ";
    cin >> k;


    cout << "Enter generator bits: ";
    for (int i = 0; i < k; i++) {
        cin >> gen[i];
    }


    int total = n + k - 1;
    int temp[200] = {0};


    // SENDER SIDE


    // Copy data bits and append zeros
    for (int i = 0; i < n; i++) {
        temp[i] = data[i];
    }


    // Perform division
    divide(temp, gen, total, k);


    // Display CRC remainder
    cout << "\nCRC Remainder: ";


    for (int i = n; i < total; i++) {
        cout << temp[i] << " ";
    }


    // Display transmitted codeword
    cout << "\nTransmitted Message: ";


    for (int i = 0; i < n; i++) {
        cout << data[i] << " ";
    }


    for (int i = n; i < total; i++) {
        cout << temp[i] << " ";
    }


    // RECEIVER SIDE


    int received[200];


    cout << "\n\nEnter received message: ";


    for (int i = 0; i < total; i++) {
        cin >> received[i];
    }


    // Perform division again
    divide(received, gen, total, k);


    // Check remainder
    int error = 0;


    cout << "\nReceiver Remainder: ";


    for (int i = n; i < total; i++) {
        cout << received[i] << " ";


        if (received[i] != 0) {
            error = 1;
        }
    }


    if (error == 0) {
        cout << "\nNo error detected.";
    } else {
        cout << "\nError detected.";
    }


    cout << endl;


    return 0;
}
```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3> g++ -o crc .\crc.cpp

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3> .\crc.exe

Enter length of data word: 8

Enter data bits: 0 1 0 0 0 0 0 1

Enter length of generator: 4

Enter generator bits: 1 0 1 1

CRC Remainder: 1 1 1

Transmitted Message: 0 1 0 0 0 0 0 1 1 1 1

Enter received message: 0 1 0 0 0 0 0 1 1 1 1

Receiver Remainder: 0 0 0

No error detected.



Network Codes (Wireshark)

**CRCSender.java**

```java
import java.net.*;
import java.util.Scanner;


public class CRCSender {


    static void divide(int data[], String gen, int n, int k) {


        for (int i = 0; i <= n - k; i++) {


            if (data[i] == 1) {


                for (int j = 0; j < k; j++) {
                    data[i + j] ^= gen.charAt(j) - '0';
                }
            }
        }
    }


    public static void main(String[] args) throws Exception {


        Scanner sc = new Scanner(System.in);


        System.out.print("Enter ASCII character: ");
        char ch = sc.nextLine().charAt(0);


        System.out.print("Enter number of data bits (7 or 8): ");
        int n = sc.nextInt();


        if ((n != 7 && n != 8) || ch > 127) {
            System.out.println("Invalid input");
            return;
        }


        // Convert character to binary
        String data = String.format("%" + n + "s",
                Integer.toBinaryString(ch)).replace(' ', '0');


        System.out.println("Original Data: " + data);


        System.out.print("Enter generator: ");
        String gen = sc.next();


        if (!gen.matches("1[01]*1")) {
            System.out.println("Invalid generator");
            return;
        }


        int k = gen.length();
        int total = n + k - 1;


        // Copy data and append zeros
        int temp[] = new int[total];


        for (int i = 0; i < n; i++) {
            temp[i] = data.charAt(i) - '0';
        }


        // Perform XOR division
        divide(temp, gen, total, k);


        // Generate CRC remainder
        String crc = "";


        for (int i = n; i < total; i++) {
            crc += temp[i];
        }


        System.out.println("CRC Remainder: " + crc);


        String codeword = data + crc;


        System.out.println("CRC Codeword: " + codeword);


        // Introduce error
        System.out.print("Enter error position (0 for no error): ");
        int error = sc.nextInt();


        if (error > 0 && error <= total) {


            char bits[] = codeword.toCharArray();


            int pos = total - error;


            bits[pos] = (bits[pos] == '0') ? '1' : '0';


            codeword = new String(bits);
        }


        // NETWORK COMMUNICATION


        DatagramSocket socket = new DatagramSocket();


        byte[] buffer = codeword.getBytes();


        InetAddress ip = InetAddress.getByName("127.0.0.1");


        DatagramPacket packet = new DatagramPacket(
                buffer, buffer.length, ip, 6000);


        socket.send(packet);


        System.out.println("Transmitted Message: " + codeword);


        socket.close();
        sc.close();
    }
}
```

**CRCReceiver.java**

```java
import java.net.*;
import java.util.Scanner;


public class CRCReceiver {


    static void divide(int data[], String gen, int n, int k) {


        for (int i = 0; i <= n - k; i++) {


            if (data[i] == 1) {


                for (int j = 0; j < k; j++) {
                    data[i + j] ^= gen.charAt(j) - '0';
                }
            }
        }
    }


    public static void main(String[] args) throws Exception {


        Scanner sc = new Scanner(System.in);


        System.out.print("Enter generator: ");
        String gen = sc.next();


        if (!gen.matches("1[01]*1")) {
            System.out.println("Invalid generator");
            return;
        }


        int k = gen.length();


        // NETWORK COMMUNICATION


        DatagramSocket socket = new DatagramSocket(6000);


        byte[] buffer = new byte[1024];


        DatagramPacket packet = new DatagramPacket(
                buffer, buffer.length);


        System.out.println("Waiting for sender...");


        socket.receive(packet);


        String received = new String(
                packet.getData(), 0, packet.getLength());


        System.out.println("Received Message: " + received);


        socket.close();


        // CRC LOGIC


        int total = received.length();
        int n = total - k + 1;


        if (n <= 0) {
            System.out.println("Invalid received message");
            return;
        }


        int temp[] = new int[total];


        for (int i = 0; i < total; i++) {
            temp[i] = received.charAt(i) - '0';
        }


        // Perform XOR division
        divide(temp, gen, total, k);


        int error = 0;


        System.out.print("Receiver Remainder: ");


        for (int i = n; i < total; i++) {


            System.out.print(temp[i]);


            if (temp[i] != 0) {
                error = 1;
            }
        }


        System.out.println();


        // Check for error
        if (error == 0) {


            System.out.println("No error detected.");


            String data = received.substring(0, n);


            System.out.println("Original Data: " + data);


            char ch = (char) Integer.parseInt(data, 2);


            System.out.println("Original Character: " + ch);


        } else {
            System.out.println("Error detected.");
        }


        sc.close();
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3\crc> javac CRCSender.java CRCReceiver.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3\crc> java CRCSender

Enter ASCII character: A

Enter number of data bits (7 or 8): 8

Original Data: 01000001

Enter generator: 1011

CRC Remainder: 111

CRC Codeword: 01000001111

Enter error position (0 for no error): 0

Transmitted Message: 01000001111

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3\crc> java CRCSender

Enter ASCII character: A

Enter number of data bits (7 or 8): 8

Original Data: 01000001

Enter generator: 1011

CRC Remainder: 111

CRC Codeword: 01000001111

Enter error position (0 for no error): 1

Transmitted Message: 01000001110

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3\crc> java CRCReceiver

Enter generator: 1011

Waiting for sender...

Received Message: 01000001111

Receiver Remainder: 000

No error detected.

Original Data: 01000001

Original Character: A

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-3\crc> java CRCReceiver

Enter generator: 1011

Waiting for sender...

Received Message: 01000001110

Receiver Remainder: 001

Error detected.
