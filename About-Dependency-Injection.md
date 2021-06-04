## Definition
* Dependency Injection is a way to provide an already created class to another class.
* By doing this way the class does not need to creat the objects and they are provided for it.

## Advantages
* This is more helpful when you need to inject a testing class instead of a regular class.
* It helps us implement seperation of concerns, meaning each class has a single responsibility.
* Example, If you have a database class, you dont wanna handle network functions.

## Why we need to use the DI when we can manually do dependency injection with the help of interface 
* This is possible in small scenarios but when the inter-dependencies grows meaning a class depends on another class, another class on another class & so on.
* Manually creating a depencency graph is a tedious job, It would be really nice that there exists a system that creates the depencency graph. 
* Then we can use it on the fly. 

## DI as a solution
* That's how the dependency injection works by creating the dependencies outside.
* Then injecting to the constructors class or fields as needed.
* So the class that use it dosent know where it came from, is it from a class or a testing framework.