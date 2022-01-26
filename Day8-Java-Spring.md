# Spring Framework - In par with JEE 

[Spring](https://www.cnblogs.com/wmyskxz/p/8820371.html)

Struts only support web application development.
[difference-between-spring-struts-hibernate-javaserver-faces-tape](https://stackoverflow.com/questions/2841212/what-is-the-difference-between-spring-struts-hibernate-javaserver-faces-tape)<br>
Spring is a framework for dependency-injection which is a pattern that allows to build very decoupled systems.<br>
loosely coupled framework: not making objects binding each other.<br>
**Adv**: <br>
1. make your framework versatile （通用的）- easily integrate other frameworks.<br>
2. noninvasive - even though the framework is removing, still works.<br>

modiler framework

String s1 = new String();
Object obj = new Object();
Calendar c = Calendar.getInstance();


## strategy design pattern
1. Always design to interfaces never talk to concrete classes.

2. code should be open for extension closed for modification.

3. Favour composition over inheritance

## iwc

1. programatic
2. configuration
3. annotation based

# Basic Concepts

<img src="images/springFramework.png">

## What is a Core Container 

[core container](https://www.tutorialspoint.com/spring/spring_architecture.htm)

The Core Container consists of the Core, Beans, Context, and Expression Language modules the details of which are as follows −

* The Core module provides the fundamental parts of the framework, including the IoC and Dependency Injection features.

* The Bean module provides BeanFactory, which is a sophisticated implementation of the factory pattern.

* The Context module builds on the solid base provided by the Core and Beans modules and it is a medium to access any objects defined and configured. The ApplicationContext interface is the focal point of the Context module.

* The SpEL module provides a powerful expression language for querying and manipulating an object graph at runtime.

## Introduction to IOC 
Inversion of Control (IoC) component addresses this concern by providing a formalized means of composing disparate components into a fully working application ready for use.
不是什么技术，而是一种设计思想，就是将原本在程序中手动创建对象的控制权，交由Spring框架来管理。

## Dependency Injection
### Types of DI
#### constructor
Constructor-based DI is accomplished when the container invokes a class constructor with a number of arguments, each representing a dependency on the other class.
```
public class TextEditor {
   private SpellChecker spellChecker;
   
   public TextEditor(SpellChecker spellChecker) {
      this.spellChecker = spellChecker;
   }
}
```
#### setter
Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean.

compulsory dependency  - const
optional  - setter

## Bean Scopes
The objects that form the backbone of your application and that are managed by the Spring IoC container are called beans.

1. singleton *  if you want Spring to return the same bean instance each time one is needed (default).
2. prototype * produce a new bean instance each time one is needed
3. request
4. session
5. global session

## Bean Auto wiring

The Spring container can autowire relationships between collaborating beans without using <constructor-arg> and <property> elements, which helps cut down on the amount of XML configuration you write for a big Spring-based application.

[Spring - Beans Auto-Wiring](https://www.tutorialspoint.com/spring/spring_beans_autowiring.htm)

## Spring Core Annotations

[spring-framework-annotations](https://springframework.guru/spring-framework-annotations/)


# Spring Boot

is a module 
pre defined class provided by spring
custom classes written by dev
we need to provide info about our classes to spring IOC.

```
class Employee{
 public String name;
 public String int empId;
}

@Respository
class EmployeeDB{
 @Autowired
 private JdbcTemplate jdbcTemplate;
 public boolean insertEmp(Employee emp){
  jdbcTemplate.save(emp);
}
}

@Configuration
class DBConfig{
public JbbcTemplate jdbcTemplate(DataSource dataSource){
  @Bean
  return new JdbcTemplate(dataSource);
}

@Bean
public DataSource dataSource(){
 BasicDataSource ds = new BasicDataSource();
 ds.setUrl("jdbc://mysql/localhost:3306/mydb");
 ds.setDriverClass("com.mysql.mysqlDriver");
 ds.setUserName("root");
 ds.setPwd("root");

 return ds;
}
}
```

create the application
web based
ApplicationName
| -src
| - WEB - INF(private folder)
   |- classes
   |- web.xml(deployment descriptor)
   |- lib
   |- 

#2 we have get the dependencies that are needed for the application<br>
#3 we need to set the classpath<br>
#4 we create our  classes<br>
#5 we need to configure the classes and spring based classes<br>
#6 package .jar .war .ear<br>
#7 deploy server(application server)tomcat, weblogic, websphere, jboss<br>

[springInitializr](https://start.spring.io/)

maven: like npm, all dependencies related to Java.
snapshot: under testing
group, artifact, version

bootstraping
auto configurations
boiler plate
starters
production classes

# Webservices
webservice is used for developing interoperable distributed application.

DA: 
4 gb Ram  - 1000$
2.3GHZ processor  - 2500$

1 - 10 Req

8 GB - 2000$
3.4 GHZ -3500$

100 - 10mins

100 - 8 mins

16 GB - 4000$
5.0GHZ - 10000$

100 - 7 mins

CORBA - MOM server
        scripting
        security
        JMS
        
RMI - classes
      security
      Mail

EJB - beans

Java Syntax
Java Objects
Java

.net Objects
.net

WSI
BP 1.0 Specification
JAX-RPC API
SI
Axis 1.0
oracle web logic
IBM websphere

BP 1.1
JAX-WS API
RI

Apache Axix 2
apache cfx

Resource

ProductIntventory

Java 8 features

what is Lambda Expression?
LE is a anonymous function
no name
return type
modifiers

(a, b) -> {}
a -> {
 System.out.println("lambda Expression");
 System.out.println("lambda Expression");
}

public int add(int a, int b){
  return a + b;
}

(a, b) -> a + b ;


Functional Interface
interface IAdd{
 int add(int a, int b);
}

Streams

filter
map
foreach

List<Integer> marks = new AL<Integer>();
marks.stream.filter(marks -> marks >= 40);
