# Implement a provenance tracking / versioning control system in GraphSpace

### Background

GraphSpace is an easy-to-use web-based platform collaborating research groups can use for storing, interacting with, and sharing networks. A GraphSpace user can upload graphs through a REST API, import graphs created in Cytoscape, interact with graphs (view them, customize layouts, and save layouts), share graphs (create groups and add collaborators, share graphs among all members of a group or with the world), search graphs, and organize graphs using tags. GraphSpace has a comprehensive REST API that allows users to communicate programmatically with it.

### Goal

The overall goal of this project is to allow users to track changes you make to your graph, as well as being able to easily backtrack these changes, describe the changes and more. In a way, this feature will help users to document the process and workflow that produced the given graph. Here is a list of features that needs to supported by the versioning system:

- **Versioning** - This is the main goal of the project. Users should be able to create save different versions of the same graph. They should provide a message which describes the changes in the given graph with respect to previous graphs. Each version should have a unique link.

- **Backtracking** - Users should be able to go back to previous versions at any point of time using graphical interface and RESTful interface.

- **Layout compatibility** - Different versions of a graph means that a layout which was created for one version may not be compatible with another. In order to support layout compatibility, we propose to add a feature which will allow users to:
    - Transfer layouts from one version to another. This is similar to creating a pull request in Github.
    - Layout compatibility check - If the layout is not compatibility, the tool should report the conflict. This similar to Github’s feature to check if a pull request is ready to merge or not.


### Skills

List skills/technologies that the student should be familiar with. 

- Python, Django, Databases(SQL), HTML, JS, CSS (essential)
- PostgreSQL, Git, Jquery (nice to have)

