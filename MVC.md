**MVC Pattern** stands for Model-View-Controller Pattern. This pattern is used to separate application's concerns.

### CLIENT -> ### SERVER     -> ### DATABASE
### VIEW   -> ### CONTROLLER -> ### MODEL

**Model**
* Adding and retrieving items from DB
* Processing data from DB
* Speaks only with Controller

**View** 
* Html / CSS
* View represents the visualization of the data that model contains
* The only thing the user ever sees
* Listens only to the Controller. The controller tells the view what to do and the view never talks back.

**Controller** - Controller acts on both model and view. It controls the data flow into model object and updates the view whenever data changes. It keeps view and model separate.
* Every time you send a request to the server, the Controller is receiving / processing the request
* Handles all server side logic
* Takes info from user, processes it and talks to DB if needed; receives info from DB; speaks to View to explain the presentation to the viewer.