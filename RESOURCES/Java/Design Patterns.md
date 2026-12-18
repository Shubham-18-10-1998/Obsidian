
# Introduction
These are typical solutions for commonly occurring problems faced in software design. They are not plug and play, instead they provide a blueprint for you to adopt and mould according to your need.
They are of three types based on their intent or purpose
- Creational Patterns : They provide object creation mechanism that increase flexibility and reuse of existing code.
- Structural Patterns : They explain how to assemble objects and classes into larger structures while keeping these structures flexible and efficient.
- Behavioural Patterns : They take care of effective communication and assignment of responsibilities between objects.

## Principles to aim for
- Encapsulate what changes, this isolates what needs to be changes and keeps the rest of the code stable
- Program to an interface rather than a concrete implementation, this provides extensibility and also reduces tight coupling with concrete classes.
- Prefer Composition over Inheritance because of
	- Fragile Base Case Problem : 
		- If something is changed in the super class, all subclasses have to deal with it
	- Rigidity : 
		- All subclasses are forced to implement the super class contracts.
	- Inflexibility : 
		- Also object implementation cannot be changed at runtime, its decided at compile time, and hence gives rigidity to the code. 
- SOLID principles
- DRY, KISS, YAGNI, and Law of Demeter

# Creational Design Patterns
## Factory Design Pattern
- Provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created
If we have different kinds of products that achieve the same goal through different means, we use the factory method. We create a product interface which has concrete implementations which are the different products which achieve the goal through different means. Then we have a creator abstract class that does some job, and then we have concrete creator classes which create the concrete products and use the product interface which is returned back to the creator class which then does the job via the product interface, this way we are programming to an interface using DIP to provide extensibility and lower the coupling. It also promotes OCP as our functionality depends on the product which in future if we have a new one, we just change the implementation in the class by overriding it and then we have have maintain the same workflow cause the orchestrating code appropriately calls then new concreteFactory which generates the new product and then uses its implementation.

## Abstract Factory Design Pattern
- Lets one produce families of related objects without specifying their concrete classes.
So here we use it to create a family of products that are supposed to be together. Example we want DARK UI with dark button and dark screen and LIGHT UI with light buttons and light screens. Hence we create an interface for each of the product types, and then concrete products implementing these products. We Also create A Factory Abstract class which creates this product interfaces. However the concrete Factory produce the related products together. This way the client just interacts with the factory, which is instantiated via the parameters, and then it uses the products via the interface to do the functioning, and also since the Concrete factories construct related products they are all together ensured.

## Builder Design Pattern
- Lets one construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.
So  here we delegate the task of creating complicated objects to the Builder class. This prevents use of telescoping constructor which means defining constructor with different versions of parameters. The builder class has all the same parameters and the director makes the builder set its parameters as needed and then the object is created as an immutable one where the parameters contains values assigned to the builder at time of construction. The director can also be made to store some configs that are commonly used so it uses the builder to create those repeatedly. 

## Prototype Design Pattern
- Lets you copy existing objects without making code dependent on their classes.
Here when we have complicated project, we use a prototype design pattern to create a deep copy and then use that version for our task. This way we ease the process of recreating a copy of the complicated object. The object itself handles its copying logic.
- Learnings : 
	- Generic Method
		- ```
		  public static <T> T duplicate(Prototype<T> prototype) {
			    return prototype.deepCopy();
		  }
		  ```
	- Generic Class 
		-  ```
		  class Box<T> {
		    public T getValue() { ... }
		  }
		  ```
## Singleton Design Pattern
- Lets you ensure that a class has one instance, while providing a global access point to this instance
Here we use ti when we want to have only one instance of a class object which is accessible everywhere such a database connection manager. So we give it a private constructor so it cant be created else where and also the fact that getInstance checks if if the instance is null , then it creates it, or else the same instance is returned. 
- However if we use the isNull approach its not thread safe, and we could either use synchronised for the method which puts a class lock and hence then only one thread can access it at a time, and then we don't run into the thread race issue. This method of initialisation is know as "LAZY INITIALISATION"
- Or else we can keep the instance inside another class holder which is static and has a final static instance of the class which is instantiated. Since java ensures thread safety for class initialisation, we dont run into that issue here. This method of having an instance at class level which is initialised is called "EAGER INITIALISATION"
- Learnings : 
	- When creating a copy of mutable objects just as Map or list use Map.copOf(map) or List.copyOf(list) to get their immutable versions. 

# Structural Desing Patterns
Structural Design Patterns explain how to assemble objects and classes into a larger structure, while keeping those structures flexible and efficient.

## Adapter Design Pattern
- Allows two incompatible interfaces to interact
- So basically what we do is whatever the client needs, that method we define in an interface, and make our adapter implement that interface, And also have an instance of the adaptee, where what we do is e get the incompatible data from the adoptee convert it to the required form by the client and then return it. This way the client feels its always interacting with only compatible services via the interface of the client interface, which serves as DIP where we interact with interface instead of depending on a concrete implementation

##  Bridge Design Pattern
- **Bridge** is a structural design pattern that lets you split a large class or a set of closely related classes into two separate hierarchies—abstraction and implementation—which can be developed independently of each other.
- So basically the reasoning here is that we want to make the orthogonal scopes of development independent where the abstraction can grow independently and not create an exponential net of variation classes. We use the composition of implementation in the interface form to allow them to use the implementation via an abstraction form to avoid direct coupling.

NOTE : Difference between Adapter and Bridge since they both use composition of the implementation is that Adapter allows to incompatible interfaces to work together whereas here we are trying to allow the things (abstraction and implementation) to grow independently so the goal they are trying to achieve is different despite having a common route to achieve it.

## Composite Design Pattern
- **Composite** is a structural design pattern that lets you compose objects into tree structures and then work with these structures as if they were individual objects.
- So this design pattern is used when the logic of the application has a tree structure eg. boxes and products where a box can contain other boxes as well OR file and directory. Now suppose we wanted the size of it, it would be difficult to see what is what and then calculate. So what we do is create a common interface for both which has their common functionality say here getPrice(). The containers have a collection of this interface and they delegate the getPrice() to their contents. This way the tree is iterated without having to know how its working. The lead nodes define their functions and calculate it, and the containers keep delegating it till they get response from all the leaves and then they return the answer. This way we programme to an interface to reduce coupling and cover the tree like structure.
- The tradeOff here is that the interfaces may be incompatible or might become to general to understand what they really do. Also this support extension when they new capability supports the existing functionalities.

Learnings : 
A class instance can access private fields or methods of another object if its an instance of the same class.