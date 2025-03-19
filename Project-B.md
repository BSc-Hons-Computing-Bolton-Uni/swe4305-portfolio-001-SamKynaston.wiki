# Project Brief
## Summary
👉 The aim of this project is to design and implement a console-based Java-based object-oriented application to manage student marks and grades for university modules on the Bolton University BSc(Hons) Computing course (3 year programme).<br><br>
👉 The system should be user-friendly, efficient, and reliable.<br><br>
👉 The Object Oriented design should be robust for representing students, modules, marks and grades. It should utilise appropriate object oriented principles (encapsulation, inheritance, polymorphism), and implement data structures (e.g. arrays, lists, maps) to store student information, module details and marks. Consider data validation and error handling to ensure data integrity.
## User Interactivity
This is a console-based application that should allow the user to:
- Add, edit and delete students and modules;
- Input and update student marks for each module;
- Calculate and display student grades based on predefined grading criteria;
- Calculate the mean mark, minimum mark and maximum mark for each module
- Display a grade profile (the percentage of students obtaining each grade) per module
## Mark Scheme
| Mark Range | Grade | Classification        |
|------------|-------|-----------------------|
| 70-100     | A     | First Class           |
| 60-69      | B     | Upper Second Class    |
| 50-59      | C     | Lower Second Class    |
| 40-49      | D     | Third Class           |
| 0-39       | F     | Fail                  |
# Design Work
## Class Diagram
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectB/Screenshots/Design/Class%20Diagram.png)

<details>
    <summary>🚀 Click to View the UML Code for this</summary>

    ---
    title: Project B - Student Performance
    ---
    classDiagram
    class Main {
        -ArrayList Students
        -ArrayList Modules
        +CreateStudent(String name) Student
        +CreateModule(String code) Module
        +RemoveStudent(int ID) null
        +RemoveModule(String code) null
    }

    class Student {
        -int ID
        -String Name
        -ArrayList Modules
        +SetID() null
        +SetName() null
        +AddModule(Module module) Module
        +RemoveModule() null
        +GetID() null
        +GetName() null
        +GetModules() null
    }

    class Module {
        -String Code
        -ArrayList Marks
        +SetCode(String code) null
        +AddMark(Student student, double mark) Mark
        +UpdateMark(Student student, double Mark) Mark
        +RemoveMark(Student student) null
    }

    class Mark {
        -int StudentID
        -double Mark
        +SetMark(double mark)
        +GetStudent() Student
        +GetMark() Mark
    }

    class StatisticCalculator {
        +CalculateGrade(double mark) String
        +CalculateMean(double mark) double
        +CalculateAverage(double mark) double
        +CalculateMaximum(double mark) double
    }

    Student "*" --o "*" Module : Is Apart Of
    Module "*" --* "*" Mark : Contains
    StatisticCalculator "*" --> "*" Mark : Calculates
    Main --> Student : Contains
    Main --> Module : Contains
</details>