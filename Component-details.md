# applicationContex.xml

This file contains bean definitions using < bean > tag:

`<bean id="roleBean" class="com.sunilos.spring.bean.Role" />`

Bean dependencies are injected using < property > tag:
<pre>
`<bean id="userBean" class="com.sunilos.spring.bean.User">`
 `<property name="role" ref="roleBean" />`
`</bean>`
</pre>

It contains _component-scan_ tag to auto discover beans annotated by @Component, @Service, @Repository, @Configure etc. 

`<context:component-scan base-package="com.sunilos.spring" />`

# ConfigContext.java
This Java class contains bean configuration.  This file is made configurable using @Configure annotation.
Beans are configured in this class using @Bean annotation. 
 
# TestApplicationContext
This is main class of project that contains test code of all configured beans.





  