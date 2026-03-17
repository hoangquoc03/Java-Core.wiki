class Book {
    String title;
    String author;
    double price;

    // Constructor
    Book(String title, String author, double price) {
        this.title = title;
        this.author = author;
        this.price = price;
    }
}

public class Main {
    public static void main(String[] args) {

        // Tạo đối tượng Book
        Book b = new Book("Java Basics", "Nguyen Van B", 99.5);

        // In thông tin
        System.out.println("Title: " + b.title);
        System.out.println("Author: " + b.author);
        System.out.println("Price: " + b.price);
    }
}