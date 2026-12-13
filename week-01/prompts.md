# Week 01 - AI Prompts

## Prompt 1
``` Python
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

```
i need this code with OOP
```Python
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
#Create employee objects
emp1 = Employee("Ahmad", "FullTime", 160)
emp2 = Employee("Sarah", "PartTime", 80)
emp3 = Employee("Omar", "FullTime", 150)
#Calculate and display salaries
emp1.display_salary()
emp2.display_salary()
emp3.display_salary()

```
## Prompt 2
```Python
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
```
you are a software engineer who work with Python
I would like you to convert this code into OOP code 
Please apply the single responsibility principle and use inheritance ,abstract class ,polymorphism to calculate salary 
add a new employee type without modifying the code

``` Python
from abc import ABC, abstractmethod


#Abstract Class
class Employee(ABC):
    def __init__(self, name, hours):
        self.name = name
        self.hours = hours
    @abstractmethod
    def calculate_salary(self):
        pass

#Full-Time Employee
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

#Create Employees
employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150)
]

#Generate Salary Report
report = SalaryReport(employees)
report.print_salaries()
```
to add
```Python
class ContractEmployee(Employee):
    def calculate_salary(self):
        return self.hours * 30
    
employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150),
    ContractEmployee("Ali", 100)
]
```

|Before                |  after                        |
|----------------------|-------------------------------|
|only one class        |  abstract class and inherent  |
|without RSP           |  with RSP                     |
|without polymorphism  |  with polymorphism            |
|no OCP                |  OCP                          |
### _____________________________________________________________________________________________________________
## prompt 1
```Python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```
speed up this code

```Python

def two_sum(nums, target):
    seen = {}

    for i in range(len(nums)):
        needed = target - nums[i]

        if needed in seen:
            return [seen[needed], i]

        seen[nums[i]] = i

    return None


print(two_sum([2, 7, 11, 15], 9))
# [0, 1]
```
## prompt 2
```Python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```
you are problem solver 
i need this code with copmlexity o(N)
use hash map 
special cases empty list ,no solution ,negative numbers, repetition of the same number
```Python

def two_sum(nums, target):
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return None


print(two_sum([2, 7, 11, 15], 9))       # [0, 1]
print(two_sum([], 9))                   # None
print(two_sum([1, 2, 3], 10))           # None
print(two_sum([-3, 4, 5], 2))           # [0, 2]
print(two_sum([3, 3], 6))               # [0, 1]
print(two_sum([1, 5, 7, 2], 7))         # [0, 3]
```
