Internationalization enables easy localization.  

Define validator in the annotation-driven tag:   
`<mvc:annotation-driven validator="vvv" />   `  

Also define   

`<bean id="messageSource"`  
`class="org.springframework.context.support.ReloadableResourceBundleMessageSource">`  
`<property name="basename" value="classpath:messages" />`  
`</bean>`  


`<bean id="vvv"`  
`class="org.springframework.validation.beanvalidation.LocalValidatorFactoryBean">`  
`<property name="validationMessageSource" ref="messageSource"/>`  
`</bean>`   

ReloadableResourceBundleMessageSource refers to a properties file that contains the messages as key/value pairs.
   
Key in the **messages.properties** file should be like this **AnnotationName.ModelAttributeName.PathName**. Example:
For the password field, which is marked with the @Pattern annotation, the key value that should be defined in the properties file will be Pattern.user.password.
   
The file messages.properties resides under the classpath of the application with the basename messages. This is default properties file. For german language create file **messages_de_DE.properties**.   
de - language code   
DE - country code   

See also [project reorganization](https://github.com/uranka/spring-mvc-form/wiki/Project-reorganization).
