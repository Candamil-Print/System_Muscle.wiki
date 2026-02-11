## Architecture

"Sistema_Muscle" uses an architecture based on the MVC pattern (Model–View–Controller), allowing the separation of business logic, data management, and the user interface. This improves system maintainability, organization, and scalability.

***

## Model

Responsible for data management and communication with the database.
It handles queries, insertions, updates, and deletions of information.

***

## View

Responsible for the system’s visual interface.
It manages the presentation of information to the user using HTML, Tailwind CSS, and JavaScript.

***

## Controller

Responsible for processing user requests, applying system logic, and coordinating communication between the Model and the View.

## Folder Structure

<img width="755" height="412" alt="image" src="https://github.com/user-attachments/assets/87538da2-df12-4e07-83d8-7f1c324d8355" />

- app/ → Contains the core logic of the system (MVC).
- controllers/ → Handle system logic and user requests.
- models/ → Manage interaction with the database.
- views/ → Contain the system’s user interface.
- config/ → System configuration files.
- public/ → System entry point and public assets.

Note: This folder structure is provisional while the project is under development.
