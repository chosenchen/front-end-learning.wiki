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


Spring Boot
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

#2 we have get the dependencies that are needed for the application
#3 we need to set the classpath
#4 we create our  classes
#5 we need to configure the classes and spring based classes
#6 package .jar .war .ear
#7 deploy server(application server)tomcat, weblogic, websphere, jboss

[springInitializr](https://start.spring.io/)

maven: like npm, all dependencies related to Java.
snapshot: under testing
group, artifact, version

bootstraping
auto configurations
boiler plate
starters
production classes

