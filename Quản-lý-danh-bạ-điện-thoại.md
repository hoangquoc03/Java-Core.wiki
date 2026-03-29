import java.util.Objects;

class Contact {
    private static int AUTO_ID = 1;

    private int id;
    private String name;
    private String phoneNumber;

    public Contact(String name, String phoneNumber) {
        this.id = AUTO_ID++;
        this.name = name;
        this.phoneNumber = phoneNumber;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getPhoneNumber() {
        return phoneNumber;
    }

    @Override
    public String toString() {
        return "ID: " + id + ", Name: " + name + ", Phone: " + phoneNumber;
    }

    // 🔥 Quan trọng: so sánh theo phoneNumber
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Contact)) return false;
        Contact c = (Contact) o;
        return phoneNumber.equals(c.phoneNumber);
    }

    @Override
    public int hashCode() {
        return Objects.hash(phoneNumber);
    }
}

import java.util.HashSet;
import java.util.Scanner;
import java.util.Set;

public class PhoneBookApp {
    public static void main(String[] args) {
        Set<Contact> contacts = new HashSet<>();
        Scanner sc = new Scanner(System.in);

        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm liên lạc");
            System.out.println("2. Xóa theo số điện thoại");
            System.out.println("3. Tìm kiếm theo số điện thoại");
            System.out.println("4. Hiển thị danh sách");
            System.out.println("0. Thoát");
            System.out.print("Chọn: ");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1:
                    System.out.print("Nhập tên: ");
                    String name = sc.nextLine();
                    System.out.print("Nhập số điện thoại: ");
                    String phone = sc.nextLine();

                    Contact newContact = new Contact(name, phone);

                    if (!contacts.add(newContact)) {
                        System.out.println("❌ Số điện thoại đã tồn tại!");
                    } else {
                        System.out.println("✅ Thêm thành công!");
                    }
                    break;

                case 2:
                    System.out.print("Nhập số điện thoại cần xóa: ");
                    String phoneDelete = sc.nextLine();

                    Contact toRemove = null;
                    for (Contact c : contacts) {
                        if (c.getPhoneNumber().equals(phoneDelete)) {
                            toRemove = c;
                            break;
                        }
                    }

                    if (toRemove != null) {
                        contacts.remove(toRemove);
                        System.out.println("✅ Xóa thành công!");
                    } else {
                        System.out.println("❌ Không tìm thấy!");
                    }
                    break;

                case 3:
                    System.out.print("Nhập số điện thoại cần tìm: ");
                    String phoneSearch = sc.nextLine();

                    boolean found = false;
                    for (Contact c : contacts) {
                        if (c.getPhoneNumber().equals(phoneSearch)) {
                            found = true;
                            break;
                        }
                    }

                    if (found) {
                        System.out.println("✅ Liên lạc tồn tại!");
                    } else {
                        System.out.println("❌ Không tồn tại!");
                    }
                    break;

                case 4:
                    if (contacts.isEmpty()) {
                        System.out.println("Danh bạ trống!");
                    } else {
                        System.out.println("📋 Danh sách liên lạc:");
                        for (Contact c : contacts) {
                            System.out.println(c);
                        }
                    }
                    break;

                case 0:
                    System.out.println("Thoát!");
                    return;

                default:
                    System.out.println("❌ Lựa chọn không hợp lệ!");
            }
        }
    }
}

