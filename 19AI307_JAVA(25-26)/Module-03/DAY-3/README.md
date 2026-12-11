# Ex.No:3(C) ABSTRACTION
## PROGRAM:

Program to implement a conditional statement using Java
## Developed by: PRAVEEN RAJ G
## RegisterNumber: 212224040245

## SOURCE CODE:
```
import java.util.*;

abstract class GameScore
{
    abstract int finalScore();
}

class ArcadeGame extends GameScore
{
    int base;
    int level;
    ArcadeGame(int base,int level)
    {
        this.base=base;
        this.level=level;
    }
    @Override
    int finalScore()
    {
        return (base+(level*100));
    }
}
class PuzzleGame extends GameScore
{
    int attempts;
    PuzzleGame(int attempts)
    {
        this.attempts=attempts;
    }
    @Override
    int finalScore()
    {
        return ((attempts <= 3) ? 1000 - (attempts * 100) : 500);
    }
}
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int type = sc.nextInt();
        GameScore game;
        
        if (type == 1) {
            int base = sc.nextInt();
            int level = sc.nextInt();
            game = new ArcadeGame(base, level);
        } else {
            int attempts = sc.nextInt();
            game = new PuzzleGame(attempts);
        }
        
        System.out.println(game.finalScore());
    }
}
```

## OUTPUT:
<img width="354" height="206" alt="image" src="https://github.com/user-attachments/assets/c7d29ada-3636-4732-847f-28a95ba50bc8" />

## RESULT:
The program successfully calculates and displays the final score based on game type and user input using abstract methods and dynamic method dispatch.
