import java.util.Scanner;

public class ATM {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double soDu = 1_000_000;     // Số dư ban đầu
        final double SO_DU_TOI_THIEU = 50_000;

        try {
            System.out.print("Nhập số tiền muốn rút: ");
            double soTienRut = sc.nextDouble();

            // Kiểm tra số tiền hợp lệ (>0)
            if (soTienRut <= 0) {
                System.out.println("❌ Lỗi: Số tiền rút phải lớn hơn 0!");
            }
            // Kiểm tra vượt số dư
            else if (soTienRut > soDu) {
                System.out.println("❌ Lỗi: Số tiền rút vượt quá số dư!");
            }
            // Kiểm tra số dư tối thiểu
            else if ((soDu - soTienRut) < SO_DU_TOI_THIEU) {
                System.out.println("❌ Lỗi: Tài khoản phải duy trì số dư tối thiểu 50.000 đồng!");
            }
            // Thành công
            else {
                soDu -= soTienRut;
                System.out.println("✅ Rút tiền thành công!");
                System.out.println("Số tiền đã rút: " + soTienRut + " đồng");
                System.out.println("Số dư còn lại: " + soDu + " đồng");
            }

        } catch (Exception e) {
            System.out.println("❌ Lỗi: Vui lòng nhập một số hợp lệ!");
        } finally {
            sc.close();
        }
    }
}