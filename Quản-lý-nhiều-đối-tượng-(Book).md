class Book {
    private String title;
    private String author;
    private double price;

    // Constructor
    public Book(String title, String author, double price) {
        this.title = title;
        this.author = author;
        this.price = price;
    }

    // In thông tin
    public void printInfo() {
        System.out.println("Title: " + title +
                ", Author: " + author +
                ", Price: " + price);
    }
}

public class Main {
    public static void main(String[] args) {

        // Tạo 3 object
        Book b1 = new Book("Java Basics", "Nguyen Van A", 100);
        Book b2 = new Book("OOP Java", "Tran Thi B", 150);
        Book b3 = new Book("Data Structures", "Le Van C", 200);

        // Tạo mảng
        Book[] list = {b1, b2, b3};

        // Duyệt và in
        System.out.println("--- Danh sách sách ---");
        for (Book b : list) {
            b.printInfo();
        }
    }
}