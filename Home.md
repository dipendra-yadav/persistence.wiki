**Steps**
* starts with Maven Project
* to enable Hibernate to use its proxy model, added javassist 
* mysql RDBMS
* added PersistenceConfig 
*  created  LocalSessionFactoryBean from the hibernate4 package – which replaces the older AnnotationSessionFactoryBean from 
 the hibernate3 package. 
* added properties
* injected SessionFactory in DAO, and written Test Cases..
* using a proper connection pool instead of the dev-only Spring implementation – the DriverManagerDataSource. 
  using here the Tomcat JDBC Connection Pool:

*  In case of XML configuration
 the  XML file is bootstrapped into the Spring context using a @Configuration class:
 @Configuration
 @EnableTransactionManagement
 @ImportResource({ "classpath:persistenceConfig.xml" })
 public class PersistenceXmlConfig {
 //
}


