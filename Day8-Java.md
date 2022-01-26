**System software**
is the type of software which is the interface between application software and system. 
* Low level languages,
* without system software, system can not run. 
* general purpose software.<br>
eg: OS, Driver --C, C++

**Application software**
is the type of software which runs as per user request.
* runs on the platform which is provide by system software,
* High level languages,
* specific purpose software.<br>
eg: STS, VLC, Piant  --Java
1. standalone (JSE java standard edition)
when s/w which has to be installed before using them in the computer.<br>
eg. sts, ide, game
2. web based (JEE java enterprise edition)<br>
eg. facebook, gmail
3. mobile (JME)

# Programming Models
1. structural (function)
2. oops

## oops
1. Encapsulation
2. data Abstraction
3. Inheritance
4. Polymorphism

### Encapsulation:
process of binding variables and methods as a single entity.<br>
adv: Maintenance.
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

### Data Abstraction
the process of hiding internal details and exposing only what is needed.

#### access specifiers
1. private: is limited to the class only. Class and Interface cannot be declared as private.If a class has private constructor then you cannot create the object of that class from outside of the class.
2. protected: only accessible by the classes of the same package and the subclasses present in any package. Classes cannot be declared protected.
3. default: not mention any access modifier, is limited to the package only.
4. public: can be accessed from anywhere.

### Inheritance
acquiring members from one component to another component.<br>
variable & methods - members

#### type of inheritance: 2 types
1. inheritance : if u try to extend one class to another class - inheritance
```
class A{

}
class B extends A{

}
```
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

A --> B   (single level: only one parent and one child) <br>
A: parent class / super class / base <br>
B: child, sub<br>

A --> B --> C (multi level: one or more intermediate classes)<br>
A: parent<br>
B: intermediate classes<br>
C: child<br>

A --> C<br>
B --> C<br>
multiple not supported by java  ambiguity<br>

applicationName
-src .java
-bin commands
-lib .jar
-classes .class
-resources 

System.out.print('m1');
System.out.println('m1');

### Polymorphism
a single entity if it is exhibiting multiple behaviors.

#### method overloading: (within class or subclass)
if a method has same method declaration with different method signature.<br>
void m1(int a)<br>
void m1(int a, int b)<br>
#### method overriding: 
a method has a same method declaration and same signature.<br>
void m1(int a)<br>
void m1(int a)<br>
adv: flexibility
1. static
2. dynamic 

# Types of methods
1. concrete: both declaration and definition. void m1(){}
2. abstract: only declaration, no definition.  void m1();

# abstract class vs. interface
## abstract class: 
if a class is having both abstract methods and concrete methods. An abstract class is a class that is declared abstract — it may or may not include abstract methods.
``` 
abstract class employer{
 void m1(){}
 abstract void m2();
}

abstract class A{
  void m1(){};
  void m2(){};
}
````

## interface
similar to class. It is a collection of abstract methods. Java uses Interface to implement multiple inheritance. 
```
interface IA{
 void m1();
 void m2();
}
```
```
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
```
class and class: extends<br>
class and interface: implements<br>
interface and interface: extends<br>
```
 class A extends B, C{} // not possible
 class A implements IA, IB extends B{
 } // possible
```

# Immutability, what it means, what's the benefit, and comparison of string v string builder vs string buffer as an example
## Immutability
immutable object (unchangeable object) is an object whose state cannot be modified after it is created. <br>
benefits: <br>
thread-safe, no synchronization issue. <br>
good Map keys and Set elements. <br>

## String
string class in Java is immutable(not changed/modified).

for naming:<br>
$, _, Alphabets<br>
$path<br>
_path<br>
9path not valid<br>

two ways to declare a string: <br>
`String s1 = new String("def");`<br>
`String alphabets = "acd";`<br>

<img src="https://javatutorial.net/wp-content/uploads/2017/10/jvm-architecture.png" alt="jvm-architecture" title="jvm-architecture" width="500" />

#### classloader sub system
 memory area <br>
method Area:  store class level code <br>
Heap: store objects <br>
Java Stack: store main  <br>
PC register: will store address of next method <br>
Native Stack: native method will execute. <br>

Execution Engine<br>
JIT compiler:<br>
Interpreter:<br>

native interface<br>
Native Library<br>

#### double quote string:<br>
1.stored in method area(string constant pool) 
```
String str = "abc";  // unreferenced object/ waste object.
str = "def";
str = "abc" // check before creating an object, if there is same content, will refer to that object.
```
#### new object string:
1. stored in heap area
```
String str = new String("hello"); // unreferenced object/ waste object.
str = new String("bye");
str = new String("hello"); // create another object. immutable class.
```
## other classes help create String;
StringBuilder: nonsynchronized class; mutable <br>
StringBuffer: synchronized class; mutable<br>
```
StringBuilder sb = new StringBuilder("hello");
sb = new SB("bye");
StringBuffer sbuffer = new StringBuffer("hello");
```
When to use which one :

If a string is going to remain constant throughout the program, then use **String** class object because a String object is immutable.<br>
If a string can change (example: lots of logic and operations in the construction of the string) and will only be accessed from a single thread, using a **StringBuilder** is good enough.<br>
If a string can change, and will be accessed from multiple threads, use a **StringBuffer** because StringBuffer is synchronous so you have thread-safety.<br>

# Exception handling try-catch-finally
checked exceptions: mandatory to handle;<br>
unchecked exceptions: runtime Exception/compiler. not mandatory.<br>

try
catch
finally
throws
throw
```
try{
  code which causes an exception
}
```

## exception hierarchy
    Throwable<br>
Exception   error<br>
HeapMemoryOutofBoundError<br>
 

## final vs. finally vs. finalize
### final is a modifier, used for creating constants in Java.

class - y  final class cannot be inherited<br>
variable - y  final variable cannot be changed.<br>
methods - y<br>
blocks - n<br>
constructors - n<br>

### finally is a block.
we use finally block for closing resources.

### finalize is a method which there in Object. 
in Java, every class is a subclass of Object.

# garbage collector 
cleaning the memory within the Java

# static  - modifier

class - No <br>
variable - yes <br>
method - yes <br>

## 3 types of variables: 
1. static
2. instance
3. local
```
class A {
static int a; -static var
int b; -instance var

void m1(int a - parameters){
 int a = 10; local
}
}
```
### Default
byte 0 <br>
short 0 <br>
int 0 <br>
long 0 <br>

float 0.0<br>
double 0.0<br>
char space<br>
boolean  false<br>

static{
}

# Object class, why do we have equals() and hashCode() methods and why do we override them.
## hashCode() 
logic address, generate a code bind to the object. It returns the hashcode value as an Integer. Hashcode value is mostly used in hashing based collections like HashMap, HashSet, HashTable….etc. This method must be overridden in every class which overrides equals() method.
## equals() 
check whether two objects are equal or not. Deep Comparison


# collections 
- group of objects in a single entity

int a = 10;
int s1 = 100;

## arrays
`int[] arr = new int[1000];`<br>
1.arrays are fixed in size.
2.homogeneous
3.arrays are not having predefined data structure support

## collections Api

### collection(I)<br>
List: ArrayList, LinkedList  //duplicates are allowed. order guaranteed<br>
Set: HashSet, //duplicates are not allowed. order not guaranteed<br>

### Map(I): HashMap

# ArrayList
```
ArrayList list = new ArrayList(); //10
ArrayList list = new ArrayList(int capacity);

list.add(object);
list.remove(object);
list.isEmpty();
list.clear();
list.contains(object);
list.get(index);
```
[java SE7](https://docs.oracle.com/javase/7/docs/api/index.html?java/util/Collection.html)
**Ad: fast in search operation** <br>
**dis: slow in insertions and deletion.** <br>

# LinkedList
`LinkedList list = new LinkedList();`

## DataStructure
**Ad: fast in insertions and deletion.** <br>
**dis: slow in search operation** <br>

# HashSet
```
HashSet hs = new HashSet();
hs.add(10);
hs.add(20);
hs.add(10);
``

## DS

# Map 
if we want to store elements as key and value pair.
```
HashMap hs = new HashMap();
map.put("s1", 10);
map.put("s2", 20);
map.get(s1);
map.size();
map.containsKey("s1");
List keys = map.KeySet();
keys.iterator();

List values = map.values();
```

internal
linear chaining
quadratic probing
linear probing







