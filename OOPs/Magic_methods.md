What is magic methods?
     “Magic methods” (also called special methods or dunder methods) are predefined methods in a programming language that have special meaning to the interpreter. They let you define how objects behave with built-in operations like printing, adding, comparing, or accessing elements.

They’re most famously used in Python, but similar ideas exist in other languages too. 

What makes them magic ?
        They’re called “magic” because they allow you to customize the behavior of your objects in ways that feel almost magical. For example, in Python, you can define the __str__ method to control how an object is represented as a string, or the __add__ method to define how two objects are added together.
        This means you can make your objects work seamlessly with built-in operations, making your code more intuitive and easier to read. For instance, if you have a class representing a complex number, you can implement the __add__ method to allow adding two complex numbers using the + operator, just like you would with regular numbers.

Object representation:

    class Person:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Person: {self.name}"

p = Person("Alice")
print(p)  # Calls __str__()
Output:
Person: Alice
In this example, the __str__ method is defined to return a string representation of the Person object. When we print the object p, it calls the __str__ method, resulting in a more readable output.

Arithmetic operations
    class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
v1 = Vector(1, 2)
v2 = Vector(3, 4)
v3 = v1 + v2
print(v3.x, v3.y)  # Output: 4 6    
In this example, the __add__ method is defined to allow adding two Vector objects using the + operator. When we add v1 and v2, it creates a new Vector object with the sum of their x and y components.

