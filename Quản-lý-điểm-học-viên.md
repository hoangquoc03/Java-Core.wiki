import java.util.Scanner;

public class QuanLyDiemHocVien {

    static int tongHocVien = 0;
    static double tongDiem = 0;
    static double diemMax = Double.MIN_VALUE;
    static double diemMin = Double.MAX_VALUE;

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        int luaChon;

        do {
            System.out.println("\n===== MENU QUẢN LÝ ĐIỂM =====");
            System.out.println("1. Nhập điểm học viên");
            System.out.println("2. Hiển thị thống kê");
            System.out.println("3. Thoát");
            System.out.print("Chọn chức năng: ");

            luaChon = scanner.nextInt();

            switch (luaChon) {
                case 1:
                    nhapDiem(scanner);
                    break;
                case 2:
                    hienThiThongKe();
                    break;
                case 3:
                    System.out.println("Kết thúc chương trình.");
                    System.exit(0);
                    break;
                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (true);
    }

    // ==========================
    // CHỨC NĂNG 1: Nhập điểm
    // ==========================
    public static void nhapDiem(Scanner scanner) {

        while (true) {
            System.out.print("Nhập điểm (0-10), nhập -1 để kết thúc: ");
            double diem = scanner.nextDouble();

            if (diem == -1) {
                break;
            }

            if (diem < 0 || diem > 10) {
                System.out.println("Điểm không hợp lệ! Vui lòng nhập lại.");
                continue;
            }

            // Cập nhật thống kê
            tongHocVien++;
            tongDiem += diem;

            if (diem > diemMax) diemMax = diem;
            if (diem < diemMin) diemMin = diem;

            // Xếp loại học lực
            if (diem < 5) {
                System.out.println("Xếp loại: Yếu");
            } else if (diem < 7) {
                System.out.println("Xếp loại: Trung Bình");
            } else if (diem < 8) {
                System.out.println("Xếp loại: Khá");
            } else if (diem < 9) {
                System.out.println("Xếp loại: Giỏi");
            } else {
                System.out.println("Xếp loại: Xuất sắc");
            }
        }
    }

    // ==========================
    // CHỨC NĂNG 2: Thống kê
    // ==========================
    public static void hienThiThongKe() {

        if (tongHocVien == 0) {
            System.out.println("Chưa có dữ liệu");
            return;
        }

        double diemTrungBinh = tongDiem / tongHocVien;

        System.out.println("\n===== THỐNG KÊ =====");
        System.out.println("Số học viên: " + tongHocVien);
        System.out.println("Điểm trung bình: " + diemTrungBinh);
        System.out.println("Điểm cao nhất: " + diemMax);
        System.out.println("Điểm thấp nhất: " + diemMin);
    }
}