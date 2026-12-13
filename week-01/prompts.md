# Week 01 - AI Prompts

## Prompt 1
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
i need this code with OOP
# ____________________________

class Employee:
    def __init__(self, name, emp_type, hours):
        self.name = name
        self.emp_type = emp_type
        self.hours = hours

    def calculate_salary(self):
        if self.emp_type == "FullTime":
            return self.hours * 25 + 500
        else:
            return self.hours * 20

    def display_salary(self):
        print(self.name, self.calculate_salary())


# Create employee objects
emp1 = Employee("Ahmad", "FullTime", 160)
emp2 = Employee("Sarah", "PartTime", 80)
emp3 = Employee("Omar", "FullTime", 150)


# Calculate and display salaries
emp1.display_salary()
emp2.display_salary()
emp3.display_salary()
# ________________________________________________________

## Prompt 2

emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
you are a software engineer who work with Python
I would like you to convert this code into OOP code 
Please apply the single responsibility principle and use inheritance ,abstract class ,polymorphism to calculate salary 
add a new employee type without modifying the code
# ________________________________________________________________________

from abc import ABC, abstractmethod


# Abstract Class
class Employee(ABC):

    def __init__(self, name, hours):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self):
        pass


# Full-Time Employee
class FullTimeEmployee(Employee):

    def calculate_salary(self):
        return self.hours * 25 + 500


# Part-Time Employee
class PartTimeEmployee(Employee):

    def calculate_salary(self):
        return self.hours * 20


# Employee Salary Printer
class SalaryReport:

    def __init__(self, employees):
        self.employees = employees

    def print_salaries(self):
        for employee in self.employees:
            salary = employee.calculate_salary()
            print(employee.name, salary)


# Create Employees
employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150)
]

# Generate Salary Report
report = SalaryReport(employees)
report.print_salaries()
# ___________________________________________________

to add 
class ContractEmployee(Employee):

    def calculate_salary(self):
        return self.hours * 30


employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150),
    ContractEmployee("Ali", 100)
]


Before                |  after 
only one class        |  abstract class and inherent 
without RSP           |  with RSP 
without polymorphism  |  with polymorphism 
no OCP                | OCP
