#### New version of CASS's PeoplePro Wiki

### People Pro - Microsoft .Net MVC Application with Entity Framework

## Before you start

Clone [this repository](https://github.com/mattmorgan6/PeoplePro)

If you are having trouble using git and github to manage this training project, work through the presentations below or ask for help.
* [What is source control?](http://slides.com/justinc/deck#/)
* [Learn You a Git](http://slides.com/justinc/learn-you-a-git#/)

## Where to start
  * Fork the repo
  * Pull the repo in Visual Studio 2019
  * Read the Deliverables
  * Pull Request after completing the project

## Deliverables 
  * MVC web application with basic crud (Create, Read, Update, and Delete) views
  * Entity framework models
  * Model metadata attributes
  * Relational database for Employees, Departments, and Buildings
  * Use of display and editor template
  * Database project
  * AJAX create and append to table for Departments or Buildings
  * Windows security
  * Testing

# Getting the Project Locally
- Install the latest .NET Core version (3.1 at time of writing).
    - Verify by running the command `dotnet --version` in a command prompt.
- Clone the project from this GitHub repo and open it in Visual Studio 2019.
- The MySQL database may not be supported on Mac

# Project Overview
The following ER diagram describes the object relationships for this project:

![ER Diagram](https://github.com/osu-cass/DotNetCoreTraining/wiki/images/ermodel.jpg)

- Begin by creating models which will be used to generate the database.
    - These models are to be added to `Data / Models`. The `Room` model has been partially created for you.

When you get to the `Person` and `Role` relationsip, notice that it is a many-to-many relationship. This means that a Person can have many Roles, and a Role can have many People, which requires an additional model in order to maintain the relationship between the two models. See [the docs](https://docs.microsoft.com/en-us/ef/core/modeling/relationships#many-to-many) to learn how to do this. You will have to modify the `PeopleProContext` class in the Dal (Data Folder) layer of the project. 

- Also note that when querying an entity from the database with related entities, such as a room with its departments, the departments are not automatically loaded with the `Find()` call. see [here](https://docs.microsoft.com/en-us/ef/core/querying/related-data#explicit-loading) for a tutorial on how to load the related entities.

### Generating a Database
The database should generate when you debug the app in visual studio.
Otherwise, open a command prompt in the `Data` directory of the project and run the following commands:
`dotnet ef --startup-project ../Web migrations add migration_v1`

`dotnet ef --startup-project ../Web database update`

### Project Requirements
- a CRUD page for each entity (Room, Department, Person, Role)

### Visual Studio Alternatives

Visual Studio is a powerful development tool, but .NET Core allows you to develop applications without it if necessary. We are going to walk through how to run your application on the command prompt. To do this, you will need to have the application in a runnable state.

## Getting Started
Press the debug button or F5 in VS 2019,
or otherwise
- Open up a command prompt and change directories to the `src` directory of your project and run `dotnet restore`.
- Change directories to `Web` and run `dotnet run`.

Your application should now be running. To access it, open a browser and navigate to `http://localhost:5000`. You can watch on the command prompt as your application receives requests.

To stop your application, press `ctrl + c` in the command prompt.





It is suggested that you use React and Typescript or Vue to complete the front end of this application.