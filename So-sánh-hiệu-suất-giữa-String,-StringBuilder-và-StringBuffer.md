import java.util.Scanner;
import java.util.regex.Pattern;

public class Main {

    public static void main(String[] args) {
        int iterations = 1_000_000;

        // String
        long startTime = System.currentTimeMillis();
        String str = "Hello";

        for (int i = 0; i < iterations; i++) {
            str += " World";
        }

        long endTime = System.currentTimeMillis();
        System.out.println("Time with String: " + (endTime - startTime) + " ms");


        // StringBuilder
        startTime = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder("Hello");

        for (int i = 0; i < iterations; i++) {
            sb.append(" World");
        }

        endTime = System.currentTimeMillis();
        System.out.println("Time with StringBuilder: " + (endTime - startTime) + " ms");


        // StringBuffer
        startTime = System.currentTimeMillis();
        StringBuffer sbf = new StringBuffer("Hello");

        for (int i = 0; i < iterations; i++) {
            sbf.append(" World");
        }

        endTime = System.currentTimeMillis();
        System.out.println("Time with StringBuffer: " + (endTime - startTime) + " ms");
    }
}