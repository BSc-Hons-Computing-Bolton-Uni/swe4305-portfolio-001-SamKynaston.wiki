# Project Brief
## Video Presentation
[![Watch the video](https://img.youtube.com/vi/yvKyatqJ7nI/0.jpg)](https://youtu.be/yvKyatqJ7nI)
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
| 70–100     | A     | First Class           |
| 60–69      | B     | Upper Second Class    |
| 50–59      | C     | Lower Second Class    |
| 40–49      | D     | Third Class           |
| 0–39       | F     | Fail                  |

## Courses

| Code  | Name                  |
|-------|-----------------------|
| G400  | BSc (Hons) Computing  |

## Modules for Course G400 (BSc (Hons) Computing)

### Mandatory Modules

| Code     | Name                               |
|----------|------------------------------------|
| COM4301  | Maths for Computing                |
| COM4302  | Computer Science Fundamentals      |
| SWE4303  | Computing Infrastructure           |
| SWE4304  | Databases                          |
| SWE4305  | Object Oriented Programming        |
| SWE5306  | Systems Analysis and Design        |
| SWE5307  | Web Design and Programming         |
| SWE5308  | Cloud Technologies                 |
| COM6300  | Research and Professional Issues   |
| COM6301  | Undergraduate Project              |
| SWE6304  | Emerging Technologies              |

### Optional Modules

| Code     | Name                               |
|----------|------------------------------------|
| SWE5304  | Advanced Databases and Big Data    |
| SEC5304  | Advanced Operating Systems         |
| AIN5301  | Introduction to AI                 |
| AIN6301  | Natural Language Processing        |
| SEC6302  | Information Security Management    |
| SEC6305  | Operations Management              |
| SWE6302  | Applied Machine Learning           |
| SWE6303  | Software Quality Management        |

## Students Enrolled

| Forename | Surname    | Enrolled Course         |
|----------|------------|-------------------------|
| Sam      | Kynaston   | BSc (Hons) Computing    |
| Melissa  | Stephens   | BSc (Hons) Computing    |


# Design Work
## Class Diagram
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectB/Screenshots/Design/Class%20Diagram.png)

<details>
    <summary>🚀 Click to View the UML Code for this</summary>

    ---
    title: Project B - Student Performance (Complete Class Diagram)
    ---

    classDiagram
    class Main {
        +ArrayList~Student~ Students
        +ArrayList~Module~ Modules
        +ArrayList~Course~ Courses
        +ClearScreen() void
    }

    class Student {
        -int ID
        -boolean IsIDSet
        -String Forename
        -String Surname
        -ArrayList~Course~ Courses
        -ArrayList~Mark~ Marks
        +SetID(int ID) boolean
        +SetForename(String forename) void
        +SetSurname(String surname) void
        +GetID() int
        +GetForename() String
        +GetSurname() String
        +GetCourses() ArrayList~Course~
        +GetMarks() ArrayList~Mark~
        +AddMark(Mark mark) boolean
        +RemoveMark(Mark mark) boolean
        +AddCourse(Course course) boolean
        +RemoveCourse(Course course) boolean
        +Print() String
    }

    class Course {
        -String Code
        -String Name
        -ArrayList~Module~ Modules
        -ArrayList~Student~ Students
        +SetName(String name) void
        +AddModule(Module module) boolean
        +RemoveModule(Module module) boolean
        +AddStudent(Student student) boolean
        +RemoveStudent(Student student) boolean
        +GetName() String
        +GetCode() String
        +GetStudents() ArrayList~Student~
        +GetModules() ArrayList~Module~
    }

    class Module {
        -String Code
        -boolean IsMandatory
        -ArrayList~Mark~ Marks
        +AddMark(Mark mark) boolean
        +RemoveMark(Student student) boolean
        +SetCode(String code) void
        +DisplayGradeProfile() void
        +DisplayGradeStatistics() void
        +UpdateGradeStatistics() void
        +GetAverageMark() double
        +GetHighestMark() double
        +GetLowestMark() double
        +GetAverageGrade() String
    }

    class Mark {
        -Student Student
        -Module Module
        -double Mark
        -String Grade
        +SetMark(double mark) boolean
        +SetModule(Module module) boolean
        +SetStudent(Student student) boolean
        +GetGrade() String
        +GetStudent() Student
        +GetModule() Module
        +GetMark() double
        +PrintStatistics() void
        +Print() String
    }

    class GradeLetter {
        +FIRST_CLASS
        +UPPER_SECOND_CLASS
        +LOWER_SECOND_CLASS
        +THIRD_CLASS
        +FAIL
        +GetGradeForMarks(double marks) String
    }

    class OptionMenu {
        -String Name
        -ArrayList~T~ Options
        +AddAction(T action) void
        +SetName(String name) void
        +Execute() T
        +GetName() String
    }

    class SelectionMenu {
        -String Name
        -ArrayList~T~ Options
        +AddOption(T option) void
        +SetName(String name) void
        +Execute() T
        +GetName() String
    }

    class MainMenu {
        +MainMenu() Constructor
    }

    class StudentSelection {
        +StudentSelection(ArrayList~Student~ options) Constructor
    }

    class CourseSelection {
        +CourseSelection(ArrayList~Course~ options) Constructor
    }

    class ModuleSelection {
        +ModuleSelection(ArrayList~Module~ options) Constructor
    }

    class Menu~T~ {
        <<interface>>
        +SetName(String name) void
        +GetName() String
        +DisplayOptions(ArrayList~T~ options) void
        +UserInput(ArrayList~T~ options) T
        +Execute() T
    }

    class ExtendedT {
        <<interface>>
        +Print() String
    }

    class Action {
        +Action(String name, Runnable execute) Constructor
        +Execute() void
        +Print() String
    }

    class Input {
        +ReadIntInRange(String prompt, int min, int max) int
        +ReadInt(String prompt)
    }

    %% Relationships
    Main --> Student : contains
    Main --> Course : contains
    Main --> Module : contains
    Student "1" --> "*" Course : enrolls
    Student "1" --> "*" Mark : has
    Course "1" --> "*" Module : includes
    Course "1" --> "*" Student : has
    Module "1" --> "*" Mark : records
    Mark --> Student : belongs to
    Mark --> Module : relates to
    Mark --> GradeLetter : determines
    OptionMenu --> Action : uses
    OptionMenu --|> Menu~T~ : implements
    SelectionMenu --|> Menu~T~ : implements
    OptionMenu o--> ExtendedT : has options
    SelectionMenu o--> ExtendedT : has options
    Student --|> ExtendedT : implements
    Mark --|> ExtendedT : implements
    Action --|> ExtendedT : implements
    MainMenu --|> OptionMenu~Action~
    StudentSelection --|> SelectionMenu~Student~
    CourseSelection --|> SelectionMenu~Course~
    ModuleSelection --|> SelectionMenu~Module~
</details>

## Use-Case Diagram
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectB/Screenshots/Design/Usecase%20Diagram.png)
<details>
    <summary>🚀 Click to view the UML for this!</summary>
       
    @startuml

    :User: as User

    package UniversityManager {
        :Student Manager: as StudentManager
        :Course Manager: as CourseManager
        :Marks Manager: as MarkManager

        usecase "Create a Student" as CS
        usecase "Modify a Student" as ModS
        usecase "Remove a Student" as RemS
        usecase "Get Student" as GS
        usecase "Verify Student Exists" as VSE

        usecase "Create a Course" as CC
        usecase "Modify a Course" as ModC
        usecase "Remove a Course" as RemC
        usecase "Get Course" as GC
        usecase "Verify Course Exists" as VCE

        usecase "Mark a Student" as MarkS
        usecase "Modify a Mark" as ModM
        usecase "Remove a Mark" as RemM
        usecase "Get Mark" as GM
        usecase "Verify Mark Exists" as VME
    }

    package Core {
        :Repository: as Repository
    }

    User --> StudentManager
    User --> CourseManager
    User --> MarkManager

    StudentManager --> CS
    StudentManager --> ModS
    StudentManager --> RemS
    StudentManager --> GS
    StudentManager --> VSE

    CourseManager --> CC
    CourseManager --> ModC
    CourseManager --> RemC
    CourseManager --> GC
    CourseManager --> VCE

    MarkManager --> MarkS
    MarkManager --> ModM
    MarkManager --> RemM
    MarkManager --> GM
    MarkManager --> VME

    CS --> VSE : <<include>>
    ModS --> GS : <<include>>
    RemS --> GS : <<include>>

    CC --> VCE : <<include>>
    ModC --> GC : <<include>>
    RemC --> GC : <<include>>

    MarkS --> VME : <<include>>
    ModM --> GM : <<include>>
    RemM --> GM : <<include>>

    StudentManager --> Repository
    CourseManager --> Repository
    MarkManager --> Repository

    @enduml
</details>

# Classes
<h3>Action.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Action.Java.png"/>
</p>

<h3>Course.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Course.Java%20(1).png" width="50%"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Course.Java%20(2).png" width="50%"/>
</p>

<h3>CourseSelection.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/CourseSelection.png"/>
</p>

<h3>ExtendedT.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/ExtendedT.Java.png"/>
</p>

<h3>Input.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Input.Java%20(1).png" width="50%"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Input.Java%20(2).png" width="50%"/>
</p>

<h3>Main.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Main.Java%20(1).png" width="50%"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Main.Java%20(2).png" width="50%"/>
</p>

<h3>MainMenu.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/MainMenu.Java%20(1).png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/MainMenu.Java%20(2).png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/MainMenu.Java%20(3).png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/MainMenu.Java%20(4).png" width="400"/>
</p>

<h3>Mark.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Mark.Java%20(1).png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Mark.Java%20(2).png" width="400"/>
</p>

<h3>Module.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Module.Java%20(1).png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Module.Java%20(2).png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Module.Java%20(3).png" width="400"/>
</p>

<h3>ModuleSelection.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/ModuleSelection.Java.png"/>
</p>

<h3>OptionMenu.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/OptionMenu.Java.png"/>
</p>

<h3>Repository.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Repository.Java.png"/>
</p>

<h3>SelectionMenu.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/SelectionMenu.Java.png"/>
</p>

<h3>Statistic.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Statistic.Java.png"/>
</p>

<h3>Student.Java</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Code/Student.Java%20(1).png"/>
</p>

# Unit Testing
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/1.png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/2.png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/3.png" width="400"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/4.png" width="400"/>
</p>

## Results
<img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Results.png"/>

# Blackbox Testing
<table>
  <tr>
    <th>Test ID</th>
    <th>Description</th>
    <th>Expected Result</th>
    <th>Real Result</th>
    <th>Description of Result</th>
  </tr>

  <tr>
    <td>1</td>
    <td>Create 3 students with valid names.</td>
    <td>3 students are successfully created and stored.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/1.png" /></td>
    <td>All three students created successfully. In the future, I could implement a message signifying completion.</td>
  </tr>

  <tr>
    <td>2</td>
    <td>Enter 0 or a negative number for number of students.</td>
    <td>Input is rejected; user is prompted again.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/2.png" /></td>
    <td>As seen, inputting 0 or a minus number leads to an out-of-range error message.</td>
  </tr>

  <tr>
    <td>3</td>
    <td>Enter a forename or surname longer than 32 characters.</td>
    <td>Input is rejected with a validation message.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/3.png" /></td>
    <td>Inputting a value with more than 32 characters leads to an error stating such.</td>
  </tr>

  <tr>
    <td>4</td>
    <td>Create a course with valid code and name.</td>
    <td>Course is successfully created and stored.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/4.png" /></td>
    <td>Successful creation. Could implement a message signifying completion.</td>
  </tr>

  <tr>
    <td>5</td>
    <td>Enter empty or over-length course code or name.</td>
    <td>Input is rejected with a validation message.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/5.png" /></td>
    <td>Created successfully which is not what was expected. Fixed by modifying the code to disallow spaces and setting the minimum character count to 1.</td>
  </tr>

  <tr>
    <td>6</td>
    <td>Create a module and assign to a valid course.</td>
    <td>Module is created and linked to the course.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/6.png" /></td>
    <td>Module called "TEST" is created successfully and assigned to BSc (Hons) Computing (G400).</td>
  </tr>

  <tr>
    <td>7</td>
    <td>Select "Student Management" with no students in repository.</td>
    <td>No student is selected; menu returns gracefully.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/7.png" /></td>
    <td>Asks the user to select a student but the only option is an exit option. In the future, could add a message stating that there's no students and not perform the action.</td>
  </tr>

  <tr>
    <td>8</td>
    <td>Delete a student and verify removal from all courses.</td>
    <td>Student is removed from repository and all linked courses.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/8.png" /></td>
    <td>Student successfully deleted and removed from all courses.</td>
  </tr>

  <tr>
    <td>9</td>
    <td>Add a student to a course where they are not already enrolled.</td>
    <td>Student is added to the selected course.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/9.png" /></td>
    <td>Student successfully enrolled into the course.</td>
  </tr>

  <tr>
    <td>10</td>
    <td>Remove a student from a course they are enrolled in.</td>
    <td>Student is no longer listed under that course.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/10.png" /></td>
    <td>Student removed from course successfully.</td>
  </tr>

  <tr>
    <td>11</td>
    <td>Update a module’s name, code, and mandatory status.</td>
    <td>Module details are updated accordingly.</td>
    <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/11.png" /></td>
    <td>Name is successfully updated to "LOL"</td>
  </tr>

  <tr>
    <td>12</td>
    <td>Set a mark for a student in a module.</td>
    <td>Mark is stored and visible in the grade profile.</td>
    <td>
      <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/12-1.png" /><br />
      <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectB/Screenshots/Testing/Blackbox/12-2.png" />
    </td>
    <td>Mark updated, however, it appears as though there's multiple other marks. Fixed by making student deletions remove all their marks in the repository.</td>
  </tr>
</table>

# Evaluation
- I could've implemented a way to store students, courses and modules in a database. This would've made the application persistent and as a result, could've saved the user a lot of time and would prevent them from having to constantly input data. Furthermore, I could've then expanded upon this to allow for user accounts to be created.

- I could've created a "person" superclass and implementated a tutors class. This would've allowed the user to see which classes are being taught by who, and could've then be used to implement other statistics (average grade per module taught, etc) to allow the user to make decisions regarding how well a tutor is doing.

- I learnt from Project A and implemented a menuing system. However, due to time constraints, I had to rewrite it to simplify it from my initial objectives. As a result, features such as allowing the user to go back or forward was not implemented, and going home was also not implemented. Taking more time on this would've saved the user a lot of time if implemented and could've simplified the flow of the program significantly.

- I liked the implementation of my actions system for OptionMenus, however, I feel like they could've been expanded. There could've been a subclass that launched a menu and added it to a menus stack (would've been great for the creation interfaces as I could've added ways for the user to go back before creating an object). This would've allowed the user to return despite any mistakes they made, and would've made the program far less frustrating and easier to use.

- Colour! In the previous project, I added in colours to mark out errors, how well songs are performing and for other messages. I could've implemented similar here so the app wasn't as bland and the user could've differentiated messages without having to read them. This would've then allowed the user to be less distracted and would've allowed me to put their focus whenever an issue rose up. 
