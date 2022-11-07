## Spring Annotations
In most typical applications, we have distinct layers like data access, presentation, service, business, etc.

And, in each layer, we have various beans. Simply put, to detect them automatically,  Spring uses classpath scanning annotations.

Then, it registers each bean in the ApplicationContext.

Here's a quick overview of a few of these annotations:
* @Component is a generic stereotype for any Spring-managed component
* @Service annotates classes at the service layer
* @Repository annotates classes at the persistence layer, which will act as a database repository

***
### @Autowired
* This annotation allows Spring to resolve and inject collaborating beans into your bean.
* Can be used to autowire bean on the setter method, constructor, a property or methods.

***
### Difference @Component / @Configuration + @Bean
* @Bean is used to explicitly declare a single bean, rather than letting Spring do it automatically. It decouples the declaration of the bean from the class definition, and lets you create and configure beans exactly as you want.

***
### @Configuration 
* Indicates that a class declares one or more @Bean methods and may be processed by the Spring container to generate bean definitions and service requests for those beans at runtime

***
### @Component
* Spring Component annotation is used to denote a class as Component. 
* It means that Spring framework will autodetect these classes for dependency injection when annotation-based configuration and classpath scanning is used. 
* Spring only pick up and registers beans with @Component  and doesn't look for @Service and @Repository in general.
* They are registered in ApplicationContext because they themselves are annotated with @Component.

***
### @Controller
* Mostly used with web applications or REST web services to specify that the class is a front controller and responsible to handle user request and return appropriate response.
* @Controller is typically used in combination with a @RequestMapping annotation used on request handling methods.

***
### @Primary
* We use @Primary to give higher preference to a bean when there are multiple beans of the same type.

***
### @Prototype - SCOPE
* Scopes a single bean definition to any number of object instances.

***
### @Qualifier
* There may be a situation when you create more than one bean of the same ype and want to wire only one of them with a property, in such case you can use @Qualifier annotation along with @Autowired to remove the confusion by specifying which exact bean will be wired.

***
### @Repository
* @Repository annotates classes at the persistence layer, which will act as a database repository
* @Repository’s job is to catch persistence specific exceptions and rethrow them as one of Spring’s unified unchecked exception.
* This annotation indicates that the class deals with CRUD operations, usually it’s used with DAO implementations that deal with database tables.

***
### @Required
* The affected bean property must be populated at configuration time, through an explicit property value in bean definition or through autowiring.

***
### @RestController
* @RestController is a specialized version of the controller. It includes the @Controller and @ResponseBody annotations and as a result, simplifies the controller implementation.

***
### @Service
* @Service annotates classes at the service layer
* We mark beans with @Service to indicate that it's holding the business logic. So there's no any other specialty except using it in the service layer.

***
### @Session - SCOPE
* Scopes a single bean definition to the lifecycle of a HTTP Session. Only valid in the context of a web-aware Spring ApplicationContext.

***
### @Singleton - SCOPE
* Scopes a single bean definition to a single object instance per Spring IoC container.
