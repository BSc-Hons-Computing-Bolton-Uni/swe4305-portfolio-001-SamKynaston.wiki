# Design Work
## Class Diagram
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectB/Screenshots/Design/Screenshot%202025-03-19%20at%2011.44.37.png)
<details>
    <summary>Click to View the UML Code for this</summary>
    ```
    ---
    title: Project B - Student Performance
    ---
    classDiagram
        class Main {
            -ArrayList Students
            -ArrayList Modules
            +CreateStudent(String name) Student
            +CreateModule(String code) Module
            +RemoveStudent(int ID)
            +RemoveModule(String code)
        }

        class Student {
            -int ID
            -String Name
            -ArrayList Modules
            +SetID()
            +SetName()
            +AddModule(Module module)
            +RemoveModule()
            +GetID()
            +GetName()
            +GetModules()
        }

        class Module {
            -String Code
            -ArrayList Marks
            +SetCode(String code) null
            +AddMark(Student Student, double Mark) Mark
            +RemoveMark(Student Student, double Mark) null
        }

        class Mark {
            -int StudentID
            -double Mark
            +SetMark(double Mark)
            +GetStudent() Student
            +GetMark() Mark
        }

        class StatisticCalculator {
            +CalculateGrade(double Mark) String
            +CalculateMean(double Mark) double
            +CalculateAverage(double Mark) double
            +CalculateMaximum(double Mark) double
        }

        Student "*" --o "*" Module : Is Apart Of
        Module "*" --* "*" Mark : Contains
        StatisticCalculator "*" --> "*" Mark : Calculates
        Main --> Student : Contains
        Main --> Module : Contains
    ```
</details>