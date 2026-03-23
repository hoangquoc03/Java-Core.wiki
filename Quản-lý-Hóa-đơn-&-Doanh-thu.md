enum ProductStatus {
    AVAILABLE, OUT_OF_STOCK, STOP_SELLING
}
class Product {
    private String productId;
    private String productName;
    private double price;
    private ProductStatus status;

    public Product() {}

    public Product(String productId, String productName, double price, ProductStatus status) {
        this.productId = productId;
        this.productName = productName;
        this.price = price;
        this.status = status;
    }

    public void inputData(Scanner sc, Product[] arr, int index) {
        while (true) {
            System.out.print("Nhập mã SP (Cxxx/Sxxx/Axxx): ");
            String id = sc.nextLine();
            if (id.matches("[CSA]\\d{3}")) {
                this.productId = id;
                break;
            }
        }

        while (true) {
            System.out.print("Nhập tên SP (10-50): ");
            String name = sc.nextLine();
            boolean exists = false;
            for (int i = 0; i < index; i++) {
                if (arr[i].productName.equals(name)) {
                    exists = true;
                    break;
                }
            }
            if (!exists && name.length() >= 10 && name.length() <= 50) {
                this.productName = name;
                break;
            }
        }

        while (true) {
            System.out.print("Nhập giá > 0: ");
            double p = Double.parseDouble(sc.nextLine());
            if (p > 0) {
                this.price = p;
                break;
            }
        }

        System.out.print("Trạng thái (0-AVAILABLE,1-OUT,2-STOP): ");
        this.status = ProductStatus.values()[Integer.parseInt(sc.nextLine())];
    }

    public void displayData() {
        System.out.println(productId + " | " + productName + " | " + price + " | " + status);
    }

    public double getPrice() {
        return price;
    }

    public ProductStatus getStatus() {
        return status;
    }
}
class Product {
    private String productId;
    private String productName;
    private double price;
    private ProductStatus status;

    public Product() {}

    public Product(String productId, String productName, double price, ProductStatus status) {
        this.productId = productId;
        this.productName = productName;
        this.price = price;
        this.status = status;
    }

    public void inputData(Scanner sc, Product[] arr, int index) {
        while (true) {
            System.out.print("Nhập mã SP (Cxxx/Sxxx/Axxx): ");
            String id = sc.nextLine();
            if (id.matches("[CSA]\\d{3}")) {
                this.productId = id;
                break;
            }
        }

        while (true) {
            System.out.print("Nhập tên SP (10-50): ");
            String name = sc.nextLine();
            boolean exists = false;
            for (int i = 0; i < index; i++) {
                if (arr[i].productName.equals(name)) {
                    exists = true;
                    break;
                }
            }
            if (!exists && name.length() >= 10 && name.length() <= 50) {
                this.productName = name;
                break;
            }
        }

        while (true) {
            System.out.print("Nhập giá > 0: ");
            double p = Double.parseDouble(sc.nextLine());
            if (p > 0) {
                this.price = p;
                break;
            }
        }

        System.out.print("Trạng thái (0-AVAILABLE,1-OUT,2-STOP): ");
        this.status = ProductStatus.values()[Integer.parseInt(sc.nextLine())];
    }

    public void displayData() {
        System.out.println(productId + " | " + productName + " | " + price + " | " + status);
    }

    public double getPrice() {
        return price;
    }

    public ProductStatus getStatus() {
        return status;
    }
}
public class InvoiceManagement {
    static Scanner sc = new Scanner(System.in);
    static Product[] products = new Product[100];
    static Invoice[] invoices = new Invoice[100];
    static int prodCount = 0, invCount = 0;

    public static void main(String[] args) {
        while (true) {
            System.out.println("1. Quản lý sản phẩm");
            System.out.println("2. Quản lý hóa đơn");
            System.out.println("3. Báo cáo doanh thu");
            System.out.println("0. Thoát");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1 -> productMenu();
                case 2 -> invoiceMenu();
                case 3 -> reportMenu();
                case 0 -> System.exit(0);
            }
        }
    }

    static void productMenu() {
        System.out.println("1. Thêm SP");
        System.out.println("2. Hiển thị");

        int c = Integer.parseInt(sc.nextLine());

        if (c == 1) {
            Product p = new Product();
            p.inputData(sc, products, prodCount);
            products[prodCount++] = p;
        } else {
            for (int i = 0; i < prodCount; i++) {
                products[i].displayData();
            }
        }
    } 
    static void invoiceMenu() {
        System.out.println("1. Tạo hóa đơn");
        System.out.println("2. Hiển thị");

        int c = Integer.parseInt(sc.nextLine());

        if (c == 1) {
            Invoice inv = new Invoice();
            inv.inputData(sc, products, prodCount);
            invoices[invCount++] = inv;
        } else {
            for (int i = 0; i < invCount; i++) {
                invoices[i].displayData();
            }
        }
    }