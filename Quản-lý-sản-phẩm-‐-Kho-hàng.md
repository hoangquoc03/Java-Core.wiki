import java.util.Scanner;

class Product {
    private int id;
    private String name;
    private double price;

    // static: tự tăng ID
    private static int AUTO_ID = 1;

    // final: mã kho cố định
    public final String WAREHOUSE_CODE = "KHO-01";

    // Constructor không tham số
    public Product() {
        this.id = AUTO_ID++;
    }

    // Constructor có tham số
    public Product(String name, double price) {
        this.id = AUTO_ID++;
        this.name = name;
        this.price = price;
    }

    // Nhập dữ liệu
    public void input(Scanner sc) {
        System.out.print("Nhập tên sản phẩm: ");
        name = sc.nextLine();

        System.out.print("Nhập giá: ");
        price = sc.nextDouble();
        sc.nextLine();
    }

    // In thông tin
    public void print() {
        System.out.println("ID: " + id +
                ", Name: " + name +
                ", Price: " + price +
                ", Warehouse: " + WAREHOUSE_CODE);
    }

    // Getter
    public double getPrice() {
        return price;
    }
}

import java.util.ArrayList;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        ArrayList<Product> list = new ArrayList<>();

        int choice;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm sản phẩm");
            System.out.println("2. Hiển thị danh sách");
            System.out.println("3. Tìm sản phẩm theo khoảng giá");
            System.out.println("4. Thống kê số sản phẩm");
            System.out.println("0. Thoát");
            System.out.print("Chọn: ");
            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {

                case 1:
                    Product p = new Product();
                    p.input(sc);
                    list.add(p);
                    break;

                case 2:
                    System.out.println("\n--- Danh sách sản phẩm ---");
                    for (Product item : list) {
                        item.print();
                    }
                    break;

                case 3:
                    System.out.print("Nhập giá min: ");
                    double min = sc.nextDouble();
                    System.out.print("Nhập giá max: ");
                    double max = sc.nextDouble();

                    System.out.println("\n--- Sản phẩm trong khoảng giá ---");
                    boolean found = false;

                    for (Product item : list) {
                        if (item.getPrice() >= min && item.getPrice() <= max) {
                            item.print();
                            found = true;
                        }
                    }

                    if (!found) {
                        System.out.println("Không tìm thấy sản phẩm phù hợp!");
                    }
                    break;

                case 4:
                    System.out.println("Tổng số sản phẩm: " + list.size());
                    break;

                case 0:
                    System.out.println("Thoát!");
                    break;

                default:
                    System.out.println("Lựa chọn không hợp lệ!");
            }

        } while (choice != 0);

        sc.close();
    }
}