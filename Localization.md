[What is localization?](https://www.w3.org/International/questions/qa-i18n)   

DispatcherServlet delegates job to the provided locale resolvers. To initialize the locale resolver, the DispatcherServlet looks for a Spring bean named **localeResolver** in its application context. If no bean with that names exists Spring will use default bean AcceptHeaderLocaleResolver which extracts locale information from HTTP request. My application uses locale information stored in the user's session. Class SessionLocaleResolver is used.  
`<bean id="localeResolver" class="org.springframework.web.servlet.i18n.SessionLocaleResolver">   `  
`</bean>` 
  
Home page contains two links that point to two different locales (english and german). When the user clicks one of the locale links, it sets the locale name as a request parameter that triggers the **LocaleChangeInterceptor** for execution:  
`   <mvc:interceptors>`  
        `<bean id="localeChangeInterceptor"`   
              `class="org.springframework.web.servlet.i18n.LocaleChangeInterceptor">`   
            `<property name="paramName" value="lang" />`   
        `</bean>`  
    `</mvc:interceptors>`   

Links contain parameter **?lang**. Example:    
`<a href="${pageContext.request.contextPath}/form.do?lang=de_DE">German</a>`

**Spring tag library**:   
`<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>`   
is used to display message from the resource bundle. The code attribute is set to the key value that is defined in the properties file. Example:   
`<spring:message code="Username"/>`  
Value for the key Username will be read from appropriate properties file and displayed. Which file is appropriate is determined by lang parameter.
