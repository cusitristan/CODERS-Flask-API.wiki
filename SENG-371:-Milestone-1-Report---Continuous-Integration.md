# Introduction  

The project chosen for Continuous Integration (CI) implementation is the Canadian Open-source Database for Electricity Research and Systems-Modelling (CODERS). CODERS is an open-source database developed by Dustin Aldana and Tristan Cusi for the SESIT group at the University of Victoria. The project aims to provide a central hub for Canadian energy system data that is easily accessible to energy researchers. The current system is a simple REST API that processes HTTP requests and returns data in JSON format. The API was built using Python’s Flask library and deployed in a Docker container. As the previous developers of this system, the group decided to move forward with this system because of its simplicity and familiarity with the code. It is also a system that could greatly benefit from CI as the database is constantly evolving.

# Migration to CI  

The structure of the CODERS project uses docker to run a flask web server which implements an API. The API accessible locally and via the network. This API provides a simple web interface for sending queries to the CODERS database. However, neither the database framework nor the data, is included in this project.   

As this project was designed for use the SESIT group, the Flask app includes a test suite which validates the ability of the API to query the database. However, the existing test suite cannot be run without the database present.   

Workflows where setup which build the project and run the test suite. For the purposes of this CI demonstration, a suite of dummy-tests have been added in order to show the ability of the newly added actions to run the test suite. An action which would run the real test suite has been added but commented out (as it would fail without the database).

# CI Workflows  

For the purposes of this milestone we have implemented two workflows, `on push`, and `time based`, both of which utilize the same default `action a`. 

## On Push

The first workflow we setup is triggered by the `push` event. Every time a change is committed to the repository, this workflow will use `action a` to starts a docker container from a docker file included in the original CODERS project. Since the project is written in python, and does not need to be built as such, this effectively serves as building the code. As upon startup the docker container begins to run the Flask app implementing the API. The runner VM provided by GitHub then calls the (dummy) test scripts. In the presence of the database this action can easily be modified to run the real test suite, and interact with the running Docker container.  

## Time Based

A second proof-of-concept workflow was added to be triggered based on a schedule. Initially this schedule was set to run once, at midnight on the 20th of each month, and then changed to run at 5:00am on the 21st. It was observed that this workflow ran at the desired time. Since this workflow only runs a simplified test suite and the project is not under active development, it was felt that in order to avoid consuming unnecessary resources the schedule should be set to run only once, rather than periodically. If and when this project is under active development again this workflow could be edited to meet the needs of the development team.  

## Action A

This very simple default action simply spools up the docker container included in this project. The container will then start the Flask app automatically, which can then be queried by the runner VM using the provided test suite. 

# CI Change Scenario  

Say a developer wants to make a change to the codebase. As per convention, they create a new branch, let's call it "example_pr".

Next, the developer makes the changes they want on that branch and then they create a pull request (PR). The PR requires approval from another developer so one is added as a "reviewer". Once labels and other PR details are filled in the PR is created:

![alt text](https://github.com/cusitristan/personal/blob/main/images/CODERS_docs/example_pr_result.png "example pr result")

As we can see, the PR merge is blocked because it has not yet been approved/reviewed. However, some automatic checks have been run in the meantime. There are two checks that happen automatically, each for different versions of Ubuntu the Linux OS that the code needs to run on.
The checks are a result of GitHub Actions and to see more details on this we navigate to the Actions tab:

![alt text](https://github.com/cusitristan/personal/blob/main/images/CODERS_docs/example_actions_result.png "example actions")

Above we see that two actions were triggered from a push one for each version of Ubuntu that needed to be checked. The green arrows show the actions succeeded! To look further into what these actions are checking we can expand on one of them:

![alt text](https://github.com/cusitristan/personal/blob/main/images/CODERS_docs/example_unit_tests_running.png "example action")

What we see is the action:
- first setting up the virtual machine that runs the build **(set up job)**
- then it clones the codebase onto it **(Run actions/checkout@v1)**
- then it builds and runs the CODERS app **(Run ./action-a)**
- then it installs dependencies for the unit tests **(Install dependencies)**
- then it runs the test suit for CODERS **(Run Unit Tests)** 
- finally, it wraps everything up and finishes **(Complete Job)**


# Team Work Log

Introduction (describe the chosen project, what does the system do, where did you find it, why did you select it)
Migration to CI (describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)
Explain the CI workflows you have set up.
CI Change Scenario (describe a sample scenario with screen shots that shows the CI workflows at work)
Team work log (describe a log book of all work that team members performed on this project, including times and tasks performed.)