Welcome to the Introduction wiki!

# 1:7) Update and Delete Endpoints
Here I am adding the functionality to update and delete records to finish my API. I defined some basic methods and tested in Postman. There was a problem and the update requests would not work. I went back into the code and fixed a simple error, fixing the issue. I can now successfully create, retrieve, update, and delete people from my database with ease. While working on this, I felt much more comfortable and I am starting to gain an understanding of how this all works. 

# 1:6) Endpoint to Retrieve Data
Here I added the functionality to allow retrieving records for a person. I stored all the added people in a list and used java streams to search for a specific person based on their UUID. I then tested my code in Postman and successfully sent get requests for specific people. As of now, when I send a get request with an invalid UUID, I simply get nothing returned instead of any specific error message. I may add a specific error message in the future once I finish my other endpoints.

# 1:5) The Service and API Controller
Today, I created a class called PersonService in the Service package and added a method to insert a new person. Then I created a new class called PersonController in the api package, added a reference to the person service, and created a method to add a person. I then went through my code and correctly annotated in so it could work in Spring, instantiating the fakePersonDataAccessService class with @Repository, and using @Service for the service class. I annotated the controller class as a @RestController, and defined the post mapping for requests. I then used Postman to send my first ever request as a json with the name James Bond.

# 9/13/23
Last class I learned how to get started with the Spring Initializer. I used the start.spring.io website to generate a .zip file, which I extracted in my Introduction file. I then opened and ran it in IntelliJ. Today I am going to learn about the API architecture for this microservice, create packages, define a Person data model, and create a data access object responsible for creating, deleting, and updating Person objects.
To start off, I created four packages within the com.example.demo, named api, dao, model, and service. Inside of the model package I created a class called Person and gave it two attributes, id and name. I then made an interface in the dao package called PersonDao with methods to insert a person and add a new person with a random unique ID. Finally, I made a class called FakePersonDataAccessService. Here, I made a list called DB and a method to add the names and ID's of people inserted to this list.

# 9/11/23
Over the past few days, I've been looking over the Java for Beginners course on IntelliJ. It has been quite helpful to familiarize myself with the specifics of Java programming and refresh my memory on some concepts. I thoroughly completed the first section, and briefly went over the rest of the course. I am already familiar with everything in the course from my experience with programming, but I'm sure it will be a valuable resource to use for Java specific syntax. I will continue to complete this course as the year goes on and as we do more complex things in class.

# 9/7/23
Today I created the Introduction git repository and the develop branch using the instructions on Google Classroom.