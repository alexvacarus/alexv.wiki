* In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. 

* A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container.

* Simply put, Inversion of Control, or IoC for short, is a process in which an object defines its dependencies without creating them. This object delegates the job of constructing such dependencies to an IoC container.

* Normally, we create objects with their classes' constructors

* Instead of constructing dependencies by itself, an object can retrieve its dependencies from an IoC container. All we need to do is to provide the container with appropriate configuration metadata.

* First off, let's decorate the Company class with the @Component annotation
* Then create the @Configurtion class

* The configuration class produces a bean of type Address. It also carries the @ComponentScan annotation, which instructs the container to looks for beans in the package containing the Company class.

* When a Spring IoC container constructs objects of those types, all the objects are called Spring beans as they are managed by the IoC container.