abstract class Shape {
    String name;

    Shape(String name) {
        this.name = name;
    }

    // phương thức trừu tượng
    abstract double getArea();
    abstract double getPerimeter();

    // phương thức thường
    void displayInfo() {
        System.out.println("Hình: " + name);
    }
}
interface Drawable {
    void draw();
}

class Rectangle extends Shape implements Drawable {
    double width, height;

    Rectangle(double width, double height) {
        super("Hình chữ nhật");
        this.width = width;
        this.height = height;
    }

    double getArea() {
        return width * height;
    }

    double getPerimeter() {
        return 2 * (width + height);
    }

    public void draw() {
        System.out.println("Đã vẽ hình chữ nhật");
    }
}
class Circle extends Shape implements Drawable {
    double radius;

    Circle(double radius) {
        super("Hình tròn");
        this.radius = radius;
    }

    double getArea() {
        return Math.PI * radius * radius;
    }

    double getPerimeter() {
        return 2 * Math.PI * radius;
    }

    public void draw() {
        System.out.println("Đã vẽ hình tròn");
    }
}

public class Main {
    public static void main(String[] args) {

        Shape[] shapes = new Shape[2];
        shapes[0] = new Rectangle(4, 5);
        shapes[1] = new Circle(3);

        for (Shape s : shapes) {
            s.displayInfo();
            System.out.println("Diện tích: " + s.getArea());
            System.out.println("Chu vi: " + s.getPerimeter());

            // ép kiểu sang Drawable để gọi draw()
            ((Drawable) s).draw();

            System.out.println("-------------------");
        }
    }
}