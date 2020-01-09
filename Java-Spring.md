# Spring Framework - In par with JEE

Struts only support web application development.

- loosely coupled framework: not making objects binding each other.
adv: 
make your framework versatile - easily integrate other frameworks.
noninvasive - even though the framework is removing, still works.

modiler framework

String s1 = new String();
Object obj = new Object();
Calendar c = Calendar.getInstance();


strategy design pattern
1. Always design to interfaces never talk to concrete classes.

2. code should be open for extension closed for modification.

3. Favour composition over inheritance

iwc

1. programatic
2. configuration
3. annotation based

Types of DI

constructor
setter

compulsory dependency  - const
optional  - setter

Bean Scopes
how many objects are created and which

1. singleton *  design pattern: how to make a object to be created only once for a class. 
2. prototype *
3. request
4. session
5. global session





