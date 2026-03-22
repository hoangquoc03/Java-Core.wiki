import java.util.*;

// ===== LỚP CHA =====
class Vehicle {
    String brand;
    int year;

    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }

    public void showInfo() {
        System.out.println("Brand: " + brand + ", Year: " + year);
    }

    public void startEngine() {
        System.out.println("Vehicle engine started");
    }

    // Overloading
    public void move() {
        System.out.println("Vehicle is moving.");
    }

    public void move(int speed) {
        System.out.println("Vehicle is moving at " + speed + " km/h.");
    }
}

// ===== LỚP TRUNG GIAN =====
class MotorVehicle extends Vehicle {
    String fuelType;

    public MotorVehicle(String brand, int year, String fuelType) {
        super(brand, year); // super
        this.fuelType = fuelType;
    }

    @Override
    public void showInfo() {
        super.showInfo();
        System.out.println("Fuel Type: " + fuelType);
    }
}

// ===== CAR =====
class Car extends MotorVehicle {
    public Car(String brand, int year, String fuelType) {
        super(brand, year, fuelType);
    }

    @Override
    public void startEngine() {
        System.out.println("Car engine starts with key");
    }

    public void openTrunk() {
        System.out.println("Car trunk opened");
    }
}

// ===== MOTORCYCLE =====
class Motorcycle extends MotorVehicle {
    public Motorcycle(String brand, int year, String fuelType) {
        super(brand, year, fuelType);
    }

    @Override
    public void startEngine() {
        System.out.println("Motorcycle starts with kick");
    }

    public void doWheelie() {
        System.out.println("Motorcycle is doing a wheelie!");
    }
}

// ===== TRUCK =====
class Truck extends MotorVehicle {
    public Truck(String brand, int year, String fuelType) {
        super(brand, year, fuelType);
    }

    @Override
    public void startEngine() {
        System.out.println("Truck engine roars loudly");
    }

    public void loadCargo() {
        System.out.println("Truck is loading cargo");
    }
}

// ===== MAIN APP =====
public class VehicleApp {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Car car = new Car("Toyota", 2022, "Petrol");
        Motorcycle bike = new Motorcycle("Yamaha", 2021, "Petrol");
        Truck truck = new Truck("Volvo", 2020, "Diesel");

        List<Vehicle> list = Arrays.asList(car, bike, truck);

        int choice;

        do {
            System.out.println("\n===== VEHICLE MENU =====");
            System.out.println("1. Show Info");
            System.out.println("2. Start Engine (Overriding)");
            System.out.println("3. Move (Overloading)");
            System.out.println("4. Special Actions");
            System.out.println("5. Test super (showInfo)");
            System.out.println("6. Runtime Polymorphism (List)");
            System.out.println("0. Exit");
            System.out.print("Choose: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    for (Vehicle v : list) v.showInfo();
                    break;

                case 2:
                    for (Vehicle v : list) v.startEngine();
                    break;

                case 3:
                    car.move();
                    car.move(60);
                    break;

                case 4:
                    car.openTrunk();
                    bike.doWheelie();
                    truck.loadCargo();
                    break;

                case 5:
                    car.showInfo();
                    break;

                case 6:
                    for (Vehicle v : list) {
                        v.startEngine(); // runtime polymorphism
                    }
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