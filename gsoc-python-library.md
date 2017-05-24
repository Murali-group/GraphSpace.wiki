# Implementation of a Python Library for GraphSpace RESTful APIs

## Introduction
GraphSpace is a web based platform that enables users to upload, interact and share their graphs. This platform is widely used and preferred by research groups to collaborate and work on their networks. The development of GraphSpace RESTful API has been a boon for users to easily upload and manage their graphs. The aim of this project is to implement a well designed, documented and tested Python package that allows users to interact with the GraphSpace RESTful API in their Python based applications. 

In addition, there is a need of the documentation of the GraphSpace REST APIs themselves, which will provide a better understanding of the API specs. So the other part of this project involves documenting the GraphSpace REST APIs in RAML, generating HTML documentation from it and incorporating a test suite for the REST APIs.

## Implementation
The whole implementation of the project can be divided into four parts:
1. Creating a Python library
   1. Creating core modules
   2. Implementing API methods
   3. Writing tests
2. Creating documentation and configuring the package
   1. Writing documentation using Sphinx
   2. Configuring and uploading the package to PyPI 
3. Generating documentation for the REST APIs themselves
4. Generating test suite for testing REST APIs documented in RAML

### Part 1: The Python library
We will consider the [yelp-python](https://github.com/Yelp/yelp-python) package as a reference for this project. The core module of our library implements the Client to the GraphSpace server. We will define methods for each endpoint in the Graphspace API which will take the required parameters and perform the HTTP request. We will make separate classes for each category of APIs, e.g., APIs related to graphs, groups, layout and tags. This design will help us in achieving modularity and better understanding of code. The entire code will be covered by tests to test the behaviour of each bit of functionality. We will use the ‘pytest’ framework for writing tests.

### Part 2: Documentation for the Python library
Maintaining documentation is an integral part of software development as it provides the details about how to use the software. After the completion of writing code for the package, we would start formulating the documentation for usage. Sphinx Python documentation library will be used for this purpose. The documentation will include the details regarding installation, importing, client instance initialization and the usage of the methods doing API calls.

### Part 3: Documentation for the REST APIs
The usefulness of the GraphSpace RESTful APIs mainly depends upon the fact that how well they are documented. Providing a detailed documentation on how to use the APIs like what are the endpoints, what requests can be made and what response can be expected, is a must for any RESTful API. For this purpose, we will use RAML to design, document and test the GraphSpace REST APIs.

### Part 4: Generate test suite for testing RESTful APIs documented in RAML
After we are done documenting the REST APIs in RAML, we will start writing tests for the resources of API using Ra Python library. Ra is a test suite generator and helper library for testing APIs described in RAML. It provides default automatic testing of resources defined in the RAML to validate responses.We will use Ra along with pytest for generating the test suite.

Throughout the summer I will keep in constant touch with my mentors through weekly Google Hangouts, informing them about the progress I make, while being constantly reviewed by them and discussing on challenges and obstacles I come across. I will be writing up a blog post about my progress every week.


