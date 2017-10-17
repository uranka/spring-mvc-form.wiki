**Hibernate Validator provides validation**. Add it as Maven dependency:  
`<dependency>`  
    `<groupId>org.hibernate.validator</groupId>`  
    `<artifactId>hibernate-validator</artifactId>`  
    `<version>6.0.2.Final</version>`  
`</dependency>` 
 
**Annotate properties of User class** with @Size, @Email, @CreditCardNumber, @Pattern.  

**JSP: add error tags** to display possible errors. Set the cssErrorClass attribute to style‐sheet class formFieldError.  
`.formFieldError { background-color: #FFC; }`  
When validation fails for an input field the background color of the field will be set to yellow.  

**Controller: add @Valid User user, BindingResult result**. @Valid triggers validation of the user. BindingResult is Spring’s object that holds the result of the validation and binding and contains errors that may have occurred. The  BindingResult must come right after the model object that is validated.  

**Modify default error messages**. Set message, example for password field:  
`@Pattern(regexp = "^[a-zA-Z]\\w{3,14}$", message = "first character must be" +`  
        `" a letter and it must contain at least 4 characters and no more than 15 characters")`   

With this approach messages are hardcoded. They lack internationalization.   

Problem: @DateTimeFormat(pattern="yyyy-MM-dd") cannot check whether the date is valid date. Hibernate Validator does not provide full support for validating the java.time.LocalDate type of JDK8.  
For valid date can check whether it is in the past (@Past validation works).