import java.util.Random;
import java.util.Scanner;
import java.util.regex.Pattern;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String str = "";
        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Nhập chuỗi");
            System.out.println("2. Đếm số ký tự");
            System.out.println("3. Đảo ngược chuỗi");
            System.out.println("4. Kiểm tra Palindrome");
            System.out.println("5. Chuẩn hóa chuỗi");
            System.out.println("6. Thoát");
            System.out.print("Chọn chức năng: ");

            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1:
                    System.out.print("Nhập chuỗi: ");
                    str = scanner.nextLine();
                    break;

                case 2:
                    int upper = 0, lower = 0, digit = 0, special = 0;

                    for (int i = 0; i < str.length(); i++) {
                        char c = str.charAt(i);

                        if (Character.isUpperCase(c))
                            upper++;
                        else if (Character.isLowerCase(c))
                            lower++;
                        else if (Character.isDigit(c))
                            digit++;
                        else
                            special++;
                    }

                    System.out.println("Chữ hoa: " + upper);
                    System.out.println("Chữ thường: " + lower);
                    System.out.println("Chữ số: " + digit);
                    System.out.println("Ký tự đặc biệt: " + special);
                    break;

                case 3:
                    String reversed = new StringBuilder(str).reverse().toString();
                    System.out.println("Chuỗi đảo ngược: " + reversed);
                    break;

                case 4:
                    String reversedStr = new StringBuilder(str).reverse().toString();

                    if (str.equalsIgnoreCase(reversedStr))
                        System.out.println("Chuỗi là Palindrome");
                    else
                        System.out.println("Chuỗi không phải Palindrome");
                    break;

                case 5:
                    String normalized = str.trim().replaceAll("\\s+", " ");

                    if (normalized.length() > 0) {
                        normalized = normalized.substring(0,1).toUpperCase()
                                + normalized.substring(1);
                    }

                    System.out.println("Chuỗi sau khi chuẩn hóa: " + normalized);
                    break;

                case 6:
                    System.out.println("Thoát chương trình...");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (choice != 6);

        scanner.close();
    }
}