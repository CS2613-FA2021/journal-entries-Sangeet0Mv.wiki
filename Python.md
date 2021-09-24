## What is Python ?
**Python** is an Object Oriented Programming language that is used to build and manage various websites and software. It is a language that is made in a more user friendly manner than most other programming languages as it focuses on using basic English syntax for writing the code hence increasing readability. It is also one of the languages used in the commerce stream for finance related programs due its ease of use and reduced cost of maintenance. The large scale uses even include Data Analytics and Machine Learning   

## What makes Python different from languages like Java ?
| Python | Java |
|--------|------|
|  1)  Python is interpreted and dynamically typed   |  1)  Java is complied and statically typed |
|  2)  Python focuses on readability and ease of use |  2)  Java focuses on runtime speed and ease of debugging | 
|  3)  Python is easier to learn but slower at runtime | 3) Java is more complex but faster during runtime |

# Getting started with Python
## Syntax
The syntax of Python is similar to the syntax of other Object Oriented Programming languages but with slight changes to make it easier for the users to learn and understand. These are the important syntax of Python
### Data Types
The data types define what type of data can be or is stored in a variable. Some of the common data types in python are 
````python
int
 
char

string 

float 

double
````
### Variables
Variables are one of the most important part of a program. In most programming languages while declaring a variable we have to assign the data type as well , but in Python the variable gets the data type assigned depending on the first value assigned to it.
For Example : 
````python
x  #is the variable here without a data type
x = 5  #now the variable gets the integer data type 
x = "Hello"  #now the variable gets the string data type
````
### Classes and Objects
A Class is a collection of operations and statements that define and help create an outline for a certain object. Objects are instances of a class that can be used to call the functions of that particular class. 
For Example : 
````python
class Dog:
    def __init__(dog , DogName , DogWeight , DogDays)
    
        dog.DogName = DogName
        dog.DogWeight = DogWeight
        dog.DogDays = DogDays
        
    def toString()
    
        print("Name: " + dog.DogName + " " + "| Weight: " + dog.DogWeight + " " + "| Days: " + dog.DogDays)
`````
Here we can see that ````class Dog:```` is the line to declare a class and we declared a class called Dog and we can add attributes like instance variables to it if we want.
Once a class has been declared we need to have a Constructor. A Constructor is what gives values to the basic attributes in a class, it is a fundamental function in a class. 
For Example :
````python
 def __init__(dog , DogName , DogWeight , DogDays)
    
        dog.DogName = DogName
        dog.DogWeight = DogWeight
        dog.DogDays = DogDays
````
Here ````def __init___()```` is the Constructor function to which can have parameters and arguments can be passed to it to assign values to the instance variables of the class. The ````dog```` in ````dog.DogName```` is a reference to the current instances of the class , it can have any name and one common and easy to remember name developers tend to give is ````self````.

### Functions
A Function is a set of statements, a block of code that only runs when it is called. It is reusable and used to perform a certain operation when it's called.
For Example : 
````python
def toString()
    
        print("Name: " + dog.DogName + " " + "| Weight: " + dog.DogWeight + " " + "| Days: " + dog.DogDays)
````
From this example it is known that the statement above is a function given the name ````toString()```` while ````()```` is left empty, which is the space where we can add parameters which can take arguments(Values from the user or program) to be used in the function or can be left empty as seen in the ````toString````function. As seen from the set of statements inside the function deceleration the role of this function is to print the items given within the ````print(" ")```` statement as a string. Therefore we can make n number of functions in a class to do n number of operations.

```` FUN FACT : The Constructor is also a Function !!````

### Conditional Statements