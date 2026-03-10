import java.util.Random;
import java.util.Scanner;
import java.util.regex.Pattern;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        ArrayList<String> students = new ArrayList<>();

        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm tên sinh viên");
            System.out.println("2. Hiển thị danh sách");
            System.out.println("3. Tìm tên chứa từ khóa");
            System.out.println("4. Đếm tên bắt đầu bằng chữ cái");
            System.out.println("5. Sắp xếp danh sách A-Z");
            System.out.println("6. Thoát");

            System.out.print("Chọn chức năng: ");
            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1:
                    System.out.print("Nhập tên sinh viên: ");
                    String name = scanner.nextLine();
                    students.add(name);
                    System.out.println("Đã thêm sinh viên.");
                    break;

                case 2:
                    System.out.println("Danh sách sinh viên:");
                    for (String student : students) {
                        System.out.println(student);
                    }
                    break;

                case 3:
                    System.out.print("Nhập từ khóa tìm kiếm: ");
                    String keyword = scanner.nextLine();

                    System.out.println("Kết quả tìm kiếm:");
                    for (String student : students) {
                        if (student.toLowerCase().contains(keyword.toLowerCase())) {
                            System.out.println(student);
                        }
                    }
                    break;

                case 4:
                    System.out.print("Nhập chữ cái: ");
                    String letter = scanner.nextLine();

                    int count = 0;
                    for (String student : students) {
                        if (student.toLowerCase().startsWith(letter.toLowerCase())) {
                            count++;
                        }
                    }

                    System.out.println("Số sinh viên bắt đầu bằng '" + letter + "': " + count);
                    break;

                case 5:
                    Collections.sort(students);
                    System.out.println("Danh sách sau khi sắp xếp:");
                    for (String student : students) {
                        System.out.println(student);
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