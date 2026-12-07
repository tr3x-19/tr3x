Q. Write a program in C++/JAVA to implement 

a. Unipolar NRZ, Polar

b. NRZ, NRZ Inverted, Bipolar Encoding

c. Manchester Encoding and Differential Manchester Encoding

**LineCoding.java**

```java
import java.util.Scanner;


public class LineCoding {
    // A.
    public static String unipolarNRZ(String bit) {
        String result = "";
        for (int i = 0; i < bit.length(); i++) {
            if (bit.charAt(i) == '1') {
                result += "+V ";
            }
            else {
                result += "0 ";
            }
        }
        return result;
    }


    public static String polarNRZ(String bit) {
        String result = "";
        for (int i = 0; i < bit.length(); i++) {
            if (bit.charAt(i) == '1') {
                result += "V/2 ";
            }
            else {
                result += "-V/2 ";
            }
        }
        return result;
    }


    public static String polarRZ(String bit) {
        String result = "";
        for (int i = 0; i< bit.length(); i++) {
            if (bit.charAt(i) == '1') {
                result += "+V/2 0 ";
            }
            else {
                result += "-V/2 0 ";
            }
        }
        return result;
    }


    // B.
    public static String NRZL (String bit, int counter) {
        // Case-1: 1-> +V/2, 0-> -V/2
        String result = "";
        if (counter == 1) {
            for (int i = 0; i < bit.length(); i++) {
                if (bit.charAt(i) == '1') {
                    result += "+V/2 ";
                }
                else {
                    result += "-V/2 ";
                }
            }
        }
        // Case-0: 1-> -V/2, 0 -> +V/2
        else if (counter == 0){
            for (int i = 0; i < bit.length(); i++) {
                if (bit.charAt(i) == '1') {
                    result += "-V/2 ";
                }
                else {
                    result += "+V/2 ";
                }
            }
        }


        return result;
    }


    public static String NRZI (String bit) {    //Invert at 1, continue at 0
        String result = "";
        int flag = 0;


        for (int i = 0; i < bit.length(); i++) {
            if (bit.charAt(i) == '1') {
                if (flag == 0) {
                    result += "-V/2 ";
                    flag = 1;
                }
                else {
                    result += "+V/2 ";
                    flag = 0;
                }
            }
            else {
                if (flag == 0) {
                    result += "+V/2 ";
                    flag = 0;
                }
                else {
                    result += "-V/2 ";
                    flag = 1;
                }
            }
        }


        return result;
    }


    public static String bipolarami(String bit) {
        int flag = 1;
        String result = "";
        for (int i = 0; i < bit.length(); i++) {
            if (bit.charAt(i) == '0') {
                result += "0 ";
            }
            else {
                if (flag == 1) {
                    result += "+V/2 ";
                    flag = 0;
                }
                else {
                    result += "-V/2 ";
                    flag = 1;
                }
            }
        }
        return result;
    }


    //C.
    public static String manchester(String bit) {
        String result = "";
        for (int i = 0; i < bit.length(); i++) {
            if (bit.charAt(i) == '1') {
                result += "L -> H (-V -> V) ";
            }
            else {
                result += "H -> L (V -> -V) ";
            }
        }
        return result;
    }


    public static String differentialmanchester(String bit) {
        String result = "";
        int flag = 1;   //1-> H, 0-> L
        for (int i = 0; i < bit.length(); i++) {
            if (bit.charAt(i) == '1') {
                if (flag == 1) {
                    result += "H -> L (V -> -V) ";
                    flag = 0;
                }
                else {
                    result += "L -> H (-V -> V) ";
                    flag = 1;
                }
            }
            else {
                if (flag == 1) {
                    result += "L -> H (-V -> V) ";
                    flag = 0;
                }
                else {
                    result += "H -> L (V -> -V) ";
                    flag = 1;
                }
            }
        }


        return result;
    }


    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter 1 for NRZ-L (1-> +V/2, 0-> -V/2) or 0 for NRZ-L (1-> -V/2, 0 -> +V/2): ");
        int choice = scanner.nextInt();


        System.out.print("Enter bits: ");
        String bitsin = scanner.next();


        System.out.println("Unipolar NRZ: " + unipolarNRZ(bitsin));
        System.out.println("Polar NRZ: " + polarNRZ(bitsin));
        System.out.println("Polar RZ: " + polarRZ(bitsin));
        if (choice == 1) {
            System.out.println("NRZ-L: " + NRZL(bitsin, 1));
        }
        else if (choice == 0) {
            System.out.println("NRZ-L: " + NRZL(bitsin, 0));
        }
        System.out.println("NRZ-I: " + NRZI(bitsin));
        System.out.println("Bipolar AMI: " + bipolarami(bitsin));  
        System.out.println("Manchester: " + manchester(bitsin));
        System.out.println("Differential Manchester: " + differentialmanchester(bitsin));
    }
}

```

Output

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-1> javac .\LineCoding.java

PS D:\VIT\Sem-5\CN\Lab\List-of-Practicals-codes\Practical-1> java LineCoding

Enter 1 for NRZ-L (1-> +V/2, 0-> -V/2) or 0 for NRZ-L (1-> -V/2, 0 -> +V/2): 1

Enter bits: 101100

Unipolar NRZ: +V 0 +V +V 0 0

Polar NRZ: V/2 -V/2 V/2 V/2 -V/2 -V/2

Polar RZ: +V/2 0 -V/2 0 +V/2 0 +V/2 0 -V/2 0 -V/2 0

NRZ-L: +V/2 -V/2 +V/2 +V/2 -V/2 -V/2

NRZ-I: -V/2 -V/2 +V/2 -V/2 -V/2 -V/2

Bipolar AMI: +V/2 0 -V/2 +V/2 0 0

Manchester: L -> H (-V -> V) H -> L (V -> -V) L -> H (-V -> V) L -> H (-V -> V) H -> L (V -> -V) H -> L (V -> -V)

Differential Manchester: H -> L (V -> -V) H -> L (V -> -V) H -> L (V -> -V) L -> H (-V -> V) L -> H (-V -> V) H -> L (V -> -V)


