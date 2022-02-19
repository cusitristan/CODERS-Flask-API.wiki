* Do not have access to the backend database
> Since the Flask API cannot connect to the database, the Flask app fails to run after the Docker container has been built and run.
* Issue in running the test scripts
> Found that different Ubuntu versions did not have the Python requests library installed by default, so a `pip install -r requirements.txt` command was added to the workflow yml.