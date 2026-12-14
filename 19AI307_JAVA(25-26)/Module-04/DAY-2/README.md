# Ex.No:4(B)  IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM 
Program to implement a SOLID Principles in Java Program
## Developed by :Praveen Raj G
## RegisterNumber: 212224040245
*/
```

## SOURCE CODE:

```
import java.util.*;

class MasterPowerSwitch {
    private static MasterPowerSwitch instance;
    private int accessCount = 0;

    private MasterPowerSwitch() {}

    public static MasterPowerSwitch getInstance() {
        if (instance == null) {
            instance = new MasterPowerSwitch();
        }
        return instance;
    }

    public int logAccess() {
        accessCount++;
        return accessCount;
    }
}

public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < n; i++) {
            String player = sc.nextLine();
            MasterPowerSwitch power = MasterPowerSwitch.getInstance();
            int count = power.logAccess();
            System.out.println(player + " accessed Master Power Switch. Total accesses so far: " + count);
        }
    }
}
```





## OUTPUT:


<img width="1125" height="244" alt="image" src="https://github.com/user-attachments/assets/1493987f-a93b-456e-a0b4-ff1c9bff3c7b" />


## RESULT:
The program ensures a single shared instance, incrementing and displaying the total access count for each player.
