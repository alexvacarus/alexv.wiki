### **Two-Tier Architecture:** 
The two-tier is based on Client Server architecture. The two-tier architecture is like client server application. The direct communication takes place between client and server. There is no intermediate between client and server. Because of tight coupling a 2 tiered application will run faster.
1. Client Application (Client Tier)
2. Database (Data Tier)

**Advantages:**
1. Easy to maintain and modification is bit easy.
2. Communication is faster.

**Disadvantages:**
1. In two tier architecture application performance will be degrade upon increasing the users.
2. Cost-ineffective.

![Two Tier Architecture](https://qph.fs.quoracdn.net/main-qimg-a7c8ad3a0762dd384604feaed2fc95b3)

***

### **Three-Tier Architecture :** 
Three-tier architecture typically comprise a presentation tier, a business or data access tier, and a data tier. Three layers in the three tier architecture are as follows:

1. Client layer
2. Business layer
3. Data layer

![](https://dzone.com/storage/temp/3794443-dig-1.png)

**Client layer**: Represents Web browser, a Java or other application, Applet, WAP phone etc. The client tier makes requests to the Web server who will be serving the request by either returning static content if it is present in the Web server or forwards the request to either Servlet or JSP in the application server for either static or dynamic content. 
 
**Business layer**: This layer provides the business services. This tier contains the business logic and the business data. All the business logic like validation of data, calculations, data insertion etc.  Are centralized into this tier as opposed to 2-tier systems where the business logic is scattered between the front end and the backend. The benefit of having a centralized business tier is that same business logic can support different types of clients like browser, WAP (Wireless Application Protocol) client, other standalone applications written in Java, C++, C# etc. This acts as an interface between Client layer and Data Access Layer. This layer is also called the intermediary layer helps to make communication faster between client and data layer.

**Data layer**: This layer is the external resource such as a database, ERP system, Mainframe system etc. responsible for storing the data. This tier is also known as Data Tier. Data Access Layer contains methods to connect with database or other data source and to perform insert, update, delete, get data from data source based on our input data.

**Advantages**
1.    High performance, lightweight persistent objects.
2.    Scalability – Each tier can scale horizontally.
3.    Performance – Because the Presentation tier can cache requests, network utilization is minimized, and the load is reduced on the Application and Data tiers.
4.    Better Re-usability.
5.    Improve Data Integrity.
6.    Improved Security – Client is not direct access to database.
7.    Forced separation of user interface logic and business logic.
8.    Business logic sits on small number of centralized machines (may be just one).
9.    Easy to maintain, to manage, to scale, loosely coupled etc.

**Disadvantages**
1.    Increase Complexity/Effort

[https://cloud.fas-consulting.de/drupal/news/javaee-vs-spring-framework](javaee-vs-spring-framework)
