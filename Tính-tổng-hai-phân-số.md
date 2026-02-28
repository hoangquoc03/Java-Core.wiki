import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Nhập phân số thứ nhất
        System.out.println("Nhap tu so phan so thu nhat:");
        int a = sc.nextInt();
        System.out.println("Nhap mau so phan so thu nhat:");
        int b = sc.nextInt();

        // Nhập phân số thứ hai
        System.out.println("Nhap tu so phan so thu hai:");
        int c = sc.nextInt();
        System.out.println("Nhap mau so phan so thu hai:");
        int d = sc.nextInt();

        // Tính tổng
        int tuMoi = a * d + c * b;
        int mauMoi = b * d;

        // In kết quả
        System.out.println("Tong hai phan so la: " + tuMoi + "/" + mauMoi);
    }
}