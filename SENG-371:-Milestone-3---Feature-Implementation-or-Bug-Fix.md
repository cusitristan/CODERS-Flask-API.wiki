# Introduction  

The project chosen for Continuous Integration (CI) implementation is the Canadian Open-source Database for Electricity Research and Systems-Modelling (CODERS). CODERS is an open-source database developed by Dustin Aldana and Tristan Cusi for the SESIT group at the University of Victoria. The project aims to provide a central hub for Canadian energy system data that is easily accessible to energy researchers. The current system is a simple REST API that processes HTTP requests and returns data in JSON format. The API was built using Python’s Flask library and deployed in a Docker container. As the previous developers of this system, the group decided to move forward with this system because of its simplicity and familiarity with the code. It is also a system that could greatly benefit from CI as the database is constantly evolving.

# Contributions
Dustin Aldana - Added row limiting feature