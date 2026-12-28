# Employee Management System

A console-based, menu-driven **Core Java (SE 17)** application for managing employee records and calculating salaries using Object-Oriented Programming principles, arrays, and `Scanner` input.

---

## Project Details

| Field | Details |
| :--- | :--- |
| **Author** | Naveen Ghattamaneni |
| **Language** | Core Java (Java SE 17) |
| **Package** | `emspackage` |
| **IDE** | Eclipse IDE |
| **Storage** | In-memory fixed array (`Employee[100]`) |
| **Company** | Achievers  Hyderabad |
| **Date** | 25 December 2026 |

---

## Overview

The **Employee Management System** works like a digital employee register in the console. Through a repeating 7-option menu, users can add permanent or contract employees, view all records in an aligned table, search by Employee ID, update basic details, delete records without leaving array gaps, and calculate salaries dynamically via runtime polymorphism.

Built strictly with **Core Java** — no frameworks, no Java Collections (`ArrayList`, `HashMap`, etc.), no JDBC/database, and no file I/O.

---

## Features & Menu Options

| Option | Operation | Description |
| :---: | :--- | :--- |
| `1` | **Add Employee** | Checks array capacity (`count < 100`) and prevents duplicate Employee IDs, then creates a `PermanentEmployee` or `ContractEmployee`. |
| `2` | **View All Employees** | Displays all stored records in a formatted table (`ID`, `Name`, `Department`, `Designation`, `Basic Salary`, `Type`). |
| `3` | **Search Employee by ID** | Finds and prints employee details by ID, or displays `Employee not found.` |
| `4` | **Update Employee Details** | Locates an employee by ID and updates name, department, and designation (ID remains read-only). |
| `5` | **Delete Employee** | Removes the matching employee, shifts remaining entries left to compact the array, sets the trailing slot to `null`, and decrements `count`. |
| `6` | **Calculate Employee Salary** | Invokes `employees[i].calculateSalary()` polymorphically and prints the calculated salary in `Rs.` |
| `7` | **Exit** | Prints a closing message, closes the `Scanner`, and terminates the program. |

---

## OOP Architecture & Salary Formulas

### Class Diagram

```mermaid
classDiagram
    class Employee {
        <<abstract>>
        -int employeeId
        -String employeeName
        -String department
        -String designation
        -double basicSalary
        +Employee(id, name, department, designation, basicSalary)
        +getEmployeeId() int
        +getEmployeeName() String
        +getDepartment() String
        +getDesignation() String
        +getBasicSalary() double
        +setEmployeeName(name) void
        +setDepartment(department) void
        +setDesignation(designation) void
        +setBasicSalary(basicSalary) void
        +calculateSalary()* double
    }

    class PermanentEmployee {
        -double hra
        -double da
        +PermanentEmployee(id, name, department, designation, basicSalary)
        +calculateSalary() double
    }

    class ContractEmployee {
        -double workingHours
        -double hourlyRate
        +ContractEmployee(id, name, department, designation, basicSalary, workingHours, hourlyRate)
        +calculateSalary() double
    }

    class EmployeeManagementSystem {
        +main(args) void
    }

    Employee <|-- PermanentEmployee
    Employee <|-- ContractEmployee
    EmployeeManagementSystem ..> Employee : stores in Employee[100]
    EmployeeManagementSystem ..> PermanentEmployee : creates
    EmployeeManagementSystem ..> ContractEmployee : creates
```

### OOP Principles Applied

- **Encapsulation**: All fields in `Employee`, `PermanentEmployee`, and `ContractEmployee` are `private` with public getters and setters. `employeeId` has no setter, keeping IDs immutable after creation.
- **Abstraction**: `Employee` is an `abstract` class declaring `public abstract double calculateSalary()`, leaving the formula to each subclass.
- **Inheritance**: `PermanentEmployee` and `ContractEmployee` extend `Employee` and reuse shared fields and constructors via `super(...)`.
- **Polymorphism**: Menu option `6` calls `employees[i].calculateSalary()` on the parent reference; the JVM dispatches the overridden method for the actual object type at runtime.

### Salary Calculation Rules

| Employee Type | Formula | Notes |
| :--- | :--- | :--- |
| **Permanent Employee** | `Basic Salary + HRA + DA` | `HRA = 20%` of Basic Salary, `DA = 10%` of Basic Salary (computed in constructor). |
| **Contract Employee** | `Working Hours × Hourly Rate` | Basic Salary is stored as a shared `Employee` field, but pay is calculated strictly from hours × rate. |

**Example (from recorded run):**
- **Permanent** (ID `101`, Basic Salary `35000.00`): `35000 + 7000 (HRA) + 3500 (DA) = Rs. 45500.0`
- **Contract** (ID `102`, `10` hrs × `1500`/hr): `10 × 1500 = Rs. 15000.0`

---

## Project Structure

```text
EmployeeManagementSystem/
├── .project                                           # Eclipse project descriptor
├── .classpath                                         # Java SE 17 build path (src -> bin)
├── .settings/                                         # Eclipse compiler settings (Java 17)
├── .gitignore                                         # Excludes bin/, *.class, and temp files
├── src/
│   └── emspackage/
│       ├── package-info.java                          # Package declaration
│       ├── Employee.java                              # Abstract parent class
│       ├── PermanentEmployee.java                     # Permanent employee subclass (Basic + HRA + DA)
│       ├── ContractEmployee.java                      # Contract employee subclass (Hours × Rate)
│       └── EmployeeManagementSystem.java              # Main class with menu loop & CRUD operations
├── docs/
│   ├── Employee_Management_System_Project_Report (2).docx   # 17-page project documentation report
│   └── OutputText.txt                                 # Captured console output log
└── Output-Screenshots/
    ├── 01_Add_Permanent_Employee.png
    ├── 02_Add_Contract_Employee.png
    ├── 03_View_All_Employees.png
    ├── 04_Duplicate_and_Invalid_Input.png
    ├── 05_Search_Employee.png
    ├── 06_Update_Employee.png
    ├── 07_Salary_Calculation.png
    ├── 08_Delete_Employee.png
    └── 09_Exit_Application.png
```

> **Note:** The `bin/` directory containing compiled `.class` files is excluded via `.gitignore` and generated automatically when you compile the project.

---

## Prerequisites

- **Java Development Kit (JDK) 17** or newer
- *(Optional)* **Eclipse IDE** (for importing the pre-configured project directly)

---

## How to Run

### Option 1: Command Line / Terminal

From the project root directory (`EmployeeManagementSystem/`):

```bash
# Compile all source files into bin/
javac -d bin src/emspackage/*.java

# Run the application
java -cp bin emspackage.EmployeeManagementSystem
```

### Option 2: Eclipse IDE

1. Open Eclipse IDE and choose **File → Import → General → Existing Projects into Workspace**.
2. Select the `EmployeeManagementSystem` folder and click **Finish**.
3. Right-click `src/emspackage/EmployeeManagementSystem.java`.
4. Choose **Run As → Java Application**.

---

## Sample Console Output

Excerpt from [`docs/OutputText.txt`](docs/OutputText.txt):

```text
===== EMPLOYEE MANAGEMENT SYSTEM =====
1. Add Employee
2. View All Employees
3. Search Employee by ID
4. Update Employee Details
5. Delete Employee
6. Calculate Employee Salary
7. Exit
Enter your choice: 2

===== EMPLOYEE DETAILS =====
ID         Name               Department      Designation        Basic Salary    Type
----------------------------------------------------------------------------------------------
101        Naveen             IT              Developer          35000.00        Permanent
102        Nagesh babu        IT              Trainer            150000.00       Contract
103        Revanth            IT              Software Developer 50000.00        Permanent

Enter your choice: 1
Enter Employee ID: 101
Employee ID already exists.

Enter your choice: 6
Enter Employee ID to calculate salary: 101

===== SALARY DETAILS =====
Employee ID: 101
Employee Name: Naveen
Calculated Salary: Rs. 45500.0

Enter your choice: 7
Thank you for using Employee Management System!
```

---

## Output Screenshots

| 1. Add Permanent Employee | 2. Add Contract Employee |
| :---: | :---: |
| ![Add Permanent Employee](Output-Screenshots/01_Add_Permanent_Employee.png) | ![Add Contract Employee](Output-Screenshots/02_Add_Contract_Employee.png) |

| 3. View All Employees | 4. Duplicate ID Check |
| :---: | :---: |
| ![View All Employees](Output-Screenshots/03_View_All_Employees.png) | ![Duplicate ID Check](Output-Screenshots/04_Duplicate_and_Invalid_Input.png) |

| 5. Search Employee (Found & Not Found) | 6. Update Employee Details |
| :---: | :---: |
| ![Search Employee](Output-Screenshots/05_Search_Employee.png) | ![Update Employee](Output-Screenshots/06_Update_Employee.png) |

| 7. Salary Calculation | 8. Delete Employee |
| :---: | :---: |
| ![Salary Calculation](Output-Screenshots/07_Salary_Calculation.png) | ![Delete Employee](Output-Screenshots/08_Delete_Employee.png) |

| 9. Exit Application |
| :---: |
| ![Exit Application](Output-Screenshots/09_Exit_Application.png) |

---

## Documentation

- **Project Report:** [`docs/Employee_Management_System_Project_Report (2).docx`](docs/Employee_Management_System_Project_Report%20(2).docx) — includes objectives, class design, flowcharts, OOP breakdown, testing plan (15 verified test cases), sample run log, assumptions, and learning outcomes.
- **Console Output Log:** [`docs/OutputText.txt`](docs/OutputText.txt) — full text capture of the interactive console session shown in the screenshots above.

---

## Known Limitations & Future Improvements

**Current Limitations:**
- Fixed in-memory capacity of **100 employees**; records do not persist after exiting.
- `Scanner` expects valid numeric input for menu choices, IDs, salary, working hours, and hourly rate (non-numeric input throws `InputMismatchException`).
- `HRA` (20%) and `DA` (10%) are fixed percentages computed in the `PermanentEmployee` constructor rather than dynamically inside `calculateSalary()`.

**Planned Improvements:**
- Display **Employee Type** (`Permanent` / `Contract`) in the **Search Employee by ID** output.
- Compute `HRA` and `DA` dynamically inside `PermanentEmployee.calculateSalary()` so updates via `setBasicSalary()` stay reflected.
- Add input validation (`hasNextInt()` / `try-catch`) to handle invalid input gracefully.
