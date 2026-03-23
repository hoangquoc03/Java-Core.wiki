interface IPromotion {
    void applyDiscount(double percentage);
}
abstract class Drink {
    private String id;
    private String name;
    private double price;

    public Drink() {}

    public Drink(String id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }

    public abstract void prepare();

    public void display() {
        System.out.println("ID: " + id + " | " + name + " | Giá: " + price);
        prepare();
    }

    // Getter & Setter
    public String getId() { return id; }
    public String getName() { return name; }
    public double getPrice() { return price; }

    public void setPrice(double price) { this.price = price; }
}

class Coffee extends Drink implements IPromotion {

    public Coffee(String id, String name, double price) {
        super(id, name, price);
    }

    @Override
    public void prepare() {
        System.out.println("Pha bằng máy");
    }

    @Override
    public void applyDiscount(double percentage) {
        double newPrice = getPrice() * (1 - percentage / 100);
        setPrice(newPrice);
    }
}

class FruitTea extends Drink implements IPromotion {

    public FruitTea(String id, String name, double price) {
        super(id, name, price);
    }

    @Override
    public void prepare() {
        System.out.println("Lắc với đá và trái cây tươi");
    }

    @Override
    public void applyDiscount(double percentage) {
        double newPrice = getPrice() * (1 - percentage / 100);
        setPrice(newPrice);
    }
}

import java.util.*;

public class Main {
    static Scanner sc = new Scanner(System.in);
    static ArrayList<Drink> menu = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n===== COFFEE SHOP =====");
            System.out.println("1. Thêm món");
            System.out.println("2. Hiển thị menu");
            System.out.println("3. Áp dụng giảm giá");
            System.out.println("4. Xóa món");
            System.out.println("5. Thống kê giá trung bình");
            System.out.println("0. Thoát");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1 -> addDrink();
                case 2 -> showMenu();
                case 3 -> applyDiscount();
                case 4 -> deleteDrink();
                case 5 -> averagePrice();
                case 0 -> System.exit(0);
            }
        }
    }
    static void addDrink() {
        System.out.println("1. Coffee");
        System.out.println("2. Fruit Tea");

        int type = Integer.parseInt(sc.nextLine());

        System.out.print("ID: ");
        String id = sc.nextLine();

        System.out.print("Tên: ");
        String name = sc.nextLine();

        System.out.print("Giá: ");
        double price = Double.parseDouble(sc.nextLine());

        if (type == 1) {
            menu.add(new Coffee(id, name, price));
        } else {
            menu.add(new FruitTea(id, name, price));
        }
    }

    static void showMenu() {
        for (Drink d : menu) {
            d.display();
            System.out.println("-------------------");
        }
    }

    static void applyDiscount() {
        System.out.print("Nhập % giảm giá: ");
        double percent = Double.parseDouble(sc.nextLine());

        for (Drink d : menu) {
            if (d instanceof IPromotion) {
                ((IPromotion) d).applyDiscount(percent);
            }
        }
        System.out.println("Đã áp dụng giảm giá!");
    }

    static void deleteDrink() {
        System.out.print("Nhập ID cần xóa: ");
        String id = sc.nextLine();

        menu.removeIf(d -> d.getId().equals(id));
    }

    static void averagePrice() {
        if (menu.isEmpty()) {
            System.out.println("Menu rỗng!");
            return;
        }

        double sum = 0;
        for (Drink d : menu) {
            sum += d.getPrice();
        }

        System.out.println("Giá trung bình: " + (sum / menu.size()));
    }
}