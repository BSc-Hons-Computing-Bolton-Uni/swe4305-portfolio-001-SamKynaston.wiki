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