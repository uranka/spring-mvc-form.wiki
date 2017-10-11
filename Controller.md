Requests in the form of _*.do_ map to springmvcform servlet (see [web.xml](https://github.com/uranka/spring-mvc-form/wiki/Deployment-descriptor-file)). Actually it is org.springframework.web.servlet.DispatcherServlet and that is the entry point for all requests.  
DispatcherServlet then finds controller class UserController and appropriate method to handle request.   
/form --user method  
/result -- processUser method  
     
`@RequestMapping(value = "/form")`   
    `public String user(Model model) {`  
sends empty user to the form, array of genders and array of countries.   
It returns view name userForm   

 `@RequestMapping(value = "/result")  `
    `public String processUser(Model model, User user, HttpServletRequest request) throws IOException {`  
reads all data about user that are sent through the form, determines picture size, original name of the picture file and if the picture is not empty saves it into directory root directory + userPictures.  
It returns view name userResult.