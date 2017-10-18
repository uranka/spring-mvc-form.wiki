In application context configuration file (springmvcform-servlet.xml):  
`<mvc:view-controller path="/home" view-name="home" />`    

index.jsp is called for http://localhost:8080/springmvcform    
index.jsp redirects to home.jsp with  
`<c:redirect url="/home" />`


