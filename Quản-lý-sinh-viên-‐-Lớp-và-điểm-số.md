import java.util.Scanner;

class Student {
    private int id;
    private String name;
    private double gpa;

    // static: đếm số sinh viên
    private static int countStudent = 0;

    // hằng số
    public final double SCORE_FACTOR = 0.25;

    // Constructor không tham số
    public Student() {
        countStudent++;
    }

    // Constructor có tham số (constructor chaining)
    public Student(int id, String name, double gpa) {
        this(); // gọi constructor không tham số
        this.id = id;
        this.name = name;
        this.gpa = gpa;
    }

    // Nhập dữ liệu
    public void input(Scanner sc) {
        System.out.print("Nhập ID: ");
        id = sc.nextInt();
        sc.nextLine();

        System.out.print("Nhập tên: ");
        name = sc.nextLine();

        System.out.print("Nhập GPA: ");
        gpa = sc.nextDouble();
    }

    // In thông tin
    public void print() {
        System.out.println("ID: " + id +
                ", Name: " + name +
                ", GPA: " + gpa);
    }

    // Getter GPA
    public double getGpa() {
        return gpa;
    }

    // Lấy tổng số sinh viên
    public static int getTotalStudent() {
        return countStudent;
    }
} 

import java.util.ArrayList;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        ArrayList<Student> list = new ArrayList<>();

        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Nhập danh sách sinh viên");
            System.out.println("2. In danh sách sinh viên");
            System.out.println("3. Tìm sinh viên có GPA cao nhất");
            System.out.println("4. Hiển thị tổng số sinh viên");
            System.out.println("0. Thoát");
            System.out.print("Chọn: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    System.out.print("Nhập số lượng sinh viên: ");
                    int n = sc.nextInt();
                    sc.nextLine();

                    for (int i = 0; i < n; i++) {
                        System.out.println("\nSinh viên " + (i + 1) + ":");
                        Student s = new Student(); // tăng count
                        s.input(sc);
                        list.add(s);
                    }
                    break;

                case 2:
                    System.out.println("\n--- Danh sách sinh viên ---");
                    for (Student s : list) {
                        s.print();
                    }
                    break;

                case 3:
                    if (list.isEmpty()) {
                        System.out.println("Danh sách rỗng!");
                        break;
                    }

                    Student max = list.get(0);

                    for (Student s : list) {
                        if (s.getGpa() > max.getGpa()) {
                            max = s;
                        }
                    }

                    System.out.println("\nSinh viên có GPA cao nhất:");
                    max.print();
                    break;

                case 4:
                    System.out.println("Tổng số sinh viên: " + Student.getTotalStudent());
                    break;

                case 0:
                    System.out.println("Thoát chương trình!");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (choice != 0);

        sc.close();
    }
}