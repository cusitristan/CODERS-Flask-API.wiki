# Introduction  

The project chosen for Continuous Integration (CI) implementation is the Canadian Open-source Database for Electricity Research and Systems-Modelling (CODERS). CODERS is an open-source database developed by Dustin Aldana and Tristan Cusi for the SESIT group at the University of Victoria. The project aims to provide a central hub for Canadian energy system data that is easily accessible to energy researchers. The current system is a simple REST API that processes HTTP requests and returns data in JSON format. The API was built using Python’s Flask library and deployed in a Docker container. As the previous developers of this system, the group decided to move forward with this system because of its simplicity and familiarity with the code. It is also a system that could greatly benefit from CI as the database is constantly evolving.

# Migration to CI  

The structure of the CODERS project uses docker to run a flask web server which implements an API. The API accessible locally and via the network. This API provides a simple web interface for sending queries to the CODERS database. However, neither the database framework nor the data, is included in this project.   

As this project was designed for use the SESIT group, the Flask app includes a test suite which validates the ability of the API to query the database. However, the existing test suite cannot be run without the database present.   

Workflows where setup which build the project and run the test suite. For the purposes of this CI demonstration, a suite of dummy-tests have been added in order to show the ability of the newly added actions to run the test suite. An action which would run the real test suite has been added but commented out (as it would fail without the database).

# CI Workflows  

# CI Change Scenario  

# Team Work Log