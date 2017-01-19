Done: Create a schema.xml (or doctrine/[entity name].yml) file(s) for the db.
Generate entities from yml to model.php

Done: Create RESTful Endpoints - A service to mark items as sold or pre-order
e.g 	getDealersData(List of Magazines or List of Books)
{ returns object->marked list,
}

Done: Function: Expects a list of either magazines or books as an argument and sets a rebate for those.
Return a reduced set of Magazines or books
Calculate the rebate based on input
Store the updated list in DB

Done: Function: Creates prices from "rounded" Euro prices, parameter is to be set / passed in console.
e.g 4.99 EUR out of 5.00 EUR (rounded)
e.g turn prices like 5.10 EUR into 4.99 (or 4.39 into 3.99 etc.)

Done : Restful Service: To retrieve the average prices of books or magazines

Done: Restful Service: To retrieve books and magazines from the dealers condition is to design the or have the actual SQL (no JPA container)

Done : For Jquery View:Function that retrieves a list of book dealers via AJAX from the DB (using a RESTful API).

Frontend : To make the app modular and keep Angular modules in sync with Symfony bundles.
Deeper implementation with your symfony project, We can compile AngularJS using Assetic's filters, and gain performance in page loading.
Filters for Assetic added here with FrontendBundle in which AngularJs rendered as a bundle
RESTEnabled Services
Serializer Bundle
Nemio Bundle for CORS enabled message communication.

Backend:  A Bundle with REST enabled controller services with support on Annotation / Deserialization / Interface and Data Fixtures.



TASK: 
Supports CREATE / UPDATE / PATCH / READ & DELETE Operations on Books / Magazines & Dealers.


To run the project and test APIs:

run composer install
edit parameters.yml to set your mysql user, password and database name
run php app/console doctrine:database:create
run php app/console doctrine:schema:create
Or run php app/console doctrine:schema:update --force
run php app/console doctrine:fixtures:load ( for dummy books,dealers & magazines data)
Open your browser and go to http://localhost/{your_project_folder}/app_dev.php/api/books to get via api rest all the tasks from Backend/database or go to http://localhost/{your_project_folder}/app_dev.php/api/book/{id} (replace {id} with 1, 2 or 3, example: http://localhost/{your_project_folder}/app_dev.php/api/book/1) to get a custom book.

The links below defines the routes that need to test or consume our Api Rest.

FOSRestBundle annotations: To define the methods of the controller as resources Api Rest e.g for Book Entity.

@Get("/backend/api/books") - To Obtain records
@Post("/backend/api/books/{array}") - To create records
@Put("//backend/api/books/{id}") - To edit records
@Delete("/backend/api/books/{id}") - To delete records


DB Schema:





Screen: DB table created from Entities above.


OneToMany and ManyToOne (association) to achieve the best manyTomany Relationship mapping Between Book and Dealer:


Frontend ScreenShots

Task : 

Function that retrieves a list of book dealers via AJAX from the DB (using a RESTful API) with Dealers & Books, Books only, Magazines Only, Magazines & Books.


Task: 



Backend ScreenShots: Displays bundle & entities creation, dependencies configuration for REST, CORS and Annotations.














Challenges:
YML files mapping and creation of entities (doesn’t overwrite once changed or changes made after .class creation.)
Cache doesn't go and adds bottlenecks while checking changes or upgrading dependencies.
Many to many: For example, one book can be written by several authors, while one author can write many books. A "many-to-many" relationship should be avoided in a database design, and be substituted with a pair of "one-to-many" relationships
CRUD forms
Coincide with REST services & requests.
Testing forms
RESTbased components
Not inter-dependent with other modules.




