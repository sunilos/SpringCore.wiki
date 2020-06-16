# applicationContex.xml

This file contains bean definitions using < bean > tag:

`<bean id="roleBean" class="com.sunilos.spring.bean.Role" />`

Bean dependencies are injected using < property > tag:

`<bean id="userBean" class="com.sunilos.spring.bean.User">`
 `<property name="role" ref="roleBean" />`
`</bean>`

It contains _component-scan_ tag to auto-discover beans annotated by @Component, @Service, @Repository, @Configure etc. 

`<context:component-scan base-package="com.sunilos.spring" />`

# AppConfig.java
This Java class contains bean configuration.  This file is made configurable using @Configure annotation.
Beans are configured in this class using @Bean annotation. 
 
# TestXMLConf.java
This is main class of the project that contains test code for XML based configuration beans.

# TestJavaConf.java
This is main class of the project that contains test code for Java-based configuration beans





  