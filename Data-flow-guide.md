Here i will briefly explain pipeline of creating new Data Layer entities and connecting them to components. I encourage you to first go to server and loot at resources starting from MVC stackoverflow question.

You are welcome to just go to code and look at implementation of Task component (resources/Task.fxml, controllers/TaskController.java, components/TaskComponent.java, data_access/TaskRepository.java). Or you can read this guide and then take a look at Task example.

## Data layer
First of all we need some way to exchange data between application(component controllers). We are going to use DAO and Repository patterns for sake of learning(see links in resources). You dont have to worry about DAO for now since its used inside Repository.

### How to use repository
So to be able to get data for some class in data model you need to check if "'Class'Repository"(Ex. TaskRepository) class already exists and just use it.

Our repository follows CRUD (**CREATE, READ, UPDATE and DELETE**). So every one of them has 5 methods right now, 4 to implement each of CRUD methods and one additional to get all data of type.

### How to create new repository
If repository "'Class'Repository" doesnt exist you have to create one. But dont worry its super simple. 

 1. Create new class and name it "'Class'Repository" where 'Class' is a class from data model that you want to get from database.
 2. Inherit created class form Repository interface
 3. Implement 5 methods.(you dont have to connect with DB just put some necessary studs required for testing)

You created Repository!

## UI layer
UI and logic within it is a mess rn because I havent thought through it. So most of the logic is on you <3.

### Create new component
To create new page or component you need to create 3 files. Where 'Component' is particular name you want to name your component.
 1. resources/Component.fxml (Ex. Task.fxml) - is a UI of a component. You can create and edit it using Scene builder application. You also have to link it to controller class (2 point in this list)
 2. controllers/ComponentController.java (Ex. TaskController.java) - is a class responsible for logic and changing data in the .fxml file while runtime.
 3. components/ComponentComponent.java (Ex. TaskComponent.java) is responsible for creating and initializing 2 files mentioned above.

i got tired will add more stuff to this section later

### Use Repository with logic

Now the most fun part, we will make component get data from DB and set it to UI.

To exchange data with DB just create a new instance of 'Class'Repository and call its methods. Its as simple as that. You can create it in both Controller class or Component class depending on your requirements.