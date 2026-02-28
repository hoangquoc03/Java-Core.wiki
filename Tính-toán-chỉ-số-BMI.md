import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Nhập dữ liệu
        System.out.print("Nhap can nang (kg): ");
        double weight = sc.nextDouble();

        System.out.print("Nhap chieu cao (m): ");
        double height = sc.nextDouble();

        // Tính BMI
        double bmi = weight / (height * height);

        // In kết quả (làm tròn 2 chữ số thập phân)
        System.out.printf("Chi so BMI = %.2f", bmi);
    }
}