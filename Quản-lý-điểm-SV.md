import java.util.Arrays;
import java.util.Scanner;

public class StudentScoreManager {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        double[] scores = new double[100];
        int n = 0;
        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Nhập điểm sinh viên");
            System.out.println("2. Hiển thị danh sách điểm");
            System.out.println("3. Đếm sinh viên đạt / trượt");
            System.out.println("4. Tìm điểm cao nhất");
            System.out.println("5. Sắp xếp điểm tăng dần");
            System.out.println("6. Thoát");

            System.out.print("Chọn chức năng: ");
            choice = scanner.nextInt();

            switch (choice) {

                case 1:
                    System.out.print("Nhập số sinh viên: ");
                    n = scanner.nextInt();

                    for (int i = 0; i < n; i++) {
                        System.out.print("Nhập điểm sinh viên " + (i + 1) + ": ");
                        scores[i] = scanner.nextDouble();
                    }
                    break;

                case 2:
                    System.out.println("Danh sách điểm:");
                    for (int i = 0; i < n; i++) {
                        System.out.println("SV " + (i + 1) + ": " + scores[i]);
                    }
                    break;

                case 3:
                    int pass = 0;
                    int fail = 0;
                    int excellent = 0;

                    for (int i = 0; i < n; i++) {

                        if (scores[i] >= 5)
                            pass++;
                        else
                            fail++;

                        if (scores[i] >= 8)
                            excellent++;
                    }

                    System.out.println("Sinh viên đạt: " + pass);
                    System.out.println("Sinh viên trượt: " + fail);
                    System.out.println("Sinh viên giỏi/xuất sắc: " + excellent);

                    break;

                case 4:
                    double max = scores[0];

                    for (int i = 1; i < n; i++) {
                        if (scores[i] > max) {
                            max = scores[i];
                        }
                    }

                    System.out.println("Điểm cao nhất: " + max);
                    break;

                case 5:
                    Arrays.sort(scores, 0, n);

                    System.out.println("Danh sách sau khi sắp xếp:");
                    for (int i = 0; i < n; i++) {
                        System.out.println(scores[i]);
                    }
                    break;

                case 6:
                    System.out.println("Thoát chương trình...");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (choice != 6);

        scanner.close();
    }
}