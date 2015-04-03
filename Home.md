**Question 1**


The class that gets called is startup.

The method is ConfigureAuth

> The class and the method you mentioned are part of the application load process. That will happen before it can display the first page. The first page displayed is the default page, which is represented by the HomeController class, in the Index method.

******Question 2******

The port running my application is  localhost at port #51373


Question 3

The method called when clicking about is ActionResult About ()

The method called when clicking Contacts is ActionResult Contact()

**Adding Controller Lab**

Question 1

The Default Route is to send to account for when the url does not contain a action, ID or Parameter.

Qustion 2

The defalut Controller in this application is home and index.

Question 3

The two ways are the route path and the query string

**ADDING A VIEW LAB**

Question 1

A shared View is something that is the same on all the pages therefore we only write the code once and all the other views pull from it. Can this be called inheritance?

Question 2

ViewBag is a class or dictionary

Question 3

The @Html generates html. The ActionLink method creates a link back to my actual code.

**Adding a Model**

Question 1
A DBContext is a base class in the Entity Framework. DBContext<Movie> says handel getting, storing and updating the class Movie in the database

Question 2
The {get; set;}syntax in this instance allows the program to go into the database and modify the five properties of the class Movie. 

The DbSet<Movie> Movies { get; set; } code says I am setting a generic database called movie and I am creating a list from the five properties that I set.

Configuring Databases

Question 1

It finds it to because it has the same name

Question 2

???????? Could you answer this now after we've discussed it a few times?

Question 3

??????????

Scaffolding Controllers

Question 1

The file that handels validation is controller\moviesControllers

Question 2
@foreach (var item in Model)

Question 3

My database is in the AppData folder

Understanding Scaffolding Controllers

Question 1

Find is the verb used to load my Edit form

Question 2

Post is the HTTP verb used to store updates

Question 3

Antiforgery
ValidationMesssage
ActionResult
ValidateAntiforgeryMessage

 Adding Search

Question 1
The Search function uses a Get. The reason is that a POST cannot return to the url and get can

Question 2

The controller filters by genre and title

Question 3
The controller knows because the filter button is hit.

Migrations and Seeding Lesson 9

Question 1
The method is Seed

Question 2
The it is important because the records will not match and you get an error. **Not so sure os this answer**

Question 3
The two methods are Up and Down

Lab 10

Question 1
Edit Action method

Question 2

httpPost sends the input to ModelStateIsValid and this checks if the input is valid

Question 3
@Html.EditorFor
@Html.ValidationMessage

Lab 11

Question 1

The application returns a Bad request error

Question 2

It confirms with ValidateAntiForgeryToken 

Question 3

To create an Action Method whose name does not match the Action URL is to artifically change the signature of the post method to include some unused parameter.

