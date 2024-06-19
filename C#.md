# Methods, Classes etc

## Classes
```c#
public class Car 
{
  string color = "red";
}
```
I C# fungerer en class ligesom et blueprint eller template til objects, og det er en fundamental rolle i at at definere strukturen og opførslen af objekterne som man laver med den.
## Methods
```c#
static void MyMethod() 
{
  Console.WriteLine("I just got executed!");
}

static void Main(string[] args)
{
  MyMethod();
}

```
## Constructors
```c#
// Create a Car class
class Car
{
  public string model;  // Create a field

  // Create a class constructor for the Car class
  public Car()
  {
    model = "Mustang"; // Set the initial value for model
  }

  static void Main(string[] args)
  {
    Car Ford = new Car();  // Create an object of the Car Class (this will call the constructor)
    Console.WriteLine(Ford.model);  // Print the value of model
  }
}
```
## Access Modifiers

## Properties