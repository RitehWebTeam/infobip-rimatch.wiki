# Software architecture 
The project follows a multi-tier architecture, comprising a backend, frontend, and deployment infrastructure. The architecture ensures scalability, maintainability, and separation of concerns, allowing for efficient development, testing, and deployment.
## Backend Architecture
The backend is implemented in Java and utilizes a microservices approach, organized into several layers to encapsulate different responsibilities. Here’s a breakdown of the backend components:

- Controllers:

Controllers handle HTTP requests from the frontend. They act as intermediaries between the frontend and the service layer, processing input, invoking business logic, and returning responses.
Example: The findMatch, finishMatch, findPotentialMatches, and getAllSuccessfulMatchedUsers methods indicate controller logic for managing match operations and retrieving user data.

- Services:

The service layer contains the business logic. Services handle data processing and enforce business rules.
Example: The service methods provided handle match operations and filtering potential matches based on user preferences.

- Repositories:

Repositories interact with the database, abstracting the data persistence logic. They provide CRUD operations and custom queries.
Example: matchRepository is used to find and save match data, likely extending a JPA repository or a MongoDB repository interface.

- Models and DTOs:

Models represent the domain entities corresponding to the database schema.
DTOs (Data Transfer Objects) are used to transfer data between different layers and to the frontend, ensuring a clear separation between internal and external data representations.

## Frontend Architecture
The frontend is implemented in React, a popular JavaScript library for building user interfaces. The frontend communicates with the backend via RESTful APIs, performing the following functions:

- UI Components:

React components represent the UI elements, enabling modular and reusable code.


- API Integration:

The frontend uses libraries like Axios  API to make HTTP requests to the backend, sending and receiving data asynchronously.

- Routing:

React Router handles navigation and routing within the application, providing a seamless user experience.

## Deployment Infrastructure
The entire application is deployed on AWS (Amazon Web Services), leveraging its cloud infrastructure for scalability, reliability, and performance. 