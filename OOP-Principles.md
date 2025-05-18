# Learning Objectives
👉 LO1: Summarise the basic principles of object-orientated program design

# Brief
```
👉 Write a brief report of at least 1000 words investigating the core principles of object-oriented programming & design, 
with the aim of the research to gain a clear understanding of these principles 
and their practical applications in software development.
```

# Assignment
Object-Orientated Programming is programming paradigm that simplifies the development of software by organising complex systems around “objects” which combine data and behaviours, mimicking real world objects. This report will define basic terms so the report is accessible to any reader and will explore the four core pillars of OOP: Encapsulation, Inheritance, Polymorphism and Abstraction.

---

## Terminology

[https://www.freecodecamp.org/news/object-oriented-programming-basics-oop-classes-and-objects-in-java/](https://www.freecodecamp.org/news/object-oriented-programming-basics-oop-classes-and-objects-in-java/)

**Class** - in quite simple terms, a class is a blueprint for creating an object. It contains all of the attributes and methods that the class needs to construct before it can be used. As a real world example: DNA defines how to create a human from scratch, however, each person (object) created from that DNA often has different characteristics.

**Attribute** - an attribute is essentially a variable that’s exclusive to an object. You could describe an attribute like a characteristic, a variable that describes part of the object. Using the example above, we all have eyes, however, some have blue eyes while others have green eyes or brown.

**Method** - a method describes an action that the class can perform. A method is able to take in arguments and return information. As an example, most humans are able to walk, run, eat, et-cetera. Running and walking requires some level of fitness or energy before the actions can be performed (parameters/arguments).

---

## Encapsulation

[https://stackify.com/oop-concept-for-beginners-what-is-encapsulation/](https://stackify.com/oop-concept-for-beginners-what-is-encapsulation/)  
[https://www.w3schools.com/java/java_encapsulation.asp](https://www.w3schools.com/java/java_encapsulation.asp)  
[https://www.geeksforgeeks.org/encapsulation-in-java/](https://www.geeksforgeeks.org/encapsulation-in-java/)  
[https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)  
[https://docs.oracle.com/javase/tutorial/java/javaOO/](https://docs.oracle.com/javase/tutorial/java/javaOO/)

As the name implies, encapsulation describes the process of bundling attributes and methods into one unit — typically a class.

This concept also introduces the concept of access control. In the Java Programming Language, the programmer has access to two different scopes: private and public. In practice, external access to private attributes and methods is controlled and it isn’t controlled for public attributes and methods.

However, you may be wondering: how would one then retrieve that data or modify it? In most programming languages, it’s expected that you’ll write a set of “Get” and “Set” methods for your class’s attributes and put them into the public scope, just like any other method you define.

Encapsulation provides many benefits, including:

- Data Integrity is guaranteed as external data modification is controlled  
- System Security is enhanced as access to private data is controlled through public methods, where the programmer would be then able to implement checks to make sure the user has access to that data  
- Classes are reusable as they are self-contained units with defined interfaces and changes are far less likely to impact other parts of the system, which improves maintainability.

---

## Inheritance

[https://stackify.com/oop-concept-inheritance/](https://stackify.com/oop-concept-inheritance/)

Inheritance is a mechanism where one can derive a class from another class to create a hierarchy of classes that share a set of attributes and methods.

For example, there’s multiple different species of cat, however, they all build from one single ancestor class “Cat.” They each share similar characteristics (facial structure, body structure, etc) while others may be different (size, intelligence, etc).

Java utilises a single-inheritance model. This means that classes are a one-to-many relationship, with a “superclass” having multiple child classes while a child class can only have one parent class. This model helps to prevent the complexities that may arise in other programming languages that utilise different models.

Inheritance allows for code reusability as the programmer doesn’t need to define multiple attributes or methods per class if they’re able to derive them from a super class. Furthermore, this also makes sure that code is easily maintainable and extendable and reduces redundancy.

---

## Polymorphism

[https://stackify.com/oop-concept-polymorphism/](https://stackify.com/oop-concept-polymorphism/)

Polymorphism describes situations where objects of different classes can be treated as objects of a common superclass. This could manifest in situations where objects share methods that could potentially have different implementations.

In Java, two main types of polymorphism is supported:

- Compile-Time Polymorphism: in this form of polymorphism, the programmer implements multiple methods within the same class that uses the same names, but may use a different set of parameters called “method overloading.”  
- Run-Time Polymorphism: in this form of polymorphism, a class can override a method of its superclass, enabling the programmer to customise or even replace the behaviour of a method. This is known as “method overriding.”

In the real world, there may be a superclass called “animal.” There may be then subclasses called “cat” and “dog”, and they may have different versions of a method called “MakeSound.” In the real world, cats don’t typically bark and dogs don’t typically meow. So, this system ensures that methods in subclasses are called. As a result, code is flexible and extensible because new object types can be implemented without significant code changes. Existing code can also interact uniformly with all subclasses.

---

## Abstraction

[https://stackify.com/oop-concept-abstraction/](https://stackify.com/oop-concept-abstraction/)

Abstraction defines the process of handling complexity by hiding unnecessary details from the user. This then allows the user to implement more complex logic on top of an existing system without even understanding or considering the hidden complexities. These could take the form of Java packages as an example, where one would call them and then call functions to achieve an aim (like calling the Scanner class to define a reader to allow for user inputs).

In Java, this is implemented through:  
- Abstract Classes. These often provide a base definition for methods, some with full implementations and others without. Subclasses then implement these methods, and may even use a form of polymorphism to define different behaviours.  
- Interfaces. These are methods that a class must define without providing any code themselves. They can be best used to ensure a common set of behaviours or expected outputs.

In the real world, you may have a vehicle interface defining a “move” method. Car, Bicycle and Motorbike may implement this interface and provide its own version of the move method. Users of the vehicle method only need to know that there’s a move method.

This reduces code complexity as users interact with simplified interfaces, encourages modularity and enhances security.

---

## References

FreeCodeCamp, Object-oriented programming basics (OOP): Classes and objects in Java, available at: https://www.freecodecamp.org/news/object-oriented-programming-basics-oop-classes-and-objects-in-java/

Stackify, OOP Concept for Beginners: What is Encapsulation?, available at: https://stackify.com/oop-concept-for-beginners-what-is-encapsulation/

W3Schools, Java Encapsulation, available at: https://www.w3schools.com/java/java_encapsulation.asp

GeeksforGeeks, Encapsulation in Java, available at: https://www.geeksforgeeks.org/encapsulation-in-java/

Oracle, Access Control, available at: https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html

Stackify, OOP Concept Inheritance, available at: https://stackify.com/oop-concept-inheritance/

Stackify, OOP Concept Polymorphism, available at: https://stackify.com/oop-concept-polymorphism/

Stackify, OOP Concept Abstraction, available at: https://stackify.com/oop-concept-abstraction/
