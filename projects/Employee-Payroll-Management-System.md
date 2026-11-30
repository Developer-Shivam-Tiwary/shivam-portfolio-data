# 💼 Employee Payroll Management System

A **Core Java console application** that manages employee records and automates payroll calculations. Users can add, view, search, update and delete employees, calculate gross and net salary, and generate a formatted salary slip, all from a menu-driven interface.


---

## 📌 About the Project

Manual payroll work is slow and error-prone. This project automates the basics: it stores employee details, calculates every salary component with fixed percentages, applies deductions and prints a ready-to-read salary slip. It also demonstrates **Object-Oriented Programming**, the **Collections Framework**, **exception handling** and **modular design** in Core Java.

---

## 📸 Preview

![Employee Payroll System](https://raw.githubusercontent.com/Developer-Shivam-Tiwary/EmployeePayrollSystem/main/img/Screenshot%202026-07-15%20234156.png)

---

## ✨ Features

### 👥 Employee Management (CRUD)
- ➕ Add a new employee
- 📋 View all employees
- 🔍 Search employee by ID
- ✏️ Update employee details
- 🗑️ Delete employee records
- 🚫 Duplicate Employee ID prevention

### 💰 Payroll Management
- HRA, DA and Bonus calculation
- Gross salary calculation
- Tax and Provident Fund (PF) deduction
- Net salary calculation
- 🧾 Formatted salary slip generation

---

## 🛠️ Technologies Used & Why

| Technology / Concept | Why I used it |
| -------------------- | ------------- |
| **Core Java** | The foundation for building a full console application and for practicing real-world program structure. |
| **Object-Oriented Programming** | Employees are naturally "objects" with data and behaviour, so OOP keeps the code organized and reusable. |
| **Encapsulation (getters / setters)** | To keep employee data private and control how it is read or changed. |
| **`ArrayList` (Collections Framework)** | To store any number of employees dynamically in memory, with easy add, search, update and delete operations. |
| **Exception handling** | To stop the program from crashing on invalid input and to show friendly messages instead. |
| **`Scanner`** | To take input from the user for the menu and employee details. |
| **`printf` formatting** | To print neatly aligned amounts and a professional-looking salary slip. |
| **Modular design (4 classes)** | Each class has one clear job, which makes the code easier to read, test and extend. |
| **IntelliJ IDEA / VS Code** | IDEs used for development, debugging and running the project. |

---

## 📁 Project Structure

```
EmployeePayrollSystem/
│
├── Employee.java          # Employee model (data + getters/setters)
├── EmployeeManager.java   # CRUD operations and duplicate-ID check
├── SalaryCalculator.java  # Salary components and salary slip
├── Main.java              # Entry point with menu-driven interface
├── img/                   # Screenshots
└── README.md
```

---

## 🏗️ Class Overview

### `Employee.java`
Represents one employee using **encapsulation**.
- **Stores:** Employee ID, Name, Department, Basic Salary
- **Provides:** getters and setters, and an overridden `toString()` for readable output

### `EmployeeManager.java`
Handles all employee operations on an `ArrayList`: add, view, search by ID, update, delete and duplicate-ID validation.

### `SalaryCalculator.java`
Handles all payroll maths and prints the salary slip.

| Component | Percentage (of Basic Salary) |
| --------- | ---------------------------- |
| HRA       | 20% |
| DA        | 10% |
| Bonus     | 5%  |
| Tax       | 5%  |
| PF        | 8%  |

```
Gross Salary = Basic Salary + HRA + DA + Bonus
Net Salary   = Gross Salary − Tax − PF
```

### `Main.java`
The entry point. It shows the menu and calls the right class for each option.

```
1. Add Employee
2. View All Employees
3. Search Employee
4. Update Employee
5. Delete Employee
6. Calculate Salary
7. Generate Salary Slip
8. Exit
```

---

## ⚙️ How the System Works

```
User
  │
  ▼
Menu-Driven Interface (Main)
  │
  ▼
EmployeeManager ──► stores Employee objects in an ArrayList
  │
  ▼
SalaryCalculator ──► Gross Salary ──► Tax & PF ──► Net Salary
  │
  ▼
Salary Slip displayed
```

---

## 🧾 Example Salary Slip

```
==========================================
             SALARY SLIP
==========================================
Employee ID   : 101
Name          : Shivam Tiwary
Department    : IT

Basic Salary  : 50000.00
HRA (20%)     : 10000.00
DA (10%)      : 5000.00
Bonus (5%)    : 2500.00

Gross Salary  : 67500.00

Tax (5%)      : 3375.00
PF (8%)       : 5400.00

NET SALARY    : 58725.00
==========================================
```

---

## 💡 OOP & Java Concepts Demonstrated

- Classes and objects, constructors
- Encapsulation (getters and setters)
- Method overloading and method overriding (`toString()`)
- Object composition
- Collections Framework (`ArrayList`)
- Exception handling and input validation
- Loops and conditional statements
- Modular programming

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Developer-Shivam-Tiwary/EmployeePayrollSystem.git

# 2. Move into the project folder
cd EmployeePayrollSystem

# 3. Compile
javac *.java

# 4. Run
java Main
```

**Requirement:** Java JDK installed on your system.

---

## 🔮 Future Enhancements

- Save employee data permanently in a file or database (currently stored in memory only)
- Export salary slips as PDF
- Login system for HR / admin
- Monthly payroll reports

---

## 👨‍💻 Author

**Shivam Tiwary**
Master of Computer Applications (MCA), Noida Institute of Engineering and Technology (NIET), Greater Noida

- GitHub: [Developer-Shivam-Tiwary](https://github.com/Developer-Shivam-Tiwary)
- Email: [shivamtiwaryniet@gmail.com](mailto:shivamtiwaryniet@gmail.com)

---

⭐ If you found this project helpful, consider giving it a **star** on GitHub!
