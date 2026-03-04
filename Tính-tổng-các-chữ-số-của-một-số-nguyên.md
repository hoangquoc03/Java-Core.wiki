import java.util.Scanner;

public class TongChuSo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Nhập một số nguyên N: ");
        int N = scanner.nextInt();

        // Nếu số âm thì chuyển thành dương
        N = Math.abs(N);

        int tong = 0;

        // Tách từng chữ số và cộng lại
        while (N > 0) {
            tong += N % 10;  // lấy chữ số cuối
            N /= 10;        // bỏ chữ số cuối
        }

        System.out.println("Tổng các chữ số là: " + tong);

        scanner.close();
    }
}