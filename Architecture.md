## Backend

The editor backend was developed as a web-application based on Python using Flask and the corresponding extensions to create REST APIs. The next figure shows how the backend component integrates with the editor's frontend and other sonata components as well as GitHub to store and share network service projects. The backend utilizes in particular the tools provided by son-cli to do workspace, project and package handling during network service development. This avoids code replication and ensures that the editor stays compatible with the latest package formats supported by son-cli. The shown integration with son-catalogues is still available, however since the SDK catalogues where removed from the SDK during the project the integration became optional.

[image]

### Project Structure

==== Project Structure ====
The root folder contains set-up scripts and docker file configurations. Furthermore, the functionalities are split in different components which are reflected by the hierarchy of the project's file structure as shown in [[fig:soneditorfiles]].

The source code is split into the following parts:
* ** API Modules (apis): **The API modules, implemented as Flask RESTPlus resources that receive and interpret the requests from the frontend and relay those calls to the corresponding implementation modules. All API namespaces are registered on the main application from the module's initializer.
* **Implementation Modules (impl):** The implementation modules handle the actual execution of the demands from the frontend and will create, update or delete the corresponding descriptors, workspaces and projects.
* **App Module (app):** The App module contains the entry point of our application that handles the initial start and setup of the server. It also defines the connection and the setup of the database, manages the access permissions of requests and handles any exceptions that may be thrown by the implementation modules.
* **Database Models (models):** The database models create a mapping between the structures saved to the file system and their corresponding entries in the database.
* **Utility Functions (util):** The utility functions are a collection of small tools that are used to load and write descriptors, communicate to the son-cli tools and formatting the responses that are returned to the frontend.
* **Test Cases (tests):** This module defines the unit tests.	

[[image]]


## Frontend