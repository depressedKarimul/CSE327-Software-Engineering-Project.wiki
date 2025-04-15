![Pattern](https://github.com/depressedKarimul/CSE327-Software-Engineering-Project/blob/jihan/arcdesignpattern.jpeg)

# MVC Design Pattern and Its Application in Our Project

## What is MVC?

MVC (Model-View-Controller) is a widely-used design pattern in software development that separates the application into three main components:

- **Model**: This part is responsible for managing the data and business logic of the application.
- **View**: The View is the presentation layer that displays the data to the user.
- **Controller**: The Controller acts as an intermediary between the Model and the View, receiving user inputs and updating the View and Model accordingly.

## How the MVC Design Pattern is Applied in Our Project

Our project, which is a course management system, follows the MVC design pattern with clear separation of concerns. Here’s how each component fits into the MVC structure:

### Model Layer (Backend/Database)
The Model is the core component of the application. In our project, this is handled through PHP files and database interactions, as seen in files like:

- `database.php`: This file handles database connections, interacting with the underlying data that powers the application.
- Files like `delete_course.php`, `edit_course.php`, `approve_request.php`, and others manage CRUD operations related to courses, instructors, and students. These files ensure that the business logic and data management is performed independently of the user interface.

### View Layer (Frontend)
The View is the user-facing component of the application. It is responsible for presenting the data to the user in an intuitive and friendly manner. In our project, this is handled through HTML, PHP files, and embedded front-end elements like images and CSS.

- `index.php`, `student.php`, `instructor.php`, and `quiz_page.php`: These files display the data to the user, such as available courses, student profiles, instructor details, and quizzes.
- The Styles folder contains CSS files that enhance the visual aspect of the View, making it appealing and user-friendly.

### Controller Layer (Backend Logic)
The Controller acts as a mediator between the Model and the View, handling the user's requests and returning appropriate responses. It processes user input, updates the Model, and passes data to the View.

- Files like `login.php`, `register.php`, `submit_quiz.php`, `search.php`, and others handle the requests from users (e.g., logging in, searching for courses, submitting quizzes). These controllers process the request, interact with the database (Model), and update the View with the necessary data.

## Example Flow in Our Application

Consider the scenario where a user wants to search for available courses:

1. **User Interaction (Frontend)**: The user enters search criteria and clicks the "search" button on the `index.php` page.
2. **Controller Handling (Backend)**: The request is sent to the `search.php` file, which calls the appropriate Model functions to retrieve course data from the database.
3. **Model Update (Backend)**: The `database.php` file processes the request and queries the database for matching courses.
4. **Response (Frontend)**: The Controller returns the results to the `index.php` page, and the View updates to display the available courses based on the user’s search criteria.!