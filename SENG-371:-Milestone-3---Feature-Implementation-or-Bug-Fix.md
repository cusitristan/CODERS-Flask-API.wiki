# Introduction  

The project chosen for Feature Implementation or Bug Fix is the Canadian Open-source Database for Electricity Research and Systems-Modelling (CODERS). CODERS is an open-source database originally developed by Dustin Aldana and Tristan Cusi for the SESIT group at the University of Victoria. The project aims to provide a central hub for Canadian energy system data that is easily accessible to energy researchers. The current system is a REST API that processes HTTP requests and returns data in JSON format. The API was built using Python’s Flask library and deployed in a Docker container. As the previous developers of this system, the group decided to move forward with this system because of the familiarity with the code. It is also a system that could greatly benefit from the features chosen.

# Feature Implementations
Since this project has had little development since our team members last worked on it there were no open issues to work on. However, with the team's familiarity, we were able to think of some ideas for features that would be helpful.  

### Feature 1: New API Documentation Landing Page
#### Team Member(s): Sean McAuliffe
The first chosen feature is an upgrade to the landing page of the API. Most endpoints return a JSON file of data but the main home page returns a simple HTML page with a link to the documentation. We decided to upgrade this to a new HTML page with CSS styling and links to more resources.

### Feature 2: Query Row Limit
#### Team Member(s): Dustin Aldana, Tristan Cusi
The second chosen feature is a new parameter for the API that allows users to request the number of rows returned in the query. Previously each query returned all rows in the database but with this new feature, users can specify how many many.

### Feature 1 Implementation: Upgraded Landing Page

It was decided that the new landing page should be upgraded to include more relevant information for CODERS users. The new page should include all information contained on the old page. It should additionally contain: a support email, a link to the developers / maintainers profiles, and a link to the parent organizations website. The main difference is that the new landing page should be upgraded to use modern HTML / CSS to provide a more familiar experience to users.

The original landing page contained only a link to the API documentation embedded in a basic HTML template.

```html
<!DOCTYPE html>
 <html>
     <head>
         <meta charset="UTF-8">
         <title>CODERS Database</title>
         <!-- <link rel="stylesheet" type="text/css" href="{{ url_for('static', filename='css/home_page.css') }}"> -->
         <link rel="stylesheet" type="text/css" href="home.css">
     </head>

     <body style="text-align: center;">
         <h1>Welcome to the CODERS Database</h1>
         <p>We recommend that you visit our documentation page<br/>
             along with the provided CODERS User Guide to learn<br/>
             about the functions of CODERS.</p>
         <functions>
             <h4>You can find an interactive version of the API documentation</h4>
             <a href="http://206.12.95.90/api/docs"><p>Here</p></a>

         </functions>
     </body>
 </html> 
```

In order to quickly achieve a modern HTML / CSS environment to embed the new information into, a [W3 Template](https://www.w3schools.com/w3css/tryw3css_templates_start_page.htm) was used. This template was customized to thematically match the SESIT website. Additional customization was done by importing relevant [Font-Awesome](https://fontawesome.com/icons) icons.

The results can be seen below. The new landing page looks modern, and is thematically consistent with the parent organizations landing page. Space for support emails, developer profiles, and a link to SESIT have been added.

We verified that the webpage is rendered correctly by the docker-flask app by spooling up the docker container and viewing the landing page.

**Before:**

![](https://github.com/cusitristan/CODERS-Flask-API/blob/main/docker_flask/app/app/images/old_page.png)

**After:**

![](https://github.com/cusitristan/CODERS-Flask-API/blob/main/docker_flask/app/app/images/new_page.png?raw=true)

### Feature 2 Implementation: Row Limit Parameter  
This feature implementation is one that gives users the ability to specify how many rows of data are returned from an API query. Previously when users made a request to the API the users would receive a resulting JSON with all the rows in the database for that query. Now users are able to choose the number of rows returned in order to lower bandwidth and speed.

The feature was implemented using HTTP request parameters. Parameters have already been implemented with the API to give the user the ability to filter requests. For example, a user could specify what province the data should represent with a request like `www.domain_name/substations?province=NB`. In order to implement, the API must know to look for a certain parameter in the HTTP request and then adjust the response based on that. 

To look for a parameter in an HTTP request with flask we used
`limit = request.args.get('limit')`

Then we pass the limit parameter to the large if-else block that directs the route to the method that handles a specific table in the database:
```python
if table == 'generators' and gen_type:
        return return_generator_type(province, gen_type, limit)
    ## Redirect to the reference list
    elif table == 'references' and reference_key:
        return return_ref(reference_key)
    ## Redirect to international transfers
    elif table == 'international_transfers':
        return return_international_hourly_transfers(year, province, us_region, limit)
    ## Redirect to interprovincial transfers
    elif table == 'interprovincial_transfers':
        return return_interprovincial_hourly_transfer(year, province_1, province_2, limit)
    ## Redirect to provincal demand
    elif table == 'provincial_demand':
        return return_provincial_hourly_demand(year, province, limit)
    elif table == 'annual_demand_and_effeciencies':
        return return_annual_demand_and_efficiencies(region, limit)
    elif table == 'hydro_capacity_factor':
        return return_hydro_cf(year,province, limit)
    elif table == 'regional_electrified_demand' or table == 'regional_heat_demand':
        return return_regional_demand(table, year, region, limit)
    ## Redirect to the province filter
    elif province:
        return return_based_on_prov(table, province, limit)
```

After that, we check the parameter is a valid entry and if not return a 404 error code:
```python
f limit:
        if not limit.isdigit():
            raise InvalidUsage('Limit is not an integer',status_code=404)
``` 
Then with an example query of:

```python
query = f"SELECT * FROM {table};"
```
We add:
```python
query = query.replace(";", f" LIMIT {limit};")
```
Assuming the parameter is valid.

After implementing the above for every table, we updated documentation and added the following tests.
```python
	def test_return_based_on_limit(self):
		response = requests.get(BASE +"/substations?limit=100")
		response_code = response.status_code
		response_dict = response.json()
		self.assertEqual(response_code, 200)
		self.assertEqual(len(response_dict), 100)

	def test_return_based_on_non_int_limit(self):
		response = requests.get(BASE +"/substations?limit=blah")
		response_code = response.status_code
		self.assertEqual(response_code, 404)

	def test_return_based_on_neg_int_limit(self):
		response = requests.get(BASE +"/substations?limit=-1")
		response_code = response.status_code
		self.assertEqual(response_code, 404)

	def test_return_based_on_0_limit(self):
		response = requests.get(BASE +"/substations?limit=0")
		response_code = response.status_code
		self.assertEqual(response_code, 200)
		self.assertEqual(len(response_dict), 0)
```
Tests did pass, so we merged the PR.

# Contributions
* Dustin Aldana - Added row limiting feature 
* Sean McAuliffe - Created new API documentation landing page, wrote Feature 1 wiki entry 
* Tristan Cusi - Created tests for API feature, edited documentation, wrote feature 2 wiki entry