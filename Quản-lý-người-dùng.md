import java.util.ArrayList;
import java.util.Scanner;

class User {

    String name;
    String email;
    String phone;
    String password;

    public User(String name, String email, String phone, String password) {
        this.name = name;
        this.email = email;
        this.phone = phone;
        this.password = password;
    }
}

public class UserManager {

    static ArrayList<User> users = new ArrayList<>();
    static Scanner scanner = new Scanner(System.in);

    static boolean isValidEmail(String email) {
        return email.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$");
    }

    static boolean isValidPhone(String phone) {
        return phone.matches("^(03|05|07|08|09)[0-9]{8}$");
    }

    static boolean isValidPassword(String password) {
        return password.matches("^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@#$!%]).{8,}$");
    }

    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm người dùng");
            System.out.println("2. Hiển thị danh sách người dùng");
            System.out.println("3. Tìm người dùng theo email");
            System.out.println("4. Kiểm tra mật khẩu mạnh");
            System.out.println("5. Thoát");

            System.out.print("Chọn chức năng: ");
            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1:
                    System.out.print("Nhập họ tên: ");
                    String name = scanner.nextLine();

                    String email;
                    do {
                        System.out.print("Nhập email: ");
                        email = scanner.nextLine();
                    } while (!isValidEmail(email));

                    String phone;
                    do {
                        System.out.print("Nhập số điện thoại: ");
                        phone = scanner.nextLine();
                    } while (!isValidPhone(phone));

                    String password;
                    do {
                        System.out.print("Nhập mật khẩu: ");
                        password = scanner.nextLine();
                    } while (!isValidPassword(password));

                    users.add(new User(name, email, phone, password));
                    System.out.println("Thêm người dùng thành công!");
                    break;

                case 2:
                    System.out.println("Danh sách người dùng:");
                    for (User u : users) {
                        System.out.println(u.name + " | " + u.email + " | " + u.phone);
                    }
                    break;

                case 3:
                    System.out.print("Nhập email cần tìm: ");
                    String searchEmail = scanner.nextLine();

                    for (User u : users) {
                        if (u.email.equalsIgnoreCase(searchEmail)) {
                            System.out.println("Tìm thấy: " + u.name + " | " + u.phone);
                        }
                    }
                    break;

                case 4:
                    System.out.print("Nhập mật khẩu cần kiểm tra: ");
                    String checkPass = scanner.nextLine();

                    if (isValidPassword(checkPass))
                        System.out.println("Mật khẩu mạnh");
                    else
                        System.out.println("Mật khẩu yếu");

                    break;

                case 5:
                    System.out.println("Thoát chương trình...");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (choice != 5);
    }
}