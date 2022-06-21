## 1. What are the different data types present in C++?

*   Primitive Datatype(basic datatype). Example- char, short, int, float, long, double, bool, etc.
*   Derived datatype. Example- array, pointer, etc.
*   Enumeration. Example- enum
*   User-defined data types. Example- structure, class, etc.

## 2. What is the difference between C and C++?

<html><body>
<!--StartFragment--><section class="ibpage-article-header" id="difference-between-c-and-c++"><article class="ibpage-article"><figure class="table">

C | C++
-- | --
C is a procedure-oriented programming language. | C++ is an object-oriented programming language.
C does not support data hiding. | Data is hidden by encapsulation to ensure that data structures and operators are used as intended.
C is a subset of C++ | C++ is a superset of C.
Function and operator overloading are not supported in C | Function and operator overloading is supported in C++
Namespace features are not present in C | Namespace is used by C++, which avoids name collisions.
Functions can not be defined inside structures. | Functions can be defined inside structures.
calloc() and malloc() functions are used for memory allocation and free() function is used for memory deallocation. | new operator is used for memory allocation and deletes operator is used for memory deallocation.

</figure>
          </article>
        </section>
        <section class="ibpage-article-header" id="class-and-object-in-c++">
         </section><!--EndFragment-->
</body>
</html>

## 3. What are class and object in C++?

A class in C++ is the building block that leads to Object-Oriented programming. It is a user-defined data type, which holds its own data members and member functions, which can be accessed and used by creating an instance of that class. A C++ class is like a blueprint for an object.

An Object is an instance of a Class. When a class is defined, no memory is allocated but when it is instantiated (i.e. an object is created) memory is allocated.


## 4. What is the difference between struct and class?


<html><body>
<!--StartFragment--><p>In C++ a structure is the same as a class except for a few 
differences like security. The difference between struct and class are 
given below:</p><figure class="table">

Structure | Class
-- | --
Members of the structure are public by default. | Members of the class are private by default.
When deriving a struct from a class/struct, default access specifiers for base class/struct are public. | When deriving a class, default access specifiers are private.

</figure><!--EndFragment-->
</body>
</html>

## 5. What is operator overloading?

Operator Overloading is a very essential element to perform the operations on user-defined data types. By operator overloading we can modify the default meaning to the operators like +, -, *, /, <=, etc. 

Customizes the C++ operators for operands of user-defined types. 

In C++, we can make operators work for user-defined classes. This means C++ has the ability to provide the operators with a special meaning for a data type, this ability is known as operator overloading. For example, we can overload an operator ‘+’ in a class like String so that we can concatenate two strings by just using +. Other example classes where arithmetic operators may be overloaded are Complex Numbers, Fractional Numbers, Big Integer, etc.

**Operator s that can be overloaded**

We can overload

    Uniary operators
    Binary operators
    Special operators ( [ ], () etc)
     

**But, among them, there are some operators that canNOT be overload. They are**

    Scope resolution operator                                : :
    Member selection operator                               
    Member selection through                                   *                               
     
Pointer to member variable

    Conditional operator                                         ? :
    Sizeof operator                                             sizeof()
---
Operator that can be overloaded

    Binary Arithmetic     ->     +, -, *, /, %
    Unary Arithmetic     ->     +, -, ++, —
    Assignment     ->     =, +=,*=, /=,-=, %=
    Bit- wise      ->     & , | , << , >> , ~ , ^
    De-referencing     ->     (->)
    Dynamic memory allocation and De-allocation     ->     New, delete 
    Subscript     ->     [ ]
    Function call     ->     ()
    Logical      ->     &,  | |, !
    Relational     ->     >, < , = =, <=, >=


## 6. What is polymorphism in C++?

Polymorphism in simple means having many forms. Its behavior is different in different situations. And this occurs when we have multiple classes that are related to each other by inheritance.

. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. A real-life example of polymorphism, a person at the same time can have different characteristics. Like a man at the same time is a father, a husband, an employee. So the same person posses different behavior in different situations. This is called polymorphism. Polymorphism is considered as one of the important features of Object Oriented Programming.


In C++ polymorphism is mainly divided into two types:

*  Compile time Polymorphism
*  Runtime Polymorphism

Compile time polymorphism: This type of polymorphism is achieved by function overloading or operator overloading.

[Function Overloading](https://www.geeksforgeeks.org/function-overloading-c/): When there are multiple functions with same name but different parameters then these functions are said to be overloaded. Functions can be overloaded by change in number of arguments or/and change in type of arguments.

Runtime polymorphism: This type of polymorphism is achieved by Function Overriding.

[Function overriding](https://www.geeksforgeeks.org/override-keyword-c/) on the other hand occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.

![obraz](https://user-images.githubusercontent.com/57706343/174771731-58956ee0-b823-46d8-a2d4-f8d15ef0abba.png)

The main difference between compile-time and runtime polymorphism is provided below:
<html><body>
<!--StartFragment-->

Compile-time polymorphism | Run time polymorphism
-- | --
In this method, we would come to know at compile time which method will be called. And the call is resolved by the compiler. | In this method, we come to know at run time which method will be called. The call is not resolved by the compiler.
It provides fast execution because it is known at the compile time. | It provides slow execution compared to compile-time polymorphism because it is known at the run time.
It is achieved by function overloading and operator overloading. | It can be achieved by virtual functions and pointers.
Example - int add(int a, int b){       return a+b; } int add(int a, int b, int c){       return a+b+c; }  int main(){     cout<<add(2,3)<<endl;     cout<<add(2,3,4)<<endl;        return 0; } | Example - class A{      public:           virtual void fun(){                cout<<"base ";           } }; class B: public A{      public:           void fun(){                cout<<"derived ";           } }; int main(){      A *a=new B;      a->fun();       return 0; }

<!--EndFragment-->
</body>
</html>


## 7. Explain constructor in C++

The constructor is a member function that is executed automatically whenever an object is created. Constructors have the same name as the class of which they are members so that compiler knows that the member function is a constructor. And no return type is used for constructors.


## 8. Tell me about virtual function

Virtual function is a member function in the base class that you redefine in a derived class. A virtual function is declared using the virtual keyword. When the function is made virtual, C++ determines which function is to be invoked at the runtime based on the type of the object pointed by the base class pointer.

