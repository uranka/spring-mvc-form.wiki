Uploading picture using form.  
  
By default, Spring does not handle any multipart requests.  
Define a multipart resolver in the web application’s context:  
`    <bean id="multipartResolver"`
          `class="org.springframework.web.multipart.commons.CommonsMultipartResolver">`        
    `</bean>`  
Define properties of the resolver: uploadTempDir, maxUploadSize, maxInMemorySize.
