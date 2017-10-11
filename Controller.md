Requests in the form of _*.do_ map to springmvcform servlet(see web.xml). Actually it is org.springframework.web.servlet.DispatcherServlet and that is the entry point for all requests.  
DispatcherServlet then finds controller class UserController and appropriate method to handle request.   
/form --user method  
/result -- processUser method  