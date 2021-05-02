# About SOSSprongCore repository

This repository contains an example program for Spring Core.  Spring core defines beans and registers them with an IOC container.   
IOC Container manages the life-cycle of beans and injects their dependencies.
 
# Technologies Used
1. Spring 5
1. Maven
1. Eclipse Neon 

# Configuration files
1. applicationContex.xml
1. con.sunilos.spring.AppConfig.java

# Test program
1. `com.sunilos.spring.test.TestBeanFactory`:
   Test BeanFactory container 
1. `com.sunilos.spring.test.TestXMLConf`:  
   Test ApplicationContext container 
1. `com.sunilos.spring.test.TestJavaConf`:
   Test Java based configuration 
1. `com.sunilos.spring.test.TestCollegeService`:
   Test CollegeService CRUD operations using Hibernate and Spring DAO
1. `com.sunilos.spring.test.TestUserService`
   Test UserService CRUD operations using Hibernate and Spring DAO

# Annotations Used 
1. @Bean: Instantiate and register a bean in IOC container 
1. @Component: Define a bean
1. @Service: Define a service bean 
1. @Repository: Define a DAO bean
1. @PostConstruct: Define a init life-cycle method of the bean
1. @PreDestroy: Define a destroy life-cycle method of the bean

# Configure and Run Project 
See #Import and Run project in Eclipse

Read http://www.sunilos.com/Home/java-development-environment-setup/import-an-eclipse-project#TOC-Import-Eclipse-Project-from-GitHub

