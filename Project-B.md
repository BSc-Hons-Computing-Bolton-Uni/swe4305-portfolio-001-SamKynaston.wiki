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
# Sample Data
## Mark Scheme
| Mark Range | Grade | Classification        |
|------------|-------|-----------------------|
| 70-100     | A     | First Class           |
| 60-69      | B     | Upper Second Class    |
| 50-59      | C     | Lower Second Class    |
| 40-49      | D     | Third Class           |
| 0-39       | F     | Fail                  |
## Courses
## Modules
## Students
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
        -ArrayList Courses
        +CreateStudent(String name) Student
        +CreateModule(String code) Module
        +CreateCourse(String code) Course
        +RemoveStudent(int ID) null
        +RemoveModule(String code) null
        +RemoveCourse(String code)
    }

    class Student {
        -int ID
        -String Name
        -ArrayList Courses
        +SetID() null
        +SetName() null
        +AddCourse() null
        +GetID() int
        +GetName() String
        +GetCourses() ArrayList
    }

    class Course {
        -String Code
        -String Name
        -ArrayList Modules
        +AddModule(Module module) Module
        +RemoveModule() null
    }

    class Module {
        -String Code
        -ArrayList Marks
        +SetCode(String code) null
        +DisplayGradeProfile() Output
        +DisplayGradeStatistics() Output
        +AddMark(Student student, double mark) Mark
        +UpdateMark(Student student, double Mark) Mark
        +RemoveMark(Student student) null
    }

    class Mark {
        -int StudentID
        -double Mark
        -String Grade
        +SetMark(double mark)
        +GetStudent() Student
        +GetMark() Mark
        +GetGrade() String
        +PrintStatistics() Output
    }

    class GradeLetter {
        <<Enumeration>>
        +Double MinMarks
        +Double MaxMarks
        +String Grade
        -GetGradeForMarks(double marks)
    }

    class Statistic {
        -GetTotalMarks(String operation ArrayList Marks)
        +CalculateMean(double mark) double
        +CalculateAverage(double mark) double
        +CalculateMaximum(double mark) double
    }

    Student "*" --o "*" Course : Is Apart Of
    Course "*" --o "*" Module : Teaches
    Module "*" --* "*" Mark : Contains
    Mark "*" *-- "*" Statistic : Calculates
    Mark --* GradeLetter : Contains
    Main --> Student : Contains
    Main --> Module : Contains
    Main --> Course : Contains
</details>