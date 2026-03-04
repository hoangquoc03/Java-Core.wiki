import java.util.ArrayList;
import java.util.Scanner;

public class QuanLyLuongNhanVien {

    static ArrayList<Double> danhSachLuong = new ArrayList<>();

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        int luaChon;

        do {
            System.out.println("\n===== MENU QUẢN LÝ LƯƠNG =====");
            System.out.println("1. Nhập lương nhân viên");
            System.out.println("2. Hiển thị thống kê");
            System.out.println("3. Tính tổng tiền thưởng");
            System.out.println("4. Thoát");
            System.out.print("Chọn chức năng: ");

            luaChon = scanner.nextInt();

            switch (luaChon) {
                case 1:
                    nhapLuong(scanner);
                    break;
                case 2:
                    hienThiThongKe();
                    break;
                case 3:
                    tinhTienThuong();
                    break;
                case 4:
                    System.out.println("Kết thúc chương trình.");
                    System.exit(0);
                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (true);
    }

    // ===============================
    // CHỨC NĂNG 1: Nhập lương
    // ===============================
    public static void nhapLuong(Scanner scanner) {

        while (true) {
            System.out.print("Nhập lương (0 - 500 triệu, -1 để kết thúc): ");
            double luong = scanner.nextDouble();

            if (luong == -1) {
                break;
            }

            if (luong < 0 || luong > 500_000_000) {
                System.out.println("Lương không hợp lệ! Nhập lại.");
                continue;
            }

            danhSachLuong.add(luong);

            // Phân loại thu nhập
            if (luong < 5_000_000) {
                System.out.println("Phân loại: Thu nhập thấp");
            } else if (luong <= 15_000_000) {
                System.out.println("Phân loại: Thu nhập trung bình");
            } else if (luong <= 50_000_000) {
                System.out.println("Phân loại: Thu nhập khá");
            } else {
                System.out.println("Phân loại: Thu nhập cao");
            }
        }
    }

    // ===============================
    // CHỨC NĂNG 2: Thống kê
    // ===============================
    public static void hienThiThongKe() {

        if (danhSachLuong.isEmpty()) {
            System.out.println("Chưa có dữ liệu");
            return;
        }

        double tong = 0;
        double max = Double.MIN_VALUE;
        double min = Double.MAX_VALUE;

        for (double luong : danhSachLuong) {
            tong += luong;
            if (luong > max) max = luong;
            if (luong < min) min = luong;
        }

        double trungBinh = tong / danhSachLuong.size();

        System.out.println("\n===== THỐNG KÊ =====");
        System.out.println("Số nhân viên: " + danhSachLuong.size());
        System.out.println("Tổng lương: " + tong);
        System.out.println("Lương trung bình: " + trungBinh);
        System.out.println("Lương cao nhất: " + max);
        System.out.println("Lương thấp nhất: " + min);
    }

    // ===============================
    // CHỨC NĂNG 3: Tính thưởng
    // ===============================
    public static void tinhTienThuong() {

        if (danhSachLuong.isEmpty()) {
            System.out.println("Chưa có dữ liệu");
            return;
        }

        double tongThuong = 0;

        for (double luong : danhSachLuong) {

            if (luong <= 5_000_000) {
                tongThuong += luong * 0.05;
            } else if (luong <= 15_000_000) {
                tongThuong += luong * 0.10;
            } else if (luong <= 50_000_000) {
                tongThuong += luong * 0.15;
            } else if (luong <= 100_000_000) {
                tongThuong += luong * 0.20;
            } else {
                tongThuong += luong * 0.25;
            }
        }

        System.out.println("Tổng số tiền thưởng cho nhân viên: " + tongThuong);
    }
}