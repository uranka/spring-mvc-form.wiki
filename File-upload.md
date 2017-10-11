Uploading picture using form.  
  
By default, Spring does not handle any multipart requests.  
Define a **multipart resolver** in the web application’s context:  
`    <bean id="multipartResolver"`
          `class="org.springframework.web.multipart.commons.CommonsMultipartResolver">`        
    `</bean>`  
Define properties of the resolver: uploadTempDir, maxUploadSize, maxInMemorySize.  

To use CommonsMultipartResolver add dependency to pom.xml file  
`<dependency>`  
`<groupId>commons-fileupload</groupId>`  
`<artifactId>commons-fileupload</artifactId>`  
`<version>1.3.3</version>`  
`</dependency>`   

In the form use **input type file** `<mvc:input type="file"/>` and **set enctype attribute to multipart/form-data**:   
`<mvc:form modelAttribute="user" action="result.do" enctype="multipart/form-data">`


