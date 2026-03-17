class Rectangle {
    private double width;
    private double height;

    // Constructor
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    // Tính diện tích
    public double getArea() {
        return width * height;
    }

    // Tính chu vi
    public double getPerimeter() {
        return (width + height) * 2;
    }

    // In thông tin
    public void printInfo() {
        System.out.println("Width: " + width);
        System.out.println("Height: " + height);
        System.out.println("Area: " + getArea());
        System.out.println("Perimeter: " + getPerimeter());
    }
}

public class Main {
    public static void main(String[] args) {

        // Tạo đối tượng
        Rectangle r = new Rectangle(5, 3);

        // Gọi phương thức
        double area = r.getArea();
        double perimeter = r.getPerimeter();

        // In kết quả
        System.out.println("Diện tích: " + area);
        System.out.println("Chu vi: " + perimeter);

        // Hoặc dùng phương thức in sẵn
        System.out.println("\n--- Thông tin hình chữ nhật ---");
        r.printInfo();
    }
}