* In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. 

* A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container.

* Simply put, Inversion of Control, or IoC for short, is a process in which an object defines its dependencies without creating them. This object delegates the job of constructing such dependencies to an IoC container.

* Normally, we create objects with their classes' constructors

* Instead of constructing dependencies by itself, an object can retrieve its dependencies from an IoC container. All we need to do is to provide the container with appropriate configuration metadata.


## Types of Enterprise Java Bean

* Session Bean

Session bean contains business logic that can be invoked by local, remote or webservice client.

* Message Driven Bean

Like Session Bean, it contains the business logic but it is invoked by passing message.

* Entity Bean

It encapsulates the state that can be persisted in the database. It is deprecated. Now, it is replaced with JPA (Java Persistent API).