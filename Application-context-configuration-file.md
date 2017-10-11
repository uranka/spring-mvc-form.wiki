Application context configuration file is springmvcform-servlet.xml.  
`<context:component-scan base-package="com.jelena.springform" />` tag states that all the beans that reside under the package com.jelena.springform will be registered to the application context automatically.  
`<context:annotation‐config/>` tag activates the annotations that are defined in the beans