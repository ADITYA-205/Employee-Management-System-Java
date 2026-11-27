# EMPLOYEE MANAGEMENT SYSTEM USING JAVA

### 1. AIM

To develop a menu-driven Employee Management System using Java that performs basic employee record management operations such as adding, viewing, searching, updating, and deleting employee details using Object-Oriented Programming concepts.

### 2. OBJECTIVES

- To understand Java classes and objects.
- To implement constructors and methods.
- To use ArrayList for storing employee records.
- To perform CRUD (Create, Read, Update, Delete) operations.
- To improve programming and problem-solving skills.

### 3. SOFTWARE REQUIREMENTS

- Programming Language: Java
- Compiler: OnlineGDB / JDK
- IDE: VS Code / IntelliJ IDEA
- Operating System: Windows

### 4. PROCEDURE

1. Create an Employee class with attributes such as employee ID, name, department, and salary.
2. Define a constructor to initialize employee details.
3. Create an ArrayList to store multiple employee objects.
4. Develop methods to add, view, search, update, and delete employee records.
5. Use a Scanner class to accept user input.
6. Implement a menu-driven interface using a switch statement.
7. Use loops and conditional statements to perform the required operations.
8. Execute the program and verify the output for different operations.

### 5. ALGORITHM

1. Start the program.
2. Display the Employee Management System menu.
3. Accept the user's choice.
4. Perform the selected operation:
   - Add employee details.
   - Display all employee records.
   - Search for an employee using ID.
   - Update existing employee details.
   - Delete an employee record.
5. Display the operation result.
6. Repeat the menu until the user selects Exit.
7. Stop the program.

### 6.PROGRAM
```

import java.util.ArrayList;
import java.util.Scanner;

class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;

    public Employee(int id, String name, String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public void display() {
        System.out.println("Employee ID: " + id);
        System.out.println("Name: " + name);
        System.out.println("Department: " + department);
        System.out.println("Salary: " + salary);
        System.out.println("--------------------------");
    }

    public void update(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }
}

public class Main {

    static ArrayList<Employee> employees = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);

    public static void addEmployee() {
        System.out.print("Enter Employee ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        for (Employee e : employees) {
            if (e.getId() == id) {
                System.out.println("Employee ID already exists!");
                return;
            }
        }

        System.out.print("Enter Employee Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Department: ");
        String department = sc.nextLine();

        System.out.print("Enter Salary: ");
        double salary = sc.nextDouble();
        sc.nextLine();

        if (salary < 0) {
            System.out.println("Salary cannot be negative!");
            return;
        }

        employees.add(new Employee(id, name, department, salary));
        System.out.println("Employee added successfully!");
    }

    public static void viewEmployees() {
        if (employees.isEmpty()) {
            System.out.println("No employee records found.");
            return;
        }

        for (Employee e : employees) {
            e.display();
        }
    }

    public static void searchEmployee() {
        System.out.print("Enter Employee ID to search: ");
        int id = sc.nextInt();
        sc.nextLine();

        for (Employee e : employees) {
            if (e.getId() == id) {
                e.display();
                return;
            }
        }

        System.out.println("Employee not found.");
    }

    public static void updateEmployee() {
        System.out.print("Enter Employee ID to update: ");
        int id = sc.nextInt();
        sc.nextLine();

        for (Employee e : employees) {
            if (e.getId() == id) {
                System.out.print("Enter New Name: ");
                String name = sc.nextLine();

                System.out.print("Enter New Department: ");
                String department = sc.nextLine();

                System.out.print("Enter New Salary: ");
                double salary = sc.nextDouble();
                sc.nextLine();

                if (salary < 0) {
                    System.out.println("Salary cannot be negative!");
                    return;
                }

                e.update(name, department, salary);
                System.out.println("Employee updated successfully!");
                return;
            }
        }

        System.out.println("Employee not found.");
    }

    public static void deleteEmployee() {
        System.out.print("Enter Employee ID to delete: ");
        int id = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < employees.size(); i++) {
            if (employees.get(i).getId() == id) {
                employees.remove(i);
                System.out.println("Employee deleted successfully!");
                return;
            }
        }

        System.out.println("Employee not found.");
    }

    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== EMPLOYEE MANAGEMENT SYSTEM =====");
            System.out.println("1. Add Employee");
            System.out.println("2. View Employees");
            System.out.println("3. Search Employee");
            System.out.println("4. Update Employee");
            System.out.println("5. Delete Employee");
            System.out.println("6. Exit");

            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1:
                    addEmployee();
                    break;

                case 2:
                    viewEmployees();
                    break;

                case 3:
                    searchEmployee();
                    break;

                case 4:
                    updateEmployee();
                    break;

                case 5:
                    deleteEmployee();
                    break;

                case 6:
                    System.out.println("Thank you for using the system!");
                    break;

                default:
                    System.out.println("Invalid choice. Try again.");
            }

        } while (choice != 6);

        sc.close();
    }
}
```


### 7. EXPECTED OUTPUT

```text
===== EMPLOYEE MANAGEMENT SYSTEM =====

1. Add Employee
2. View Employees
3. Search Employee
4. Update Employee
5. Delete Employee
6. Exit

Enter your choice: 1

Enter Employee ID: 101
Enter Employee Name: Aditya
Enter Department: IT
Enter Salary: 35000

Employee added successfully!

Enter your choice: 2

Employee ID: 101
Name: Aditya
Department: IT
Salary: 35000.0

Enter your choice: 6

Thank you for using the system!
```
### 8.OUTPUT
<img width="730" height="568" alt="image" src="https://github.com/user-attachments/assets/3ddd812a-46fe-46c3-8c05-8a36e3fb0b7b" />


### 9. RESULT

Thus, the Employee Management System was successfully developed and executed using Java. The application performs basic employee record management operations using classes, objects, constructors, methods, ArrayList, loops, and conditional statements.
