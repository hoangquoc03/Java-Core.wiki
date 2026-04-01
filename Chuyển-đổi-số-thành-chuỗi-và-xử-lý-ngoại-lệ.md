import java.util.ArrayList;
import java.util.Scanner;

public class ChuyenDoiChuoiSo {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        ArrayList<Integer> danhSachHopLe = new ArrayList<>();
        int soLuongKhongHopLe = 0;

        System.out.println("Nhập các chuỗi (gõ 'exit' để kết thúc):");

        while (true) {
            System.out.print("Nhập: ");
            String input = sc.nextLine();

            // Điều kiện dừng
            if (input.equalsIgnoreCase("exit")) {
                break;
            }

            try {
                // Chuyển đổi sang số nguyên
                int number = Integer.parseInt(input);
                danhSachHopLe.add(number);
            } catch (NumberFormatException e) {
                // Nếu lỗi → không hợp lệ
                soLuongKhongHopLe++;
                System.out.println("❌ '" + input + "' không phải số nguyên hợp lệ!");
            }
        }

        // Kết quả
        System.out.println("\n===== KẾT QUẢ =====");
        System.out.println("Số lượng chuỗi hợp lệ: " + danhSachHopLe.size());
        System.out.println("Số lượng chuỗi không hợp lệ: " + soLuongKhongHopLe);

        System.out.println("Danh sách số nguyên hợp lệ:");
        for (int num : danhSachHopLe) {
            System.out.print(num + " ");
        }

        sc.close();
    }
}

while (true) {
    String input = sc.nextLine();
    if (input.equalsIgnoreCase("exit")) break;
}

