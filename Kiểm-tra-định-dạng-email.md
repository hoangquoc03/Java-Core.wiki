import java.util.Scanner;
import java.util.regex.Pattern;

public class Main {
    public  static boolean isEmailValid(String email){
        final String regex = "^[a-zA-Z0-9_+&*-]+(?:\\.[a-zA-Z0-9_+&*-]+)*@" +
                "(?:[a-zA-Z0-9-]+\\.)+[a-zA-Z]{2,7}$";
        return Pattern.matches(regex,email);
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Nhap email:");
        String input = sc.nextLine();
        if(isEmailValid(input)){
            System.out.println("Email hop le");
        } else {
            System.out.println("email khong hop le");
        }
    }
}