class Car {
    int currentSpeed = 0;

    // 1. Tăng tốc mặc định
    void accelerate() {
        currentSpeed += 10;
        System.out.println("Car accelerates by default: +10 km/h");
    }

    // 2. Tăng tốc theo giá trị truyền vào
    void accelerate(int speed) {
        currentSpeed += speed;
        System.out.println("Car accelerates by " + speed + " km/h");
    }

    // 3. Tăng tốc theo tốc độ và thời gian
    void accelerate(int speed, int seconds) {
        int increase = speed * seconds;
        currentSpeed += increase;
        System.out.println("Car accelerates " + increase + " km/h (speed x time)");
    }

    // In trạng thái hiện tại
    void printStatus() {
        System.out.println("Current speed: " + currentSpeed + " km/h");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();

        car.accelerate();
        car.printStatus();

        car.accelerate(20);
        car.printStatus();

        car.accelerate(5, 3);
        car.printStatus();
    }
}