system s/w - C
OS, Driver

application s/w
STS, VLC, Piant
1. standalone (JSE java standard edition)
when s/w which has to be installed before using them in the computer.
eg. sts, ide
2. web based (JEE java enterprise edition)
facebook, gmail

3. mobile (JME)

Programming Models:
1. structural (function)
2. oops

oops
1. Encapsulation
2. data Abstraction
3. Inheritance
4. Polymorphism

1. Encapsulation:
process of binding variables and methods as a single entity.
class
adv:
Maintenance.
```
class A {
int a;
int b;

void m1(){}
void m2(){}

}
```
syntax:
datatype variableName;
returntype methodName(){}
byte, short, int, long
10
10.0 -not a integer

2. data Abstraction
the process of hiding internal details and exposing only what is needed.

access specifiers
1. private
2. protected
3. default
4. public

3.inheritance
acquiring members from one component to another component.
class A
variable & methods - members
class B
type of inheritance: 2 types
1. inheritance : if u try to extend one class to another class - inheritance
class A{

}
class B extends A{

}

2. composition
```
class A{

}

class B{
A a = new A();
}
```
1. single level
2. multi level
3. multiple

A --> B   (single level: only one parent and one child)
A: parent class / super class / base 
B: child, sub

A --> B --> C (multi level: one or more intermediate classes)
A: parent
B: intermediate classes
C: child

A --> C
B --> C
multiple not supported by java  ambiguity

applicationName
-src .java
-bin commands
-lib .jar
-classes .class
-resources 

System.out.print('m1');
System.out.println('m1');

4.Polymorphism
a single entity if it is exhibiting multiple behaviors.

1. method overloading: (within class or subclass)
if a method has same method declaration with different method signature.
void m1(int a)
void m1(int a, int b)
2. method overriding: 
a method has a same method declaration and  same signature.
void m1(int a)
void m1(int a)


adv: flexibility
1. static
2. dynamic 

types of methods
1. concrete: both declaration and definition. void m1(){}
2. abstract method: only declaration, no definition.  void m1();

abstract class: if a class is having both abstract methods and concrete methods.  
abstract class employer{
 void m1(){}
 abstract void m2();
}

interface
can only have abstract methods.
interface IA{
 void m1();
 void m2();
}

interface IA{

  public static final int i = 10;// final cannot be changed/reassigned/modified.

  public abstract void m1();
  public abstract void m2();

}

class Aimpl implements IA{
public void m1(){
System.out.println("m1 from Aimpl");
}
public void m2(){
}
}

class and class: extends
class and interface: implements
interface and interface: extends


class A extends B, C{} // not possible
class A implements IA, IB extends B{
} // possible

abstract class A{
  void m1(){};
  void m2(){};
}

string
string in Java is immutable(not changed/modified).
$, _, Alphabets
$path
_path
9path not valid

String s1 = new String("def");
alphabets = "acd";

int
class int

classloader sub system

memory area
method Area:  store class level code
Heap: store objects
Java Stack: store main 
PC register: will store address of next method
Native Stack: native method will execute.

Execution Engine
JIT compiler:
Interpreter:

native interface

Native Library

string:
1.stored in method area(string constant pool) 

String str = "abc";  // unreferenced object/ waste object.
str = "def";
str = "abc" // check before creating an object, if there is same content, will refer to that object.

new:
1. stored in heap area

String str = new String("hello"); // unreferenced object/ waste object.
str = new String("bye");
str = new String("hello"); // create another object. immutable class.

other classes help create String;
StringBuilder: nonsynchronized class; mutable
StringBuffer: synchronized class; mutable

StringBuilder sb = new StringBuilder("hello");
sb = new SB("bye");
StringBuffer sbuffer = new StringBuffer("hello");

Exception:

checked exceptions: mandatory to handle;
unchecked exceptions: runtime Exception/compiler. not mandatory.

try
catch
finally
throws
throw

try{
  code which causes an exception
}

exception hierarchy
    Throwable
Exception   error
HeapMemoryOutofBoundError
 

final vs. finally vs. finalize
final is a modifier. 
used for creating constants in Java.

class - y  final class cannot be inherited
variable - y  final variable cannot be changed.
methods - y
blocks - n
constructors - n

finally is a block.
we use finally block for closing resources.

finalize is a method which there in Object. 
in Java, every class is a subclass of Object.

garbage collector 
cleaning the memory within the Java

static




