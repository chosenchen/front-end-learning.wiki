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


