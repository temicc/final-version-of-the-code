# final-version-of-the-code
import java.util.Scanner;


The purpose of the code is that after entering the height (h) into the console, a figure (triangle) with the height that was entered into the console is displayed

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Введите h (>=2): ");
        int h = sc.nextInt();
        if (h < 2) {
            System.out.println("h должно быть >= 2");
            return;
        }

        for (int i = 0; i < h; i++) {
            int leading = h - i - 1;
            for (int s = 0; s < leading; s++) System.out.print(' ');

            System.out.print('/');

            if (i == 0) {
                System.out.print('\\');
            } else if (i == h - 1) {
                int underscores = 2 * h - 2;
                for (int u = 0; u < underscores; u++) System.out.print('_');
                System.out.print('\\');
            } else {
                int innerSpaces = 2 * i;
                for (int sp = 0; sp < innerSpaces; sp++) System.out.print(' ');
                System.out.print('\\');
            }

            System.out.println();
        }
    }
}
