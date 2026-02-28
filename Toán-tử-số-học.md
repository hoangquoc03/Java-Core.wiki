
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Nhập số thứ nhất:");
        double a = sc.nextDouble();
        System.out.println("Nhập số thứ hai:");
        double b = sc.nextDouble();
        System.out.printf("firstNumber = %f\n",a);
        System.out.printf("secondNumber = %f\n",b);
        System.out.printf("Tổng = %f\n",a+b);
        System.out.printf("Hiệu = %f\n",a-b);
        System.out.printf("Tích = %f\n",a*b);
        System.out.printf("Thương = %f\n",a/b);
        System.out.printf("Phần dư = %f\n",a%b);
    }
}