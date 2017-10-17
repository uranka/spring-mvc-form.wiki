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
