import java.util.*;

// ===== Product =====
class Product {
    private String id;
    private String name;
    private double price;

    public Product(String id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public double getPrice() { return price; }

    @Override
    public String toString() {
        return id + " - " + name + " - " + price + " VND";
    }
}

// ===== CartItem =====
class CartItem {
    private Product product;
    private int quantity;

    public CartItem(Product product, int quantity) {
        this.product = product;
        this.quantity = quantity;
    }

    public Product getProduct() { return product; }
    public int getQuantity() { return quantity; }

    public void setQuantity(int quantity) {
        this.quantity = quantity;
    }

    public double getTotal() {
        return product.getPrice() * quantity;
    }
}

// ===== Custom Exception =====
class ProductNotFoundException extends Exception {
    public ProductNotFoundException(String message) {
        super(message);
    }
}

// ===== ShoppingCart =====
class ShoppingCart {
    private List<CartItem> cart = new ArrayList<>();

    // Thêm vào giỏ
    public void addToCart(Product product, int quantity) {
        for (CartItem item : cart) {
            if (item.getProduct().getId().equals(product.getId())) {
                item.setQuantity(item.getQuantity() + quantity);
                return;
            }
        }
        cart.add(new CartItem(product, quantity));
    }

    // Xóa khỏi giỏ
    public void removeFromCart(String productId) throws ProductNotFoundException {
        for (CartItem item : cart) {
            if (item.getProduct().getId().equals(productId)) {
                cart.remove(item);
                return;
            }
        }
        throw new ProductNotFoundException("Không tìm thấy sản phẩm trong giỏ hàng!");
    }

    // Hiển thị giỏ hàng
    public void displayCart() {
        if (cart.isEmpty()) {
            System.out.println("Giỏ hàng trống!");
            return;
        }

        System.out.println("===== GIỎ HÀNG =====");
        for (CartItem item : cart) {
            System.out.println(
                item.getProduct().getName() +
                " | SL: " + item.getQuantity() +
                " | Tổng: " + item.getTotal()
            );
        }
    }

    // Thanh toán
    public void checkout() {
        double total = 0;
        for (CartItem item : cart) {
            total += item.getTotal();
        }
        System.out.println("Tổng tiền cần thanh toán: " + total + " VND");
    }
}

// ===== MAIN =====
public class ShoppingApp {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Danh sách sản phẩm
        List<Product> products = new ArrayList<>();
        products.add(new Product("P01", "Áo", 100_000));
        products.add(new Product("P02", "Quần", 200_000));
        products.add(new Product("P03", "Giày", 500_000));

        ShoppingCart cart = new ShoppingCart();

        while (true) {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Xem sản phẩm");
            System.out.println("2. Thêm vào giỏ");
            System.out.println("3. Xóa khỏi giỏ");
            System.out.println("4. Xem giỏ hàng");
            System.out.println("5. Thanh toán");
            System.out.println("0. Thoát");

            System.out.print("Chọn: ");

            try {
                int choice = Integer.parseInt(sc.nextLine());

                switch (choice) {
                    case 1:
                        System.out.println("===== DANH SÁCH SẢN PHẨM =====");
                        for (Product p : products) {
                            System.out.println(p);
                        }
                        break;

                    case 2:
                        System.out.print("Nhập mã sản phẩm: ");
                        String id = sc.nextLine();

                        Product selected = null;
                        for (Product p : products) {
                            if (p.getId().equals(id)) {
                                selected = p;
                                break;
                            }
                        }

                        if (selected == null) {
                            System.out.println("❌ Không tìm thấy sản phẩm!");
                            break;
                        }

                        System.out.print("Nhập số lượng: ");
                        int qty = Integer.parseInt(sc.nextLine());

                        if (qty <= 0) {
                            throw new Exception("Số lượng không hợp lệ!");
                        }

                        cart.addToCart(selected, qty);
                        System.out.println("✅ Đã thêm vào giỏ!");
                        break;

                    case 3:
                        System.out.print("Nhập mã sản phẩm cần xóa: ");
                        String removeId = sc.nextLine();

                        cart.removeFromCart(removeId);
                        System.out.println("✅ Đã xóa!");
                        break;

                    case 4:
                        cart.displayCart();
                        break;

                    case 5:
                        cart.checkout();
                        break;

                    case 0:
                        System.out.println("Thoát chương trình!");
                        return;

                    default:
                        System.out.println("❌ Lựa chọn không hợp lệ!");
                }

            } catch (NumberFormatException e) {
                System.out.println("❌ Lỗi: Nhập không phải số!");
            } catch (ProductNotFoundException e) {
                System.out.println("❌ " + e.getMessage());
            } catch (Exception e) {
                System.out.println("❌ Lỗi: " + e.getMessage());
            }
        }
    }
}