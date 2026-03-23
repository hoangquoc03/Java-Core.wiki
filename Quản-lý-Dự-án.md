enum Role {
    DEV, TESTER, PM, BA
}

enum Status {
    PLANNING, RUNNING, FINISHED
}

class Employee {
    private String employeeId;
    private String employeeName;
    private Role role;
    private double salary;

    public Employee() {}

    public Employee(String employeeId, String employeeName, Role role, double salary) {
        this.employeeId = employeeId;
        this.employeeName = employeeName;
        this.role = role;
        this.salary = salary;
    }

    // Getter/Setter (có thể generate)

    public void inputData(Scanner sc, Employee[] arrEmp, int index) {
        while (true) {
            System.out.print("Nhập ID (E0001): ");
            String id = sc.nextLine();
            if (id.matches("E\\d{4}")) {
                this.employeeId = id;
                break;
            }
        }

        while (true) {
            System.out.print("Nhập tên (6-30 ký tự): ");
            String name = sc.nextLine();
            if (name.length() >= 6 && name.length() <= 30) {
                this.employeeName = name;
                break;
            }
        }

        System.out.print("Chọn role (0-DEV,1-TESTER,2-PM,3-BA): ");
        this.role = Role.values()[Integer.parseInt(sc.nextLine())];

        while (true) {
            System.out.print("Nhập lương > 0: ");
            double sal = Double.parseDouble(sc.nextLine());
            if (sal > 0) {
                this.salary = sal;
                break;
            }
        }
    }

    public void displayData() {
        System.out.println(employeeId + " | " + employeeName + " | " + role + " | " + salary);
    }
}
class Project {
    private String projectId;
    private String projectName;
    private LocalDate startDate;
    private LocalDate endDate;
    private Employee[] employees;
    private Status status;

    public Project() {}

    public Project(String projectId, String projectName, LocalDate startDate,
                   LocalDate endDate, Employee[] employees, Status status) {
        this.projectId = projectId;
        this.projectName = projectName;
        this.startDate = startDate;
        this.endDate = endDate;
        this.employees = employees;
        this.status = status;
    }

    public void inputData(Scanner sc, Project[] arrProject, int index,
                          Employee[] arrEmp, int empIndex) {

        while (true) {
            System.out.print("Nhập mã dự án (P0001): ");
            String id = sc.nextLine();
            if (id.matches("P\\d{4}")) {
                this.projectId = id;
                break;
            }
        }

        System.out.print("Nhập tên dự án: ");
        this.projectName = sc.nextLine();

        System.out.print("Nhập start date (yyyy-mm-dd): ");
        this.startDate = LocalDate.parse(sc.nextLine());

        while (true) {
            System.out.print("Nhập end date: ");
            LocalDate end = LocalDate.parse(sc.nextLine());
            if (!end.isBefore(startDate)) {
                this.endDate = end;
                break;
            }
        }

        // Gán nhân viên
        System.out.print("Số nhân viên tham gia: ");
        int n = Integer.parseInt(sc.nextLine());
        employees = new Employee[n];

        for (int i = 0; i < n; i++) {
            System.out.print("Chọn index nhân viên: ");
            int empIdx = Integer.parseInt(sc.nextLine());
            employees[i] = arrEmp[empIdx];
        }

        System.out.print("Trạng thái (0-PLANNING,1-RUNNING,2-FINISHED): ");
        this.status = Status.values()[Integer.parseInt(sc.nextLine())];
    }

    public void displayData() {
        System.out.println("Project: " + projectId + " | " + projectName);
        System.out.println("Start: " + startDate + " - End: " + endDate);
        System.out.println("Status: " + status);
        System.out.println("Danh sách nhân viên:");
        for (Employee e : employees) {
            e.displayData();
        }
    }

    public Status getStatus() {
        return status;
    }

    public String getProjectName() {
        return projectName;
    }
}
public class ProjectManagement {
    static Scanner sc = new Scanner(System.in);
    static Employee[] employees = new Employee[100];
    static Project[] projects = new Project[100];
    static int empCount = 0;
    static int proCount = 0;

    public static void main(String[] args) {
        while (true) {
            System.out.println("1. Quản lý nhân viên");
            System.out.println("2. Quản lý dự án");
            System.out.println("0. Thoát");
            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1 -> employeeMenu();
                case 2 -> projectMenu();
                case 0 -> System.exit(0);
            }
        }
    }
    static void employeeMenu() {
        while (true) {
            System.out.println("1. Thêm nhân viên");
            System.out.println("2. Hiển thị");
            System.out.println("3. Tìm kiếm theo tên");
            System.out.println("4. Sắp xếp theo lương");
            System.out.println("0. Quay lại");

            int choice = Integer.parseInt(sc.nextLine());

            switch (choice) {
                case 1 -> {
                    Employee e = new Employee();
                    e.inputData(sc, employees, empCount);
                    employees[empCount++] = e;
                }
                case 2 -> {
                    for (int i = 0; i < empCount; i++) {
                        employees[i].displayData();
                    }
                }
                case 3 -> {
                    System.out.print("Nhập tên cần tìm: ");
                    String name = sc.nextLine();
                    for (int i = 0; i < empCount; i++) {
                        if (employees[i].getEmployeeName().contains(name)) {
                            employees[i].displayData();
                        }
                    }
                }
                case 4 -> {
                    Arrays.sort(employees, 0, empCount,
                            Comparator.comparingDouble(Employee::getSalary));
                }
                case 0 -> { return; }
            }
        }
    }