import java.util.Scanner;

public class KiemTraTamGiac {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Nhập cạnh a: ");
        int a = scanner.nextInt();

        System.out.print("Nhập cạnh b: ");
        int b = scanner.nextInt();

        System.out.print("Nhập cạnh c: ");
        int c = scanner.nextInt();

        // Kiểm tra cạnh có hợp lệ (phải dương)
        if (a <= 0 || b <= 0 || c <= 0) {
            System.out.println("Ba cạnh không tạo thành tam giác.");
        }
        // Kiểm tra điều kiện tam giác
        else if (a + b <= c || a + c <= b || b + c <= a) {
            System.out.println("Ba cạnh không tạo thành tam giác.");
        }
        else {
            // Phân loại tam giác
            if (a == b && b == c) {
                System.out.println("Đây là tam giác đều.");
            }
            else if (a == b || a == c || b == c) {
                System.out.println("Đây là tam giác cân.");
            }
            else if (a * a + b * b == c * c ||
                     a * a + c * c == b * b ||
                     b * b + c * c == a * a) {
                System.out.println("Đây là tam giác vuông.");
            }
            else {
                System.out.println("Đây là tam giác thường.");
            }
        }

        scanner.close();
    }
}