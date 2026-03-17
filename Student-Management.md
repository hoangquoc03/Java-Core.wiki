class Student {
    private int id;
    private String fullName;
    private int age;
    private double gpa;

    // static: đếm số sinh viên
    private static int count = 0;

    // hằng số
    public final double MIN_GPA = 0.0;
    public final double MAX_GPA = 4.0;

    // Constructor
    public Student(int id, String fullName, int age, double gpa) {
        this.id = id;
        this.fullName = fullName;
        this.age = age;

        // kiểm tra GPA hợp lệ
        if (gpa >= MIN_GPA && gpa <= MAX_GPA) {
            this.gpa = gpa;
        } else {
            this.gpa = MIN_GPA; // mặc định
        }

        count++; // tăng số lượng sinh viên
    }

    // In thông tin
    public void printInfo() {
        System.out.println("ID: " + id +
                ", Name: " + fullName +
                ", Age: " + age +
                ", GPA: " + gpa);
    }

    // Lấy số lượng sinh viên
    public static int getCount() {
        return count;
    }
}
public class Main {
    public static void main(String[] args) {

        // Tạo 3 object
        Student s1 = new Student(1, "Nguyen Van A", 20, 3.5);
        Student s2 = new Student(2, "Tran Thi B", 21, 3.8);
        Student s3 = new Student(3, "Le Van C", 19, 4.2); // sai → sẽ về 0.0

        // In thông tin
        System.out.println("--- Danh sách sinh viên ---");
        s1.printInfo();
        s2.printInfo();
        s3.printInfo();

        // In tổng số sinh viên
        System.out.println("\nTổng số sinh viên: " + Student.getCount());
    }
}