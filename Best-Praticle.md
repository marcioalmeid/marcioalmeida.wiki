1. Define singleton beans with names same as their class or interface names
2. Place Spring bean configuration files under a folder instead of root folder
3. Give common prefixes or suffixes to Spring bean configuration files
4. Avoid using import elements within Spring XML configuration files as much as possible

***

**5. Stay away from auto wiring in XML based bean configurations**

Enable the “autowire” attribute in `<bean>`.
* no – Default, no auto wiring, set it manually via “ref” attribute
* byName – Auto wiring by property name. If the name of a bean is same as the name of other bean property, auto wire it.
* byType – Auto wiring by property data type. If data type of a bean is compatible with the data type of other bean property, auto wire it.
* constructor – byType mode in constructor argument.
* autodetect – If a default constructor is found, use “autowired by constructor”; Otherwise, use “autowire by type”
  **<http://www.springframework.org/schema/beans/spring-beans.xsd" default-autowire="**byType**">** in Bean.xml

  **Avoid  Mixing auto wiring with explicit setter or constructor injection in xml bean definitions might cause confusion**

  ...
        **@Autowired**

	**public void setPerson(Person person) {**
   ...
***

6. Always externalize bean property values with property placeholders
7. Select default version-less XSD when importing namespace definitions
8. Always place classpath prefix in resource paths
9. Create a setter method even though you use field level auto wiring
10. Create a separate service layer even though service methods barely delegate their responsibilities to corresponding DAO methods
11. Use stereotype annotations as much as possible when employing annotation driven bean configuration
12. Group handler methods according to related scenarios in different Controller beans
13. Place annotations over concrete classes and their methods instead of their interfaces
**14. Prefer throwing runtime exceptions instead of checked exceptions from service layer**
**15. Manage transactions only in the service layer**
16. Mark transactions as readOnly=true when service methods only contain queries
17. Be aware of false positives in transactional ORM integration tests
**18. Do not use DriverManagerDataSource**
19. Either use NamedParameterJdbcTemplate or JdbcTemplate for your JDBC operations
**20. Use SessionFactory and EntityManager directly in your DAO beans**
21. Summary

***

**References:**

https://examples.javacodegeeks.com/enterprise-java/spring/20-spring-framework-best-practices/

http://www.mkyong.com/spring/spring-auto-wiring-beans-in-xml/

Project Example:
https://github.com/spring-io/sagan