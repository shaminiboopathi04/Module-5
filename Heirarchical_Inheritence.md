# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Employee(Details):
    def __init__(self, name, age, salary):
        super().__init__(name, age)
        self.salary = salary

    def display(self):
        print("Employee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Salary:", self.salary)

class Patient(Details):
    def __init__(self, name, age, disease):
        super().__init__(name, age)
        self.disease = disease

    def display(self):
        print("Patient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Disease:", self.disease)

name1 = input("Enter employee name: ")
age1 = int(input("Enter employee age: "))
salary = int(input("Enter employee salary: "))

e = Employee(name1, age1, salary)

name2 = input("Enter patient name: ")
age2 = int(input("Enter patient age: "))
disease = input("Enter disease: ")

p = Patient(name2, age2, disease)

e.display()
p.display()
```
## Sample Output
<img width="303" height="287" alt="image" src="https://github.com/user-attachments/assets/cef3d1d7-659c-4988-b332-9365a07e88af" />

## Result
Thus,To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details is done.



