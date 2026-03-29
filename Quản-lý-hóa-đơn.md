interface Manage<T> {
    void add(T item);
    void update(int index, T item);
    void delete(int index);
    void display();
}

class Invoice {
    private String id;
    private double amount;

    public Invoice(String id, double amount) {
        this.id = id;
        this.amount = amount;
    }

    public String getId() {
        return id;
    }

    public double getAmount() {
        return amount;
    }

    public void setId(String id) {
        this.id = id;
    }

    public void setAmount(double amount) {
        this.amount = amount;
    }

    @Override
    public String toString() {
        return "Invoice ID: " + id + ", Amount: " + amount;
    }
}

import java.util.ArrayList;

class InvoiceManager implements Manage<Invoice> {
    private ArrayList<Invoice> list = new ArrayList<>();

    @Override
    public void add(Invoice item) {
        list.add(item);
        System.out.println("✅ Thêm hóa đơn thành công!");
    }

    @Override
    public void update(int index, Invoice item) {
        if (index >= 0 && index < list.size()) {
            list.set(index, item);
            System.out.println("✅ Cập nhật hóa đơn thành công!");
        } else {
            System.out.println("❌ Index không hợp lệ!");
        }
    }

    @Override
    public void delete(int index) {
        if (index >= 0 && index < list.size()) {
            list.remove(index);
            System.out.println("✅ Xóa hóa đơn thành công!");
        } else {
            System.out.println("❌ Index không hợp lệ!");
        }
    }

    @Override
    public void display() {
        if (list.isEmpty()) {
            System.out.println("Danh sách hóa đơn rỗng!");
            return;
        }

        System.out.println("📋 Danh sách hóa đơn:");
        for (int i = 0; i < list.size(); i++) {
            System.out.println(i + ". " + list.get(i));
        }
    }
}

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        InvoiceManager manager = new InvoiceManager();

        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm hóa đơn");
            System.out.println("2. Sửa hóa đơn");
            System.out.println("3. Xóa hóa đơn");
            System.out.println("4. Hiển thị danh sách");
            System.out.println("0. Thoát");
            System.out.print("Chọn: ");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1:
                    System.out.print("Nhập mã hóa đơn: ");
                    String id = sc.nextLine();
                    System.out.print("Nhập số tiền: ");
                    double amount = Double.parseDouble(sc.nextLine());
                    manager.add(new Invoice(id, amount));
                    break;

                case 2:
                    System.out.print("Nhập index cần sửa: ");
                    int updateIndex = Integer.parseInt(sc.nextLine());
                    System.out.print("Nhập mã mới: ");
                    String newId = sc.nextLine();
                    System.out.print("Nhập số tiền mới: ");
                    double newAmount = Double.parseDouble(sc.nextLine());
                    manager.update(updateIndex, new Invoice(newId, newAmount));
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