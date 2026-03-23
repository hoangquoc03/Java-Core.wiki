abstract class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    // phương thức trừu tượng
    abstract double calculateSalary();

    // phương thức thường
    void showInfo() {
        System.out.println("ID: " + id + ", Tên: " + name);
    }
}

interface BonusEligible {
    double calculateBonus();
}

class FullTimeEmployee extends Employee implements BonusEligible {
    double baseSalary;

    FullTimeEmployee(int id, String name, double baseSalary) {
        super(id, name);
        this.baseSalary = baseSalary;
    }

    double calculateSalary() {
        return baseSalary;
    }

    public double calculateBonus() {
        return baseSalary * 0.1; // thưởng 10%
    }
}

class PartTimeEmployee extends Employee {
    double workingHour;
    double hourlyRate;

    PartTimeEmployee(int id, String name, double workingHour, double hourlyRate) {
        super(id, name);
        this.workingHour = workingHour;
        this.hourlyRate = hourlyRate;
    }

    double calculateSalary() {
        return workingHour * hourlyRate;
    }
}
