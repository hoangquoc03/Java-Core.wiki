import java.util.Scanner;

public class DocSoBaChuSo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Nhập số nguyên từ 100 đến 999: ");
        int number = scanner.nextInt();

        if (number < 100 || number > 999) {
            System.out.println("Số nhập vào không hợp lệ");
        } else {
            int hundreds = number / 100;
            int tens = (number % 100) / 10;
            int units = number % 10;

            String result = "";

            // Đọc hàng trăm
            result += readDigit(hundreds) + " trăm";

            // Đọc hàng chục và hàng đơn vị
            if (tens == 0 && units != 0) {
                result += " lẻ " + readDigit(units);
            } 
            else if (tens == 1) {
                result += " mười";
                if (units == 1) {
                    result += " một";
                } else if (units == 5) {
                    result += " lăm";
                } else if (units != 0) {
                    result += " " + readDigit(units);
                }
            } 
            else if (tens > 1) {
                result += " " + readDigit(tens) + " mươi";
                if (units == 1) {
                    result += " một";
                } else if (units == 5) {
                    result += " lăm";
                } else if (units != 0) {
                    result += " " + readDigit(units);
                }
            }

            System.out.println(result);
        }

        scanner.close();
    }

    // Hàm đọc một chữ số
    public static String readDigit(int digit) {
        switch (digit) {
            case 1: return "Một";
            case 2: return "Hai";
            case 3: return "Ba";
            case 4: return "Bốn";
            case 5: return "Năm";
            case 6: return "Sáu";
            case 7: return "Bảy";
            case 8: return "Tám";
            case 9: return "Chín";
            default: return "";
        }
    }
}