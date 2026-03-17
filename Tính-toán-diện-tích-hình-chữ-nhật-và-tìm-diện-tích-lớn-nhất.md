class Rectangle {
    private double width;
    private double height;

    // Constructor
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    // Getter
    public double getWidth() {
        return width;
    }

    public double getHeight() {
        return height;
    }

    // Tính diện tích
    public double getArea() {
        return width * height;
    }

    // Tính chu vi
    public double getPerimeter() {
        return 2 * (width + height);
    }

    // toString
    @Override
    public String toString() {
        return "Rectangle(width=" + width +
               ", height=" + height +
               ", area=" + getArea() +
               ", perimeter=" + getPerimeter() + ")";
    }
}  

public class Main {
    public static void main(String[] args) {

        // Tạo 3 đối tượng
        Rectangle r1 = new Rectangle(3, 4);
        Rectangle r2 = new Rectangle(5, 2);
        Rectangle r3 = new Rectangle(4.5, 3.5);

        // In thông tin
        System.out.println(r1);
        System.out.println(r2);
        System.out.println(r3);

        // Tìm diện tích lớn nhất
        Rectangle maxRect = r1;

        if (r2.getArea() > maxRect.getArea()) {
            maxRect = r2;
        }

        if (r3.getArea() > maxRect.getArea()) {
            maxRect = r3;
        }

        // Kiểm tra có nhiều hình bằng nhau không
        boolean multipleMax =
            (r1.getArea() == maxRect.getArea() && r2.getArea() == maxRect.getArea()) ||
            (r1.getArea() == maxRect.getArea() && r3.getArea() == maxRect.getArea()) ||
            (r2.getArea() == maxRect.getArea() && r3.getArea() == maxRect.getArea());

        System.out.println("\n--- KẾT QUẢ ---");

        if (multipleMax) {
            System.out.println("Có nhiều hình có diện tích lớn nhất = " + maxRect.getArea());
        } else {
            System.out.println("Hình có diện tích lớn nhất:");
            System.out.println(maxRect);
        }
    }
}