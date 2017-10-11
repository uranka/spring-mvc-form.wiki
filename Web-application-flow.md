DispatcherServlet receives all requests. DispatcherServlet asks HandlerMapping to find controller associated with the given request. Request is then transfered to that controller.   
Controller executes appropriate methods and returns model object and view as a string back to the DispatcherServlet.   
DispatcherServlet asks ViewResolver to get the actual view page.   
DispatcherServlet passes the Model object to the View page to display the result.  
  

[[/images/JSPs.PNG|JSPs]]