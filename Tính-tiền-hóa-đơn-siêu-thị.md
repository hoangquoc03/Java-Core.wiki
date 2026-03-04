import java.util.Scanner;

public class HoaDonSieuThi {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Nhập thông tin
        System.out.print("Nhập tên khách hàng: ");
        String tenKhach = scanner.nextLine();

        System.out.print("Nhập tên sản phẩm: ");
        String tenSanPham = scanner.nextLine();

        System.out.print("Nhập giá sản phẩm: ");
        double gia = scanner.nextDouble();

        System.out.print("Nhập số lượng mua: ");
        int soLuong = scanner.nextInt();

        System.out.print("Khách có thẻ thành viên (true/false): ");
        boolean thanhVien = scanner.nextBoolean();

        // Tính toán
        double thanhTien = gia * soLuong;
        double giamGia = 0;

        if (thanhVien) {
            giamGia = thanhTien * 0.10; // giảm 10%
        }

        double tienSauGiam = thanhTien - giamGia;
        double vat = tienSauGiam * 0.08; // VAT 8%
        double tongThanhToan = tienSauGiam + vat;

        // In hóa đơn
        System.out.println("\n===== HÓA ĐƠN THANH TOÁN =====");
        System.out.println("Khách hàng: " + tenKhach);
        System.out.println("Sản phẩm: " + tenSanPham);
        System.out.println("Số lượng: " + soLuong);
        System.out.println("Đơn giá: " + gia);
        System.out.println("Thành tiền: " + thanhTien);
        System.out.println("Giảm giá: " + giamGia);
        System.out.println("Tiền VAT (8%): " + vat);
        System.out.println("Tổng thanh toán: " + tongThanhToan);

        scanner.close();
    }
}