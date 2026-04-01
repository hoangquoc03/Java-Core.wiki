import java.util.Scanner;

public class KiemTraSoNguyenTo {

    // Hàm kiểm tra số nguyên tố
    public static boolean laSoNguyenTo(int n) {
        if (n < 2) {
            return false;
        }

        for (int i = 2; i <= Math.sqrt(n); i++) {
            if (n % i == 0) {
                return false;
            }
        }

        return true;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        try {
            System.out.print("Nhập một số nguyên: ");
            int n = sc.nextInt();

            // Kiểm tra hợp lệ
            if (n <= 0) {
                System.out.println("❌ Số không hợp lệ! Vui lòng nhập số > 0.");
            } else {
                // Kiểm tra số nguyên tố
                if (laSoNguyenTo(n)) {
                    System.out.println(n + " là số nguyên tố.");
                } else {
                    System.out.println(n + " không phải là số nguyên tố.");
                }
            }

        } catch (Exception e) {
            System.out.println("❌ Lỗi: Bạn phải nhập số nguyên hợp lệ!");
        } finally {
            sc.close();
        }
    }
}