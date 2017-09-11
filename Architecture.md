## Backend

The editor backend was developed as a web-application based on Python using Flask and the corresponding extensions to create REST APIs. The next figure shows how the backend component integrates with the editor's frontend and other SONATA components as well as GitHub to store and share network service projects. The backend utilizes in particular the tools provided by `son-cli` to do workspace, project and package handling during network service development. This avoids code replication and ensures that the editor stays compatible with the latest package formats supported by `son-cli`. The shown integration with `son-catalogues` is still available, however since the SDK catalogues where removed from the SDK during the project the integration became optional.

![Editor components](img/D33_son_editor_components.png)

### Project Structure

The root folder contains set-up scripts and docker file configurations. Furthermore, the functionalities are split in different components which are reflected by the hierarchy of the project's file structure.

The source code is split into the following parts:
* **API Modules (apis):** The API modules, implemented as Flask RESTPlus resources that receive and interpret the requests from the frontend and relay those calls to the corresponding implementation modules. All API namespaces are registered on the main application from the module's initializer.
* **Implementation Modules (impl):** The implementation modules handle the actual execution of the demands from the frontend and will create, update or delete the corresponding descriptors, workspaces and projects.
* **App Module (app):** The App module contains the entry point of our application that handles the initial start and setup of the server. It also defines the connection and the setup of the database, manages the access permissions of requests and handles any exceptions that may be thrown by the implementation modules.
* **Database Models (models):** The database models create a mapping between the structures saved to the file system and their corresponding entries in the database.
* **Utility Functions (util):** The utility functions are a collection of small tools that are used to load and write descriptors, communicate to the `son-cli` tools and formatting the responses that are returned to the frontend.
* **Test Cases (tests):** This module defines the unit tests.	

![Editor structure](img/D33_son_editor_strcture.png)

### Data Management
The most important task of the backend server is storing and serving the VNF and NS descriptors on demand of the frontend. In this section we will explain how a database and the file system is used to manage and serve the descriptors.

#### Database
To make the descriptor accessible as fast as possible and to tie the data to a particular user, workspace and project we used a relational database represented by the ORM-Models of SQL-Alchemy. This way we could quickly find and serve the descriptors requested by the frontend. The following figure shows the ER model of the used database schema.

![Editor database schema](img/D33_son_editor_db_schema.png)

#### Descriptor Files

All descriptors are not only written to the database but also to the file system before if needed. This way the `son-cli` tools could be used to create a service packages based on the descriptor files written to disk.	The other reason for not storing exclusively to the database was to have the ability to recreate the database from the file system. This is currently used in two cases. The first one is migrating the database to a new schema, which was often necessary during the development.	The second one is importing previously created workspaces in bulk without having to upload everything through the frontend editor. By simply copying the workspace into the users folder and restarting the backend server it will automatically scan the unknown files and import them to the database. Further, this approach enables importing a project from GitHub by cloning the project folder to disk an importing it.

### GitHub Integration
The backend also handles the main functionality of the GitHub Integration features.

#### OAuth Login
To avoid creating separate accounts for every user of the editor the GitHub OAuth API is used for the login process. This not only reduces the need for a separate account, but it also reduces the burden to create a secure place to store passwords.
In the OAuth process the developer first needs to register his application with GitHub and provide a callback URL. When the users want to login using GitHub, they are redirected to the authorization page to confirm giving the application access to the requested data. GitHub then calls the callback URL with an authorization code that can in turn be used to retrieve the user information. To identify the developer's application they must provide a client ID with the authorization call and the client secret with the second call.

#### Sharing
Another feature we use GitHub for is the project sharing mechanism. The GitHub integration enables the user to clone remote projects, initialize and publish local projects and use the git pull, commit and push implementations to keep the projects in sync between GitHub and the `son-editor`.

## Frontend
The editor frontend represents the user interface to interact with `son-editor`. It is implemented in JavaScript using a couple of modern UI and frontend libraries. The following figure shows its general structure and its code modularization. The frontend offers several views to manipulate different artifacts of a SONATA network service project. Starting from the main page, a user can create, update, delete and configure workspaces in which projects can be created. These workspaces correspond to the workspaces used by the `son-cli` tools. In the project view, network service projects can be created, updated, deleted or be shared on GitHub. The frontend then offers two different editors. One to manipulate network service descriptors (NSD) and one to manipulate virtual network function descriptors (VNFD).

![Editor frontend](img/D33_son_editor_frontend.png)

### NS Editor
The NSD editor offers a graph-based view to compose and manipulate NSDs. All existing components (VNFs, connection points, E-LAN and E-Line connections) for constructing a NS are displayed on the left side of the editor and can be dragged and dropped to the editing area on the right side. By clicking the connection points of two components the user can create connections between them to define forwarding graphs. Besides this graphical representation, the user can always switch to the text-based editor view in which the descriptors can be directly manipulated. This allows, e.g., the annotation of descriptor elements with properties not defined when the editor was implemented. The following figure shows an example graph of a network service consisting of three VNFs, three connection points and a management E-LAN.

![Editor screenshot NS](img/Screenshot_network_editor.png)


### VNF Editor
The VNFD editor offers a form-based view to manipulate VNFDs. This view is not statically programmed but is automatically generated based on the schemas configured for the given projects. As default, the editor only shows input fields for properties marked defined as required by the schemas. Using this, the interface presented to the user is simplified which lowers the burden for new users. However, if additional, optional fields are required for the VNFD, they can be added to the form by selecting them from a drop-down interface. The VNFD editor also uses the schemas to do simple live validation of the user inputs as shown in the following figure. On top of the screen the missing inputs are presented to the user. This reduces the risk of adding bugs to VNFDs.

![Editor screenshot VNF](img/D33_son_editor_validation.jpg)