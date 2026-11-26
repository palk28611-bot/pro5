# Employee Management System (Python OOP)

A menu-driven Python console program that demonstrates Object-Oriented Programming (OOP) concepts such as classes, inheritance, encapsulation, polymorphism, and method overloading.

---

## Author & Guide

| Role | Name |
|------|------|
| **Author** | Krish |
| **Guide** | Girish Sir |

---

## Features

1. **Create a Person**: Stores a name and age.
2. **Create an Employee**: Stores name, age, employee ID, and salary.
3. **Create a Manager**: Stores everything an employee has, plus a department.
4. **Show Details**: Displays the saved details of all Persons, Employees, or Managers.
5. **Exit**: Closes the program.

The menu keeps running until you choose option 5.

---

## Class Structure

```
Person
└── Employee
    ├── Manager     (adds: department)
    └── Developer   (adds: programming_language)
```

| Class | Description |
|-------|-------------|
| `Person` | Base class with `name` and `age`, a `display()` method, and a destructor. |
| `Employee` | Inherits from `Person`. Adds private `employee_id` and `salary` with getters and setters, and `calculate_bonus()`. |
| `Manager` | Inherits from `Employee`. Adds `department` and overrides `display()`. |
| `Developer` | Inherits from `Employee`. Adds `programming_language` and overrides `display()`. |

---

## OOP Concepts Covered

- **Classes and Objects**: `Person`, `Employee`, `Manager`, `Developer`
- **Inheritance**: multilevel (`Person` → `Employee` → `Manager` / `Developer`)
- **Encapsulation**: private attributes (`__employee_id`, `__salary`) accessed through getters and setters
- **Polymorphism / Method Overriding**: each subclass has its own `display()`
- **Method Overloading**: `calculate_bonus(*args)` gives a default 5% bonus, or a custom percentage if one is passed
- **Constructors and Destructor**: `__init__()` and `__del__()`
- **`super()`**: calls the parent class constructor

---

## Requirements

- Python 3.x (no external libraries needed)

## How to Run

```bash
python pr5.py
```

---

## Sample Output

### Creating a Person and an Employee

![Create Person and Employee](pr5_1ss.png)

### Creating a Manager, Showing Details, and Exiting

![Create Manager, Show Details and Exit](pr5_2ss.png)

---

## Project Structure

```
.
├── pr5.py          # Main program
├── pr5_1ss.png     # Sample output screenshot 1
├── pr5_2ss.png     # Sample output screenshot 2
└── README.md       # Project documentation
```

---

## Acknowledgement

Developed by **Krish** under the guidance of **Girish Sir**.
