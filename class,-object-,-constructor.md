class and object:

A class is a blueprint of objects. 
we can create many objects from a class.

# # **Python Class**
We use the **class** keyword to create a class in Python. For example,

variables inside the class with default values "" and 0 respectively.
Note: The variables inside a class are called **attributes**.

1.idly mould is a class. idly is an object.
2.Bank Account Holder is a class. 
**Attributes** are First Name, Last Name, Date of Birth, Profession, Address etc. 
**Methods** can be "Change of address", "Change of Profession", " Change of last name" etc. "Change of last name" is generally applicable to women when they change their last name after marriage
3.Dog is a class.
 Attributes are Breed, Number of legs, Size, Age, Color etc.
 Methods can be Eat, Sleep, Sit, Bark, Run etc.

Syntax:

class classname:

    '''documentation string'''
    class_suite

Documentation string: represent a description of the class. It is optional.
class_suite: class suite contains component statements, variables, methods, functions, attributes.


### Python Objects:

An object is called an instance of a class. For example, suppose Bike is a class then we can create objects like bike1, bike2, etc from the class.
Here's the syntax to create an object.

Object
The physical existence of a class is nothing but an object. In other words, the object is an entity that has a state and behavior.

Therefore, an object (instance) is an instantiation of a class. So, when class is defined, only the description for the object is defined. Therefore, no memory or storage is allocated.

Syntax:

reference_variable = classname()
The example for object of parrot class can be:

obj = Parrot()
Here, obj is an object of class Parrot.

Suppose we have details of parrots. Now, we are going to show how to build the class and objects of parrots.

p = Person()
print(p)

objectName = ClassName() 

Creating Class and Object in Python

class Student:
    """This is student class with data"""    
    def learn(self):    # A sample method
        print("Welcome to Dr. Milaan Parmar's class on Python Programming")

stud = Student()        # creating object
stud.learn()            # Calling method

# Output: Welcome to Dr. Milaan Parmar's class on Python Programming

   



In python, we can create a class using the keyword **class**. Method of class can be defined by keyword **def**. It is similar to a normal function but it is defined within a class and is a function of class. The first parameter in the definition of a method is always **self** and method is called without the parameter self.

### Python Constructors:

Constructor is a special method. which initializes or activates the attributes or properties of the class for a object. Use keyword **__init__** to create a method for constructor. self represents that object which inherits those properties.
Objects are instances of a class. Words 'instance' and 'object' are used interchangeably. The process of creating an object of a class is called instantiation.

In the following example, we are asking user to input values. __init__ is called when ever an object of the class is constructed.

class person:#class
        def __init__(self,firstname,lastname):#constructor
            self.first = firstname
            self.last = lastname

# object myname = person("Deepanshu","Bhalla")
print(myname.last)