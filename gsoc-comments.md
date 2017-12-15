# Implement a comment system in GraphSpace

### Background

GraphSpace is an easy-to-use web-based platform collaborating research groups can use for storing, interacting with, and sharing networks. A GraphSpace user can upload graphs through a REST API, import graphs created in Cytoscape, interact with graphs (view them, customize layouts, and save layouts), share graphs (create groups and add collaborators, share graphs among all members of a group or with the world), search graphs, and organize graphs using tags. GraphSpace has a comprehensive REST API that allows users to communicate programmatically with it.

Overall, GraphSpace provides a rich set of user-friendly features designed to enhance network-based collaboration. But the current systems misses a very important piece for efficient collaboration  - "communication channel".

### Goal

The aim of this project is to implement a real-time comment system which will allow users to comment on graphs and discuss ideas with each other using GraphSpace web interface. This project can be further divided into three sub goals:

- **Design a user interface for comments**. This interface should allow users to use comments as a way to discuss or share ideas with their collaborators for a given graph. For example, "Comments" on Google docs which allow users to discuss ideas seamlessly. We would like to build a similar system but for graphs. But, since it is a graph, the elements to comment on will be nodes and edges instead of words.

- **Develop web service for real time comments**. In GSoC 2017, one of the students implemented a real time notifications in GraphSpace. We would like to use the same architecture to implement real time comments. This task will involve going through code and understanding how real-time notifications are supported in GraphSpace via sockets.

- **Integrate web service with user interface**. Finally, integrate the web-service with the user interface to implement an end-to-end user flow.

**Skills**

List skills/technologies that the student should be familiar with. 

- Python, Django, HTML, JS, Jquery, CSS, Databases(SQL), Kafka  (essential)
- Git, Cytoscape.js (nice to have)