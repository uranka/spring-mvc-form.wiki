Form retrieves data from user.   
Spring MVC provides form handling with its custom form tag library. Definition of form tag library is added on every page that uses it:   
`<%@ taglib prefix="mvc" uri="http://www.springframework.org/tags/form" %>`   
Data in the form are automatically bound to Form-backing object. The main element that enables binding is path attribute. Path attribute refers to the property of the class.  
`<mvc:input path="username" /> `  path refers to the username property of the User class.
