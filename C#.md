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
En method er et stykke kode som kun kører når det bliver kaldt. Det bliver kaldt ved at skrive navnet på metoden og så (); Methods kan man bruge flere gange
Main er en method. Methods bruges til at definere kode en gang istedet for flere.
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
En constuctor er en speciel metode som bruges til at initialisere objekter. Det gode ved en constructor er at når et objekt bliver lavet bliver den automatisk kaldt. 
## Access Modifiers
```c#
private | The code is only accessible within the same class
protected | The code is accessible within the same class, or in a class that is inherited from that class. You will learn more about inheritance in a later chapter
internal | The code is only accessible within its own assembly, but not from another assembly. You will learn more about this in a later chapter

public	The code is accessible for all classes
private	The code is only accessible within the same class
protected	The code is accessible within the same class, or in a class that is inherited from that class.
```
