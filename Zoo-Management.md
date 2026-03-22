import java.util.Scanner;

// ===== LỚP CHA =====
class Animal {
    String name;
    int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void showInfo() {
        System.out.println("Name: " + name + ", Age: " + age);
    }

    public void makeSound() {
        System.out.println("Some animal sound");
    }

    // Overloading
    public void eat() {
        System.out.println(name + " is eating");
    }

    public void eat(String food) {
        System.out.println(name + " is eating " + food);
    }
}

// ===== LỚP TRUNG GIAN =====
class Mammal extends Animal {
    boolean hasFur;

    public Mammal(String name, int age, boolean hasFur) {
        super(name, age); // dùng super
        this.hasFur = hasFur;
    }

    @Override
    public void showInfo() {
        super.showInfo();
        System.out.println("Has Fur: " + hasFur);
    }
}

// ===== DOG =====
class Dog extends Mammal {
    public Dog(String name, int age, boolean hasFur) {
        super(name, age, hasFur);
    }

    @Override
    public void makeSound() {
        System.out.println("Woof Woof");
    }

    public void fetchBall() {
        System.out.println(name + " is fetching the ball");
    }
}

// ===== CAT =====
class Cat extends Mammal {
    public Cat(String name, int age, boolean hasFur) {
        super(name, age, hasFur);
    }

    @Override
    public void makeSound() {
        System.out.println("Meow Meow");
    }

    public void climbTree() {
        System.out.println(name + " is climbing a tree");
    }
}

// ===== ELEPHANT =====
class Elephant extends Mammal {
    public Elephant(String name, int age, boolean hasFur) {
        super(name, age, hasFur);
    }

    @Override
    public void makeSound() {
        System.out.println("Trumpet");
    }

    public void sprayWater() {
        System.out.println(name + " is spraying water");
    }
}

// ===== MAIN APP =====
public class ZooApp {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Dog dog = new Dog("Buddy", 3, true);
        Cat cat = new Cat("Kitty", 2, true);
        Elephant elephant = new Elephant("Dumbo", 10, false);

        int choice;

        do {
            System.out.println("\n===== ZOO MENU =====");
            System.out.println("1. Show Animal Info");
            System.out.println("2. Make Sound (Runtime Polymorphism)");
            System.out.println("3. Eat (Overloading)");
            System.out.println("4. Special Actions");
            System.out.println("5. Test super (showInfo Mammal)");
            System.out.println("0. Exit");
            System.out.print("Choose: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    dog.showInfo();
                    cat.showInfo();
                    elephant.showInfo();
                    break;

                case 2:
                    Animal a;

                    a = dog;
                    a.makeSound();

                    a = cat;
                    a.makeSound();

                    a = elephant;
                    a.makeSound();
                    break;

                case 3:
                    dog.eat();
                    dog.eat("meat");
                    break;

                case 4:
                    dog.fetchBall();
                    cat.climbTree();
                    elephant.sprayWater();
                    break;

                case 5:
                    dog.showInfo();
                    break;

                case 0:
                    System.out.println("Exit program");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 0);
    }
}