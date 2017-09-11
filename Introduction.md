The SONATA Editor (`son-editor`) is a web-based application whose frontend is running in the networks service developer's browser. It is compatible with the SONATA eco-system and makes use of tools from the SONATA SDK. Its main purpose is to assist in the creation and editing of SONATA network service projects and their contained descriptors. This is done by simplifying repetitive and complicated tasks e.g. the descriptors of network services (NS) are visualized as a graph of VNFs. In contrast to the textual representation of the graphs, users get a better understanding of the nodes and the connections between them. It allows users to take a quick look at the graph layout and helps users to analyse the descriptor well. It also handles workspace and project creation and executes utilizes the son-cli tools (e.g. son-package, son-access) to handle descriptors and packages. The editor and its components component could either run on the developer's local computer and can be configured locally or it could be hosted by a central editor server as a part of the SONATA SDK e.g. for a company setup. One of its outstanding features is the integration with GitHub that is on the one hand used to authenticate users and on the other hand to share network service projects with other developers through versioned, public repositories.

![Editor deployment](img/D33_son_editor_deployment.png)

Like many modern web-applications, `son-editor` is split into a backend and a frontend part that can be executed by different serves to improve its scalability. fig:soneditorarchitecture shows this modularization and how the components can be split between backend server and frontend (webserver). In this setup the application logic is encapsulated in the backend server and exposed via a RESTful interface to the frontend parts. The frontend components are delivered by a standard webserver and are executed in the client's browser.

## Features

* Graphical network service editor
  * Drag and Drop network components
  * Connect by dragging connections
  * Undo and redo, zoom and pan, multi-select
  * Automatic computation of the forwarding graph (optional)
* Immediate frontend side syntax validation 
  * Visual feedback what needs to be filled and what is still missing
  * Easy to select constrained values if specified by schema
* Checking reference dependencies
  * Hinder deletion of referenced VNFs
  * Create new version or refactor references when renaming VNFs
* Direct upload to service platform
  * Package via son-package tool
  * Upload services directly from network service view
* GitHub Integration
  * GitHub OAuth login
  * Clone, share, pull and push projects from and to GitHub