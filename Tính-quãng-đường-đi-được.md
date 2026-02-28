import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double speed;
        double time;
        double distance;

        // Nhập vận tốc
        System.out.print("Nhap van toc (km/h): ");
        speed = sc.nextDouble();

        // Kiểm tra vận tốc hợp lệ
        if (speed < 0) {
            System.out.println("Van toc khong duoc nho hon 0!");
            return;
        }

        // Nhập thời gian
        System.out.print("Nhap thoi gian (gio): ");
        time = sc.nextDouble();

        // Kiểm tra thời gian hợp lệ
        if (time < 0) {
            System.out.println("Thoi gian khong duoc nho hon 0!");
            return;
        }

        // Tính quãng đường
        distance = speed * time;

        // In kết quả
        System.out.printf("Quang duong di duoc = %.2f km", distance);
    }
}