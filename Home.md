# About SOSSprongCore repository

This repository contains example program for Spring Core.  Spring core defines beans and register them with IOC container.   
IOC Container manages life-cycle of beans and inject their dependencies.
 
# Technologies Used
1. Spring 5
1. Maven
1. Eclipse Neon 

# Configuration files
1. applicationContex.xml
1. con.sunilos.spring.AppConfig.java

# Test program
1. com.sunilos.spring.test.TestBeanFactory: 
   Test BeanFactory container 
1. com.sunilos.spring.test.TestXMLConf:  
   Test ApplicationContext container 
1. com.sunilos.spring.test.TestJavaConf: 
   Test Java based configuration 
1. com.sunilos.spring.test.TestCollegeService: 
   Test CollegeService CRUD operations using Hibernate and Spring DAO

 
# Annotations Used 
@Bean 
Instantiate and register a bean in IOC container 

@Component 
Define a bean

@Service 
Define a service bean 

@Repository 
Define a DAO bean

@PostConstruct 
Define a init life-cycle method of bean

@PreDestroy 
Define a destroy life-cycle method of bean

# Configure and Run Project 
See #Import and Run project in Eclipse

Read http://www.sunilos.com/Home/java-development-environment-setup/import-an-eclipse-project#TOC-Import-Eclipse-Project-from-GitHub

