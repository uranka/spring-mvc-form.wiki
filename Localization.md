[What is localization?](https://www.w3.org/International/questions/qa-i18n)   

DispatcherServlet delegates job to the provided locale resolvers. To initialize the locale resolver, the DispatcherServlet looks for a Spring bean named **localeResolver** in its application context. If no bean with that names exists Spring will use default bean AcceptHeaderLocaleResolver which extracts locale information from HTTP request. My application uses locale information stored in the user's session. Class SessionLocaleResolver is used.  
`<bean id="localeResolver" class="org.springframework.web.servlet.i18n.SessionLocaleResolver">   `  
`</bean>`


