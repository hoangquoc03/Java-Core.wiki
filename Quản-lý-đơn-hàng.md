interface Manage<T> {
    void add(T item);
    void update(int index, T item);
    void delete(int index);
    void display();
}
class Order {
    private String id;
    private String customerName;

    public Order(String id, String customerName) {
        this.id = id;
        this.customerName = customerName;
    }

    public String getId() {
        return id;
    }

    public String getCustomerName() {
        return customerName;
    }

    public void setId(String id) {
        this.id = id;
    }

    public void setCustomerName(String customerName) {
        this.customerName = customerName;
    }

    @Override
    public String toString() {
        return "Order ID: " + id + ", Customer: " + customerName;
    }
}
import java.util.ArrayList;

class OrderManager implements Manage<Order> {
    private ArrayList<Order> list = new ArrayList<>();

    @Override
    public void add(Order item) {
        list.add(item);
        System.out.println("✅ Thêm đơn hàng thành công!");
    }

    @Override
    public void update(int index, Order item) {
        if (index >= 0 && index < list.size()) {
            list.set(index, item);
            System.out.println("✅ Cập nhật đơn hàng thành công!");
        } else {
            System.out.println("❌ Index không hợp lệ!");
        }
    }

    @Override
    public void delete(int index) {
        if (index >= 0 && index < list.size()) {
            list.remove(index);
            System.out.println("✅ Xóa đơn hàng thành công!");
        } else {
            System.out.println("❌ Index không hợp lệ!");
        }
    }

    @Override
    public void display() {
        if (list.isEmpty()) {
            System.out.println("Danh sách đơn hàng rỗng!");
            return;
        }

        System.out.println("📋 Danh sách đơn hàng:");
        for (int i = 0; i < list.size(); i++) {
            System.out.println(i + ". " + list.get(i));
        }
    }
}
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        OrderManager manager = new OrderManager();

        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Thêm đơn hàng");
            System.out.println("2. Sửa đơn hàng");
            System.out.println("3. Xóa đơn hàng");
            System.out.println("4. Hiển thị danh sách");
            System.out.println("0. Thoát");
            System.out.print("Chọn: ");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1:
                    System.out.print("Nhập mã đơn hàng: ");
                    String id = sc.nextLine();
                    System.out.print("Nhập tên khách hàng: ");
                    String name = sc.nextLine();
                    manager.add(new Order(id, name));
                    break;

                case 2:
                    System.out.print("Nhập index cần sửa: ");
                    int updateIndex = Integer.parseInt(sc.nextLine());
                    System.out.print("Nhập mã mới: ");
                    String newId = sc.nextLine();
                    System.out.print("Nhập tên khách hàng mới: ");
                    String newName = sc.nextLine();
                    manager.update(updateIndex, new Order(newId, newName));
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
