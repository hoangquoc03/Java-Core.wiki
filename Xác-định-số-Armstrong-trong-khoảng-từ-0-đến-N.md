import java.util.Scanner;

public class SoArmstrongDenN {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int N;

        // Yêu cầu nhập lại đến khi đúng
        while (true) {
            System.out.print("Nhập số nguyên dương N: ");
            if (scanner.hasNextInt()) {
                N = scanner.nextInt();
                if (N >= 0) {
                    break;
                }
            } else {
                scanner.next(); // bỏ giá trị sai
            }
            System.out.println("Số nhập vào không hợp lệ");
        }

        System.out.println("Các số Armstrong từ 0 đến " + N + " là:");

        for (int i = 0; i <= N; i++) {
            if (isArmstrong(i)) {
                System.out.print(i + " ");
            }
        }

        scanner.close();
    }

    // Hàm kiểm tra số Armstrong
    public static boolean isArmstrong(int number) {
        int original = number;
        int sum = 0;
        int digits = countDigits(number);

        while (number > 0) {
            int digit = number % 10;
            sum += Math.pow(digit, digits);
            number /= 10;
        }

        return sum == original;
    }

    // Hàm đếm số chữ số
    public static int countDigits(int number) {
        if (number == 0) return 1;

        int count = 0;
        while (number > 0) {
            count++;
            number /= 10;
        }
        return count;
    }
}