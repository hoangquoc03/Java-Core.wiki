interface Manage<T> {
    void add(T item);
    void update(int index, T item);
    void delete(int index);
    void display();
}

class Student {
    private String name;

    public Student(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return "Student: " + name;
    }
}

import java.util.ArrayList;

class AttendanceManager implements Manage<Student> {
    private ArrayList<Student> list = new ArrayList<>();

    @Override
    public void add(Student item) {
        list.add(item);
        System.out.println("✅ Thêm sinh viên thành công!");
    }

    @Override
    public void update(int index, Student item) {
        if (index >= 0 && index < list.size()) {
            list.set(index, item);
            System.out.println("✅ Cập nhật thành công!");
        } else {
            System.out.println("❌ Index không hợp lệ!");
        }
    }

    @Override
    public void delete(int index) {
        if (index >= 0 && index < list.size()) {
            list.remove(index);
            System.out.println("✅ Xóa thành công!");
        } else {
            System.out.println("❌ Index không hợp lệ!");
        }
    }

    @Override
    public void display() {
        if (list.isEmpty()) {
            System.out.println("Danh sách rỗng!");
            return;
        }

        System.out.println("📋 Danh sách sinh viên:");
        for (int i = 0; i < list.size(); i++) {
            System.out.println(i + ". " + list.get(i));
        }
    }
}

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        AttendanceManager manager = new AttendanceManager();

        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm sinh viên");
            System.out.println("2. Sửa sinh viên");
            System.out.println("3. Xóa sinh viên");
            System.out.println("4. Hiển thị danh sách");
            System.out.println("0. Thoát");
            System.out.print("Chọn: ");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1:
                    System.out.print("Nhập tên sinh viên: ");
                    String name = sc.nextLine();
                    manager.add(new Student(name));
                    break;

                case 2:
                    System.out.print("Nhập index cần sửa: ");
                    int updateIndex = Integer.parseInt(sc.nextLine());
                    System.out.print("Nhập tên mới: ");
                    String newName = sc.nextLine();
                    manager.update(updateIndex, new Student(newName));
                    break;

                case 3:
                    System.out.print("Nhập index cần xóa: ");
                    int deleteIndex = Integer.parseInt(sc.nextLine());
                    manager.delete(deleteIndex);
                    break;

                case 4:
                    manager.display();
                    break;

                case 0:
                    System.out.println("Thoát chương trình!");
                    return;

                default:
                    System.out.println("❌ Lựa chọn không hợp lệ!");
            }
        }
    }
}