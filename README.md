# CALCULATOR-JAVA
JAVA CALCULATOR

// calculator

import java.util.*;

public class javabasics {
    public static void main (string args[]){
        scanner sc = new scanner(system.in);
        system.out.println("enter a");
        int a = sc.nextint();
        system.out.println("enter b");
        int b = sc.nextint();
        system.out.println("enter operator");
        char operator = sc.next().charAT(o);

        switch (operator) {
            case '+' : system.out.println(a+b);
            break;
            
            case '-' : system.out.println(a-b);
            break;

            case '*' : system.out.println(a*b);
            break;

            case '/' : system.out.println(a/b);
            break;

            default : system.out.println("no operator");
        }
    }
}
