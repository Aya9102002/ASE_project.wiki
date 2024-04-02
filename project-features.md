
 In our backend API, we've structured it using the Model-View-Controller (MVC) architecture .Our file is subdivided into three main parts: controller, model, and router. Each part serves a specific function within our application's architecture.

**_Model:_**

The models will be accessed by the controller, facilitating interaction with the database by executing query statements. The results of these queries are then returned to the controller.

**_Controller:_**

In the js application, controller acts as the intermediary between the client's requests and the backend logic. It manages various functions related to projects, such as fetching, and providing endpoints for creating, updating  and deleting. This ensures seamless communication between the client and the backend system, allowing users to interact with project-related functionalities effectively.

**_Router:_**

Directs requests to the appropriate controller actions based on predefined 
URL paths.

# Features:

## Project Library Feature

A curated collection of craft projects ranging from beginner to advanced, categorized by skills, materials, and group size.

_**Retrieve All Projects:**_

* **Endpoints:** Get /api/projects/
* **Description:** Retrieve all existing projects from the database and present them in a list.
* **Response:** Return an object of projects

**_Open A Specific Project:_**
* **Endpoints:** Get /api/projects/:id
* **Description:** Retrieve a project based on its ID .
* **Response:** Return an object of project


**_Retrieve  Projects Based On Difficulty:_**

* **Endpoints:** Get /api/projects/diff/:difficulty
* **Description:** Retrieve the project/s that match the required difficulty [Easy,Hard,Medium]
* **Response:** Return an object of project/s


**_Insert New Project:_**

* **Endpoints:** Post /api/projects/
* **Description:** Creates new project
* **Request Body:**
  * ProjectsTitle: Title of project
  * Description: description for project
  * GroupSize: maximum group size
  * Difficulty: ’Medium’, ‘Easy’, ‘Hard’
  * Head: who creates the project
  * Materials: Materials needed for the project
* **Response:** return an object of project


_**Delete Project:**_

* **Endpoints:** Delete /api/projects/:id
* **Description:** Delete a project by its Project ID passed in the URI
* **Response:** return a message for user that his deletion is successful


_**Update Project:**_

* **Endpoints:** Put /api/projects/:id
* **Description:** Update a project by its project ID passed in the URI
* **Response:** return a message for user that his update is successful


***
## Skill Matching feature

Users create profiles showcasing their craft skills and interests, facilitating connections with others seeking collaborators.

The User Management and Connection APIs provide endpoints for managing user accounts, user profiles, and connections between users. These APIs are designed to facilitate user registration, authentication, profile updates, and connection requests in our application.

_**User Management API**_

_Routes_

**_Register User_**

* **Endpoint:** POST /api/users/register
* **Description:** Registers a new user by providing email, username, password, location, threshold, and interests.
* **Response:** Upon successful registration, the API returns a JSON response indicating the successful registration.

_**User Login**_

* **Endpoint:** POST /api/users/login
* **Description:** Logs in a user by providing their email and password.
* **Response:** Upon successful login, the API returns a JSON response indicating a successful login.

_**Update User Profile**_

* **Endpoint:** PUT /api/users/:id
* **Description:** Updates a user's profile by providing their user ID and the fields to be updated (email, username, password).
* **Response:** Upon successful update, the API returns a JSON response indicating the successful update of the user profile.

**_Delete User Account_**

* **Endpoint:** DELETE /api/users/:id
* **Description:** Deletes a user account by providing their user ID.
* **Response:** Upon successful deletion, the API returns a JSON response indicating the successful deletion of the user account.

_Usage_

Users can interact with the User Management API endpoints to perform various operations such as user registration, login, profile updates, and account deletion. Clients can send HTTP requests to the respective endpoints with appropriate request bodies to execute these operations.

**Implementation Details**

* The API utilizes Express.js for routing and handling HTTP requests.
* Asynchronous operations are managed using express-async-handler to handle errors gracefully.
* User-related functionalities are encapsulated within the UserModel, promoting a modular and maintainable codebase.

**Error Handling**

The API employs robust error handling mechanisms to handle various scenarios, including validation errors, database errors, and internal server errors. Error messages are returned in a structured format, enhancing user experience and troubleshooting capabilities.

**Connection API**

Routes

_**Send Connection Request**_

* **Endpoint:** POST /api/connection
* **Description:** Allows users to send a connection request to another user based on shared interests.
* **Response:** Upon successful request, the API returns a JSON response indicating the status of the connection request


_**Accept Connection Request**_

* **Endpoint:** POST /api/connection/accept
* **Description:** Allows users to accept a pending connection request from another user.

Usage

Users can interact with the Connection API endpoints to send and accept connection requests between users. Clients can send HTTP requests to the respective endpoints with appropriate request bodies to execute these operations.

**Implementation Details**

* The API utilizes Express.js for routing and handling HTTP requests.
* Asynchronous operations are managed using express-async-handler to handle errors gracefully.
* Connection-related functionalities are encapsulated within the ConnectionModel, promoting a modular and maintainable codebase.

**Error Handling**

The API employs robust error handling mechanisms to handle various scenarios, including validation errors, database errors, and internal server errors. Error messages are returned in a structured format, enhancing user experience and troubleshooting capabilities.





***
## Showcase and Sharing feature

After completing the project, the project admin can publish it on the platform, allowing users to interact with it by adding likes and comments.

the API endpoints interact with the comment, like and finished projects tables and retrieving user names and their emails from the user table. Here are the main functionalities:

_for the finished projects_

* **User posts a finished project (POST request):** Enables project admins to submit their projects to the platform.

* **Users retrieve posted projects (GET request):** Enables users to view all projects posted on the platform

* **Update posted project (PUT request):** Allows project admins to modify their posted projects on the platform.

* **delete posted project (DELETE request):** Allows project admins to delete a posted project from the platform.

_for likes:_

* **User Like on a Posted Project (POST request):** Allows users to add a like to a posted project.

* **User Unlike on a Posted Project (DELETE request):** Enables users to remove a like from a posted project.

* **Retrieve Users Who Liked a Project (GET request):** allow admin who post the project to see users who put likes on this project.

_For comments:_

* **Add comment on a Posted Project (POST request):** Allows users to add comments to a posted project.

* **Delete comment from a Posted Project (DELETE request):** Enables users to remove a posted comment from a posted project.

* **Update posted comment from a Posted Project (PUT request):** Enables users to update a posted comment from a posted project.

* **Retrieve all comments for specific project (GET request):** Enables users to see comments for a specific project.

* **Retrieve all comments for specific user (GET request):** Enables user to see his comments on all posted projects.

* **Retrieve all comments in ascending order (GET request):** Allows users to access comments made on posted projects, sorted by date.

***

## Resource Sharing feature

Users can list their materials and tools for sale, providing details such as quantities and costs.

the API endpoints interact with the sale materials, tool materials tables and retrieving user names and their emails from the user table. Here are the main functionalities:

_for sale materials:_

* **Retrieve all materials available for sale (GET request):** Allows users to view all materials that are for sale.

* **post material for sale (POST request):** Enables users to post materials for sale by providing their details.

* **delete sale material (DELETE request):** allows users to delete materials they have posted for sale.

* **update sale material (PUT request):** allows users to update materials they have posted for sale.

* **Retrieve sale materials based on price (GET request):** allows users to view materials within a specified price range.

* **Retrieve sale materials based on material type (GET request):** allows users to view materials within a specified material type.

* **Retrieve sale materials based on dates (GET request):** allows users to view materials within specified date ranges.

* **Retrieve sale materials for a specific user (GET request):** allows users to view materials that they have posted for sale.

_for sale tools:_

* **Retrieve all tools available for sale (GET request):** Allows users to view all tools that are for sale.

* **post tool for sale (POST request):** Enables users to post tools for sale by providing their details.

* **delete sale tool (DELETE request):** allows users to delete tools they have posted for sale.

* **update sale tool (PUT request):** allows users to update tools they have posted for sale.

* **Retrieve sale tools based on price (GET request):** allows users to view tools within a specified price range.

* **Retrieve sale tools based on tool type (GET request):** allows users to view tools within a specified tool type.

* **Retrieve sale tools based on dates (GET request):** allows users to view tools within specified date ranges.

* **Retrieve sale tools for a specific user (GET request):** allows users to view tools that they have posted for sale.


***
## Local Partnership Integration feature

Connects users with local craft stores, workshops, and artisans, promoting local businesses and knowledge sharing.

_**Retrieve All Partnerships:**_

* **Endpoints:** Get /api/partnerships/
* **Description:** Retrieve all existing partnerships from the database and present them in a list.
* **Response:** Return an object of partnerships

**_Open A Specific Partnerships:_**

* **Endpoints:** Get /api/ partnerships /:id
* **Description:** Retrieve a partnership based on its ID .
* **Response:** Return an object of partnership


_**Retrieve Partnership Based On Partnership Type:**_

* **Endpoints:** Get /api/partnerships/type/:type
* **Description:** Retrieve the projects that match the required type [Online shop, Work store]
* **Response:** Return an object of partnership/s

**_Insert New Partnership:_**

* Endpoints: Post /api/partnerships/
* Description: Creates new partnership
* Request Body:
  * partnerName: Name of partnership
  * partnershipType: If its an online shop or work store
  * contactemail: An email for contact
  * description: Description showing what they specialized in 
* Response: return an object of partnership

**_Delete Partnership:_**

* **Endpoints:** Delete /api/partnerships/:id
* **Description:** Delete a partnership by its ID passed in the URI
* **Response:** return a message for user that his deletion is successful


**_Update Partnership:_**

* **Endpoints:** Put /api/partnerships/:id
* **Description:** Update partnership by its ID passed in the URI
* **Response:** return a message for user that his update is successful



