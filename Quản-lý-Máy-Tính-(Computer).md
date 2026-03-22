class Computer {

    // 1. Chỉ giá gốc
    double calculatePrice(double basePrice) {
        System.out.println("Using base price only");
        return basePrice;
    }

    // 2. Giá gốc + thuế
    double calculatePrice(double basePrice, double tax) {
        System.out.println("Using base price + tax");
        return basePrice + (basePrice * tax);
    }

    // 3. Giá gốc + thuế + giảm giá
    double calculatePrice(double basePrice, double tax, double discount) {
        System.out.println("Using base price + tax - discount");
        return basePrice + (basePrice * tax) - discount;
    }
}

public class Main {
    public static void main(String[] args) {
        Computer c = new Computer();

        double price1 = c.calculatePrice(1000);
        System.out.println("Final Price 1: " + price1);

        double price2 = c.calculatePrice(1000, 0.1);
        System.out.println("Final Price 2: " + price2);

        double price3 = c.calculatePrice(1000, 0.1, 50);
        System.out.println("Final Price 3: " + price3);
    }
}