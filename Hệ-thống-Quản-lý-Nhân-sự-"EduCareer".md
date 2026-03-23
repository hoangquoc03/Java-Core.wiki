interface ICapability {
    void checkPerformance();
}
abstract class Staff {
    protected String id;
    protected String name;
    protected double baseSalary;

    public Staff() {}

    public Staff(String id, String name, double baseSalary) {
        this.id = id;
        this.name = name;
        this.baseSalary = baseSalary;
    }

    public abstract double calculateTotalSalary();

    public void display() {
        System.out.println("ID: " + id + " | Name: " + name + " | Base Salary: " + baseSalary);
    }

    public String getId() {
        return id;
    }
}

class Lecturer extends Staff implements ICapability {
    private int teachingHours;

    public Lecturer(String id, String name, double baseSalary, int teachingHours) {
        super(id, name, baseSalary);
        this.teachingHours = teachingHours;
    }

    @Override
    public double calculateTotalSalary() {
        return baseSalary + teachingHours * 200000;
    }

    @Override
    public void checkPerformance() {
        System.out.println("Lecturer " + name + " được đánh giá qua giờ dạy");
    }

    @Override
    public void display() {
        super.display();
        System.out.println("Role: Lecturer | Teaching Hours: " + teachingHours);
    }

    public void setTeachingHours(int teachingHours) {
        this.teachingHours = teachingHours;
    }
}

class AdminStaff extends Staff implements ICapability {
    private double bonus;

    public AdminStaff(String id, String name, double baseSalary, double bonus) {
        super(id, name, baseSalary);
        this.bonus = bonus;
    }

    @Override
    public double calculateTotalSalary() {
        return baseSalary + bonus;
    }

    @Override
    public void checkPerformance() {
        System.out.println("Admin " + name + " được đánh giá qua KPI");
    }

    @Override
    public void display() {
        super.display();
        System.out.println("Role: Admin | Bonus: " + bonus);
    }

    public void setBonus(double bonus) {
        this.bonus = bonus;
    }
}

import java.util.*;

public class Main {
    static Scanner sc = new Scanner(System.in);
    static ArrayList<Staff> staffList = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm nhân viên");
            System.out.println("2. Hiển thị danh sách");
            System.out.println("3. Cập nhật");
            System.out.println("4. Xóa");
            System.out.println("0. Thoát");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1 -> addStaff();
                case 2 -> displayStaff();
                case 3 -> updateStaff();
                case 4 -> deleteStaff();
                case 0 -> System.exit(0);
            }
        }
    } 
    static void addStaff() {
        System.out.println("1. Lecturer");
        System.out.println("2. AdminStaff");

        int type = Integer.parseInt(sc.nextLine());

        System.out.print("ID: ");
        String id = sc.nextLine();

        System.out.print("Name: ");
        String name = sc.nextLine();

        System.out.print("Base Salary: ");
        double salary = Double.parseDouble(sc.nextLine());

        if (type == 1) {
            System.out.print("Teaching Hours: ");
            int hours = Integer.parseInt(sc.nextLine());
            staffList.add(new Lecturer(id, name, salary, hours));
        } else {
            System.out.print("Bonus: ");
            double bonus = Double.parseDouble(sc.nextLine());
            staffList.add(new AdminStaff(id, name, salary, bonus));
        }
    }
    static void displayStaff() {
        for (Staff s : staffList) {
            s.display();
            System.out.println("Total Salary: " + s.calculateTotalSalary());

            if (s instanceof ICapability) {
                ((ICapability) s).checkPerformance();
            }

            System.out.println("-------------------");
        }
    }

    static void updateStaff() {
        System.out.print("Nhập ID cần sửa: ");
        String id = sc.nextLine();

        for (Staff s : staffList) {
            if (s.getId().equals(id)) {
                System.out.print("Tên mới: ");
                s.name = sc.nextLine();

                if (s instanceof Lecturer) {
                    System.out.print("Giờ dạy mới: ");
                    ((Lecturer) s).setTeachingHours(Integer.parseInt(sc.nextLine()));
                } else if (s instanceof AdminStaff) {
                    System.out.print("Bonus mới: ");
                    ((AdminStaff) s).setBonus(Double.parseDouble(sc.nextLine()));
                }
                return;
            }
        }
        System.out.println("Không tìm thấy!");
    }
    static void deleteStaff() {
        System.out.print("Nhập ID cần xóa: ");
        String id = sc.nextLine();

        staffList.removeIf(s -> s.getId().equals(id));
    }
}