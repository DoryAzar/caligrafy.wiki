> ## Requirements
+ PHP > 7.0
+ A server already installed locally
+ mySql > 5.6

## Installation
+ Pull the code from github
+ create a .env file by copying the example `cp .env.example .env`
+ Change the values in .env file to match your local or production server settings
+ run `composer install` to get all the dependencies needed
+ make the folder `/public/uploads/` readable if you intend to allow uploads in your application. You will need to run the command `sudo chmod -R 777 /public/uploads`
+ You are good to go!

## <a name="architecture">Understanding MVC Architecture

This framework is based on an Model-View-Controller architecture that separates the concerns between back-end and front-end.
Such an architecture relies on the following structures:
+ **Database**: The framework supports all the SQL databases that PDO supports. We recommend using MySql given its tight integration with PHP
+ **Model**: The model is the object representation of the main objects/entities of your application. In other words, every table in your database that represents an entity should have an equivalent model created in the framework
+ **Controller**: The controller in an MVC architecture is the logic layer that is responsible of interfacing with the database and rendering the data that will be displayed in the View
+ **View**: The view is the front-end part that is responsible of displaying a user interface with the data that the controller passes on to it

## <a name="fundamentals">Framework Fundamentals

This framework relies on several foundational concepts that are worth spending time on. A good understand of those fundamental concepts will get you up and running quicker. We will use an online catalogue of books (like Amazon) as an example throughout this documentation.

+ **Routes**: Routing is a key element to any framework. It uses the attributes of a Request to inform the application on what action needs to be taken on what object. That process of deconstructing the Request and translating them into a call to engage controllers from your application is called Routing.
For example, if you are accessing  `http://example.com/books` from your browser, this is sending a `GET` request on the `BOOK` object. In other words, this is requesting to `View a list of books`. In the absence of any other additional information, this is suggesting `View a list of ALL the books`. Relying solely on the Request gives us the intent. Routing is responsible of redirecting such a URL to the controller in your application that is/will be responsible for viewing the list of all books.

+ **Controller Actions**: Controllers are a logical grouping of actions that can be taken on an object. For every object or entity, there should be one controller. In our example, there should be one book controller and in it a group of actions that can be performed on that object (Create, Read, Update, Delete, etc.). Routing allows redirecting to a specific action in the controller. 

+ **Views**: This framework uses Pug to render Views. Pug is a solid library that dynamically renders HTML content. You could learn more about Pug (or Phug the PHP equivalent) [here](https://www.phug-lang.com/)

+ **API & JSON**: This framework is relies on a REST-API fundamentals. Every route that is created could either be accessed from your HTML application or from an API Request. 

+ **Models**: In this framework Models are meant to be an object representation of all objects/entities that define your application. In our example, books need to be represented by Book model. Every Model has a table associated to it in the database. Unlike other frameworks, this framework does not implicitly associate a Model with a table (like Laravel for example). Every Model needs to be explicitly associated with a table. That gives the flexibility of separating terminology concerns between database tables and their object representations in the framework. However, all the required table columns that have no default values need to be represented in the Model. 
Pivot tables (or many-to-many database tables) don't need to be created in the database nor represented in the Model. This framework creates these tables from the moment a many-to-many relationship is defined between Models (more on this later).

+ **Relationships**: This framework supports one-to-one, one-to-many and many-to-many relationships between models in both directions. Each relationship is defined as part of the Model. For example, if books and publishers are two models in our example and one book has many publishers then the a one-to-one relationship needs to be defined in the Book Model (hasOne relationship). Similarly, the database needs to have a foreign key in the Book table that references the id in the Publisher table. For this to happen smoothly, a naming convention needs to be followed.

+ **Naming conventions**: This framework does not put constraints on the naming conventions as much as other frameworks. The only naming convention is around the table keys in the database.
    1. id: Every table must have `id` as its primary key no matter what the table name is. It is therefore recommended to avoid naming primary keys `book_id` or `bookId`. The primary key must always be `id` and cannot be overridden.
    2. Foreign keys: the foreign keys in the database should be of the format `modelname_id`. Notice that the foreign key takes the name of the Model and NOT the name of the table in the database. The foreign keys name could be overridden if need be.
    3. Pivot table naming: the framework takes care of creating the pivot tables for your convenience. The pivot table will be named depending on which model the many-to-many (belongsToMany relationship) has been called from first.

+ **Validation**: Input validation is key to any application. This framework integrates a third-party GUMP - a very solid library - to validate all types of inputs. The validation module is capable to do 2 things: 1) Validating inputs of all types based on easy-to-define  rules 2) Provide easy ways to filter data and format it based easy-to-define rules. You could learn more about GUMP [here](https://github.com/Wixel/GUMP)


## <a name="filestructure"></a>File Structure

Understanding the framework file structure is key to understanding how to plan your development project.
There are 5 main folders in the structure that you should be aware of:
1. */application*: This is where most of your application logic should go. In this folder is where you should create the routes, models, views and controllers. You can create any classes and structure them freely in this folder without worrying about requiring them or including them. This folder has 4 subfolders (models, views, controllers and config). The config folder is where the routes are defined.
2. */framework*: This is the underlying code for the framework. For novice programmers, you will very rarely need to change anything in this folder. However, if you need to change the way the framework operates, then this is where it can be done.
3. */public*: This is where your application client-side code should go. All your scripts, stylesheets and any other resource that needs to be publicly accessible will reside in this folder. For example, any javascript or css that you need to reference from your Views (residing in application) will need to be in the public folder. Similarly, if your application supports uploading files, all uploaded files will live in the `/public/uploads` folder.
4. */tests*: This is the folder that you could use for unit testing. Any test logic that you need to create will reside in this folder.
5. */vendor*: The vendor folder contains all the third-party libraries that this framework depends on.


<br/><br/>

> [Next Section: Learn about Routes](https://github.com/DoryAzar/mvc/wiki/Routing)