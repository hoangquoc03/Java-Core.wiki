import java.util.ArrayList;
import java.util.Collections;
import java.util.Scanner;

public class LicensePlateManager {

    static ArrayList<String> plates = new ArrayList<>();
    static Scanner scanner = new Scanner(System.in);

    static boolean isValidPlate(String plate) {
        return plate.matches("^[0-9]{2}[A-Z]-[0-9]{3}\\.[0-9]{2}$");
    }

    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm biển số xe");
            System.out.println("2. Hiển thị danh sách");
            System.out.println("3. Tìm biển số chính xác");
            System.out.println("4. Tìm biển số theo mã tỉnh");
            System.out.println("5. Sắp xếp biển số");
            System.out.println("6. Thoát");

            System.out.print("Chọn chức năng: ");
            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1:
                    System.out.print("Nhập biển số xe: ");
                    String plate = scanner.nextLine();

                    if (isValidPlate(plate)) {
                        plates.add(plate);
                        System.out.println("Thêm thành công!");
                    } else {
                        System.out.println("Biển số không đúng định dạng!");
                    }
                    break;

                case 2:
                    System.out.println("Danh sách biển số:");
                    for (String p : plates) {
                        System.out.println(p);
                    }
                    break;

                case 3:
                    System.out.print("Nhập biển số cần tìm: ");
                    String search = scanner.nextLine();

                    if (plates.contains(search))
                        System.out.println("Tìm thấy biển số!");
                    else
                        System.out.println("Không tìm thấy!");
                    break;

                case 4:
                    System.out.print("Nhập mã tỉnh (2 số): ");
                    String province = scanner.nextLine();

                    System.out.println("Biển số thuộc tỉnh " + province + ":");

                    for (String p : plates) {

                        String provinceCode = p.substring(0, 2);

                        if (provinceCode.equals(province)) {
                            System.out.println(p);
                        }
                    }
                    break;

                case 5:
                    Collections.sort(plates);

                    System.out.println("Danh sách sau khi sắp xếp:");
                    for (String p : plates) {
                        System.out.println(p);
                    }
                    break;

                case 6:
                    System.out.println("Thoát chương trình...");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (choice != 6);
    }
}