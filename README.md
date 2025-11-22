# 🚀 Employee Payroll Management System  
*A JavaFX + MySQL desktop application for managing employees, calculating salaries, and generating salary slips.*

---

## 📌 Features  
- **Add / Update / Delete Employees**  
  Manage complete employee records including name, role, salary, and contact details.

- **Automated Salary Calculation**  
  Computes **Basic Salary + Bonus + Deductions** with accurate payroll logic.

- **Generate Salary Slips**  
  Auto-generated, printable salary slips for each employee.

- **MySQL Database Integration**  
  Secure data storage using **MySQL (PHPMyAdmin)** with full CRUD operations.

- **Interactive JavaFX UI**  
  Built with **FXML + MVC architecture** for a clean and responsive user interface.

---

## 🛠️ Tech Stack  
| Component | Technology |
|----------|------------|
| Frontend (UI) | JavaFX, FXML |
| Backend Logic | Java (OOP, MVC) |
| Database | MySQL (PHPMyAdmin) |
| IDE | NetBeans |
| Connectivity | JDBC |

---


## 🗄️ Database Schema (MySQL)
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    role VARCHAR(100),
    basic_salary DOUBLE,
    bonus DOUBLE,
    deductions DOUBLE
);

