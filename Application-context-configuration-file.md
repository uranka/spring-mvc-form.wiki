Application context configuration file is springmvcform-servlet.xml.  
`<context:component-scan base-package="com.jelena.springform" />` tag states that all the beans that reside under the package com.jelena.springform will be registered to the application context automatically.  
`<context:annotation‐config/>` tag activates the annotations that are defined in the beans   

Default implementation class for resolving views is org.springframework.web.servlet.view.InternalResourceViewResolver. It provides prefix and suffix properties. View name set by the handler method will be prefixed and suffixed by these properties values.   
`<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">`  
  `<property name="prefix" value="/WEB-INF/jsp/" />`  
  `<property name="suffix" value=".jsp" />`  
`</bean>`   
Place all the view files in a folder under the WEB‐INF folder to prevent direct access of the pages via URL.  
multipartResolver bean is neccessary for uploading files.   

See also [project reorganization](https://github.com/uranka/spring-mvc-form/wiki/Project-reorganization).