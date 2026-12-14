# Ex.No:4(E) DESIGN PATTERN ---- BEHAVIOUR PATTERN
    public void uploadVideo(String videoTitle) {
        System.out.println(channelName + " uploaded: " + videoTitle);
        notifySubscribers(videoTitle);
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String channelName = sc.nextLine();
        Channel channel = new Channel(channelName);

        int n = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < n; i++) {
            String name = sc.nextLine();
            channel.subscribe(new Subscriber(name));
        }

        String videoTitle = sc.nextLine();
        channel.uploadVideo(videoTitle);
    }
}
```

---

## SOURCE CODE:

Compile the program using

```
javac Main.java
```

Run the program using

```
java Main
```

---

## OUTPUT:

```
TechWorld
2
Hari
Priya
Java Basics
TechWorld uploaded: Java Basics
Hari received notification: TechWorld uploaded Java Basics
Priya received notification: TechWorld uploaded Java Basics
```

---

## RESULT:

Thus, the Java program to demonstrate the **Behavioral Design Pattern (Observer Pattern)** was executed successfully and the output was verified.
