# What is JavaScript?
**JavaScript** in simple terms is a scripting Object Oriented Programming language that is dynamically programmed for the development of Web applications. Its specialty is the fact that it can be used adjacent to HTML and CSS as JavaScript can implement several dynamic features that HTML and CSS cannot. Therefore with the help of JavaScript, you can add things to websites like loading screens, drop-down menus, dynamic animations, and more. All websites are built with 3 layers and JS is the third layer of web development called the "Behavior" layer which is where we test how each page interacts with one another and determine how the site reacts to the user’s actions on the page.

# What makes JavaScript different from Java?
| JavaScript | Java |
|------------|------|
| It is Interpreted | It is Compiled |
| It is dynamically programmed | It is statically programmed |
| It is used for Front-End development | It is used for Back-End development |
| It is used for the development of Web Applications | It is used to make different types of application |

# Basics of JavaScript
## Syntax of JS
The syntax of JavaScript is similar to that of Java but with slight changes as it is oriented towards the development of web applications. Unlike Python every statement in JavaScript should end with a ``;``. The compiler keeps reading all lines as one statement until it encounters a ``;`` which will lead to errors if the statements are not closed properly with a ``;``. 

````JavaScript
MenuSelect = userSelection[countUsr];
````

### Variables
The **Variables** in JavaScript are important like it is in all programming languages as part of the program as they stores values that we work on while building a web application or software. In JavaScript, variables are declared with the keyword ``let`` or ``var`` as they define if can variable can be duplicated or not.
The ``let`` keyword is used in the variable declaration, this keyword ensures that the variable cannot be redeclared and the scope of this variable will be limited as the variable cannot be used outside the ``{ }`` it was declared in 
For Example:

````JavaScript
{
    let MenuSelect = "First Option" //the scope of this variable is limited within the brackets
}
//therefore, MenuSelect cannot be used here outside the {}
````
The other keyword used in the variable declaration is ``var`` which is the opposite of ``let`` as it allows the variable to be redeclared and be used outside of the ``{ }`` they were declared in. This is mainly used if a variable needs to be reused throughout the program.
For Example:

````JavaScript
{
    var MenuSelect = "First Option" //the scope of this variable is open to be used anywhere in the program
}
//therefore, MenuSelect can be redeclared and reused outside the {}
````
### Classes
The **Classes** in JavaScript are the set of statements or blueprints of the objects. The syntax of declaring and using class is similar to the class syntax of Java but with slight variations. These classes can contain attributes that describe the object and different types of user-defined functions that the object can use to work in a program.
For Example:

````JavaScript
class BigDog extends Dog
{
	constructor(BigName , BigWeight , BigDays , BigAge)
	{
	        super(BigName , BigWeight , BigDays);
		this.BigAge = BigAge;
		
		if (this.BigAge > 9)
                {
                  BigDog.Senior = True
		}   
                else
                {    
         	  console.log("Error!!")
		}
	}
	
}
````
The class is declared with the ``class`` keyword along with the custom name of the class. One of the most important part of a class is the constructor as it declares the attributes of the class. The constructor is declared using the ``constructor()`` method. In classes, the attributes are usually referenced by the ``this.`` keyword that lets the program know which object is being referenced.

If there is a situation where we have to declare multiple classes of the same type or inherit from other classes which share similar attributes, we can use the ``super()`` function in the constructor to avoid writing the same constructor function multiple times.
For Example:
````JavaScript
constructor(BigName , BigWeight , BigDays , BigAge)
	{
	        super(BigName , BigWeight , BigDays); //here the class inherits from another class and has the same constructor , therefore using the "super" keyword 
		this.BigAge = BigAge;
        }
````
### Functions
A JavaScript program is complex and does lots of complex work and many times it will be the same set of statements that have to be repeated throughout the program, therefore in order to avoid writing the same set of statements multiple times and to avoid the program from becoming too hard to read and complex we make use of **Functions**. 
For Example:
````JavaScript 
toString()
	{
		return this.DogName + " " + this.DogWeight + " " + this.DogDays; 
	}
````

## JSON Files
JSON stands for JavaScript Object Notation which is a bridge of communications between web applications and servers. JSON uses human-readable text to share and store data. It has also become a popular alternative to XML. It is necessary as without it our web application wont be able to access or work with any database or servers on the internet.
For Example:
````JavaScript
//Working with JSON
		const resObj = JSON.parse(this.responseText);

		let name = resObj.spouses[0].name;
		
		console.log(name);
````
Here we can see that the JSON object is created that takes the ``responseText`` and communicates with the server to allow to user to work upon the variable as it stores an output taken from that server. 

## API Keys 
While using JavaScript or creating a web application we may have to access the internet and the databases of specific websites to pull information from it, but since the websites belong to private companies or are restricted. To be able to access these databases we need to have an **API Key** which is a special encrypted string that allows the transfer of data from the database to the web application. These keys can be provided or requested from the owner of the company that runs that database. 

One of the ways the company or owner ensures security and avoids the misuse of API Keys is by limiting the number of times the database can be accessed by the given API Key. The access limit can range from a one-time access key or even 500 times, it is up to the owner or company.

Fun Fact: **API** stands for **Application Programming Interface**

## XMLHttpRequest
**XMLHttpRequest(XHR)** is an object that uses the API Key to communicate with the web servers and has methods that can return, read or modify the data. In simple words, an API Key needs an XHR Object to work as it acts as the lock into which the API Key goes into, to access online servers.
 
NOTE - Some systems may have issues with declaring the XMLHttpRequest object, especially while using NodeJs. This issue can be resolved by writing the following line into the command prompt and downloading the package.
````
npm install xhr2 
````
Which is an emulator for the XMLHttpRequest object.


## EventListener
While making web applications we may have to send a request to the internet for performing some functions which is where **EventListeners** comes into play. They are interfaces with functions that wait for a request to be completed and help use that information in the web application that is being developed.
These EventListeners can be set to be triggered when the user clicks a button or clicks a mouse.

# Conclusion 
In conclusion JavaScript, like other programming languages is unique in its own way. It is one of the most useful language for developing web applications, but again like every other programming language it has its pros and cons. Some of the personal pros and cons are:
| Pros | Cons |
|------|------|
| It is useful to create unique web applications and allows the user to request and use information from the internet using special interfaces, objects, and functions | Every browser has its own compatibility, as what code might work on one browser may not be supported by another, therefore having to test it on each browser separately |
| JavaScript reduces code length and also allows for various different functions to be implemented in the website that weren't possible without JavaScript | The source code is visible by the user and can be modifies to be used for malicious intent |