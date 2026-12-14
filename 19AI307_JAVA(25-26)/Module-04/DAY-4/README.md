# Ex.No:4(D) DESIGN PATTERN -- ABSTRACT FACTORY
    public Checkbox createCheckbox() {
        return new DarkCheckbox();
    }
}

class LightThemeFactory implements UIFactory {
    public Button createButton() {
        return new LightButton();
    }

    public Checkbox createCheckbox() {
        return new LightCheckbox();
    }
}

// Main class
public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        String theme = scanner.nextLine().toLowerCase();

        UIFactory factory;

        if (theme.equals("dark"))
            factory = new DarkThemeFactory();
        else if (theme.equals("light"))
            factory = new LightThemeFactory();
        else {
            System.out.println("Invalid theme");
            return;
        }

        factory.createButton().render();
        factory.createCheckbox().render();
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


<img width="545" height="266" alt="image" src="https://github.com/user-attachments/assets/00ef4853-0c0d-4b06-af77-d3d09101d1aa" />

---

## RESULT:

Thus, the Java program to implement the **Abstract Factory Design Pattern** was executed successfully and the output was verified.
