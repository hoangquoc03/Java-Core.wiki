import java.util.ArrayList;
import java.util.Scanner;

// Custom Exception
class InvalidPhoneNumberLengthException extends Exception {

    public InvalidPhoneNumberLengthException(String message) {
        super(message);
    }

    // Hàm kiểm tra số điện thoại
    public static void validatePhoneNumber(String phone) throws InvalidPhoneNumberLengthException {

        // Kiểm tra độ dài
        if (phone.length() != 10) {
            throw new InvalidPhoneNumberLengthException("Sai độ dài (phải 10 chữ số)");
        }

        // Kiểm tra ký tự (chỉ cho phép số)
        for (char c : phone.toCharArray()) {
            if (!Character.isDigit(c)) {
                throw new InvalidPhoneNumberLengthException("Chứa ký tự không hợp lệ");
            }
        }
    }
}

public class KiemTraSoDienThoai {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        ArrayList<String> danhSachHopLe = new ArrayList<>();
        ArrayList<String> danhSachKhongHopLe = new ArrayList<>();

        System.out.println("Nhập danh sách số điện thoại (cách nhau bằng dấu phẩy):");
        String input = sc.nextLine();

        // Tách chuỗi
        String[] phones = input.split(",");

        for (String phone : phones) {
            phone = phone.trim(); // loại bỏ khoảng trắng đầu/cuối

            try {
                InvalidPhoneNumberLengthException.validatePhoneNumber(phone);
                danhSachHopLe.add(phone);
            } catch (InvalidPhoneNumberLengthException e) {
                danhSachKhongHopLe.add(phone + " - " + e.getMessage());
            }
        }

        // Hiển thị kết quả
        System.out.println("\n===== KẾT QUẢ =====");

        System.out.println("Danh sách số điện thoại hợp lệ:");
        for (String p : danhSachHopLe) {
            System.out.println(p);
        }

        System.out.println("\nDanh sách số điện thoại không hợp lệ:");
        for (String p : danhSachKhongHopLe) {
            System.out.println(p);
        }

        sc.close();
    }
}

class InvalidPhoneNumberLengthException extends Exception

