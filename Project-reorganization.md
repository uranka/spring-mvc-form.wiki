Application context configuration file is renamed and its location is changed. Application context configuration file is then split into two files: bean-config.xml and mvc-config.xml. Main file application-config.xml imports those two files.  

Properties files are moved into src/main/resources/cfg/messages folder. Basename parameter in ReloadableResourceBundleMessageSource is changed accordingly.
