
## Overview
This interface utilizes Elasticsearch 8.12 for the databases, Kibana for data visualization, and Docker for containerization.

## Technologies Used

### Python
Python is used for creating the `upisas` interface and the database interface. It is a powerful, high-level programming language with a wide range of uses in software development.

### Elasticsearch 8.12
Elasticsearch is a distributed, RESTful search and analytics engine capable of addressing a growing number of use cases. [As the heart of the Elastic Stack, it centrally stores your data for lightning fast search, fine‑tuned relevancy, and powerful analytics that scale with ease](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html).

For a quick start guide on Elasticsearch [8.12](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html), you can refer to the official documentation [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html). [It covers how to install and run Elasticsearch and Kibana, add a simple dataset to Elasticsearch, and run basic searches](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html).

### TimescaleDB 2.4

TimescaleDB is a powerful, open-source time-series SQL database optimized for fast ingest and complex queries. It is engineered up from PostgreSQL and packaged as a PostgreSQL extension, combining the ease-of-use of SQL with the reliability and tooling of PostgreSQL.

As an integral part of your time-series data stack, it centrally stores your data for high-speed insertions, complex queries, and effective analytics that scale effortlessly.

For a quick start guide on the implementation of TimescaleDB with dockers [2.4](https://docs.timescale.com/self-hosted/latest/install/installation-docker/), you can refer to the official documentation [here](https://docs.timescale.com/latest/getting-started). It covers how to install and run TimescaleDB, create a hypertable, insert data into the hypertable, and run basic SQL queries. This will help you get up and running with TimescaleDB quickly and efficiently.


### Kibana
Kibana is a user interface that lets you visualize your Elasticsearch data and navigate the Elastic Stack. 

For a quick start guide on Kibana, you can refer to the official documentation [here](https://www.elastic.co/guide/en/kibana/current/get-started.html). It covers how to set up Kibana on cloud, add a sample data set to explore and visualize, and create a visualization panel.


### Grafana 10.2.3
Grafana is a multi-platform open-source analytics and interactive visualization web application. It provides charts, graphs, and alerts for the web when connected to supported data sources, making it a go-to tool for visualizing metrics.

As a core part of your data visualization stack, it allows you to create, explore, and share dashboards fostering a data-driven culture. It’s designed for analyzing and visualizing metrics such as counters and gauges.

For a quick start guide on Grafana 10.2.3, you can refer to the official documentation [here](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/). It covers how to install Grafana, connect to a data source, and create a dashboard. But the implementation is already done in the docker compose. 

For the connection with the database, you can follow the next guide. 
1. Open grafana on a browser. 
`http://localhost:3001/`

2. Login with the credentials
- User: admin
- Password: admin
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i1.png" width="700">


3. Click on DASHBOARDS
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i2.png" width="700">

4. Click on + Add Visualization
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i3.png" width="700">


5. Click in Configure a New Data Source
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i4.png" width="700">


6. Find PostgreSQL on the list of data sources and click on it
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i5.png" width="700">


7. Add the information as it follows:
- Host: db_dockers-timescaledb-1:5432
- Database: dbname
- User: admin
- Password: admin

And disable the TLS/SSL Mode

<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i6.png" width="700">


8. Test the connection and click on Build a Dashboard button on the upper right corner
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i7.png" width="700">

9. Select the data source you just created and on the Query tab, put **run** on the Table field, and ***** on the Column. Then click on Run Query, and on the index bellow the graph select ony **run_time** to have relevant information about the time it took to process each run. 
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/cbaf50ece0aab869642c768bd527c7f3c712fa4d/manual/i11.png" width="700">




### Docker
Docker is used for containerizing the application. It is a platform designed to make it easier to create, deploy, and run applications by using containers.

### Getting Started
To get started with this software, you will need to have Python, Elasticsearch [8.12](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html), Kibana, and Docker installed on your machine. After setting up these technologies, you can follow the tutorials linked above to familiarize yourself with Elasticsearch and Kibana.

***
# run.py

## Overview
The `run.py` script is a main driver for the UPISAS system. It initializes a SWIM exemplar, starts a run, and then enters a loop where it monitors, analyzes, plans, and executes strategies based on the SWIM exemplar. The results of each run are stored in a database.

## Imports
The script imports necessary modules and classes from the UPISAS package, as well as standard Python libraries for time, datetime, signal, and sys.

## Signal Handler
A signal handler function `signal_handler` is defined to handle SIGINT signals (typically generated by the user pressing Ctrl+C). When this signal is received, the script stops the exemplar and exits.

## Main Execution
The main execution of the script is encapsulated within the `if __name__ == '__main__':` block.

### Database Setup
The script first sets up a database interface with either 'timescale' or 'elastic' (the 'timescale' option is uncommented in the provided code). It then creates two tables, 'exemplar' and 'run', in the database.

### Exemplar Setup
The script initializes a SWIM exemplar with `auto_start=True`, starts a run, and then sleeps for 5 seconds.

### Strategy Setup
A `SwimStrategy` object is created with the exemplar as an argument. The script then retrieves various schemas and options from the strategy.

### Exemplar Registration
The exemplar's name is retrieved, and the exemplar is added to the 'exemplar' table in the database, along with its monitor schema, execute schema, and adaptation options schema.

### Main Loop
The script enters a loop where it sleeps for 5 seconds, then monitors, analyzes, plans, and executes strategies based on the SWIM exemplar. The results of each run are stored in the 'run' table in the database. The loop continues indefinitely, as the `flag` variable is always set to `True`.

## Note
The script uses dummy data for the execute parameters. In a real-world scenario, these parameters would be obtained from a trained model.


# database.py

## Overview
The `DatabaseInterface` class provides a unified interface for interacting with different types of databases. It supports both TimescaleDB and Elasticsearch databases.

## Class Initialization
The `__init__` method initializes the class with a `databaseName` parameter. Depending on the `databaseName` provided, it creates an instance of either `TimeScaleDB` or `ElasticsearchDB`.

## Methods

### create_table
The `create_table` method creates a table or index (in the case of Elasticsearch) with the given `table_name` in the selected database.

### add_exemplar
The `add_exemplar` method adds an exemplar to the selected database. It takes the exemplar's `name`, `monitor_schema`, `execute_schema`, and `adaptation_options_schema` as parameters. For TimescaleDB, it creates an `ExemplarDB` object before adding it to the database. It returns the ID of the added exemplar.

### add_run
The `add_run` method adds a run to the selected database. It takes several parameters including `tt` (adaptive time), `exemplar_id`, `monitored_data`, `analysis_data`, `adaptation_options`, `plan_data`, and `execute_data`. For TimescaleDB, it creates a `RunDB` object before adding it to the database. For Elasticsearch, it creates a document and stores it in the 'run' index, then retrieves the exemplar document and updates it with the run ID.

### get_exemplar_by_name
The `get_exemplar_by_name` method retrieves an exemplar from the selected database by its name. Currently, it only supports this operation for TimescaleDB.

## Note
The class uses global variables `database` and `db` to store the database type and database instance respectively. This is not a recommended practice as it can lead to issues with variable scope and mutability. A better approach would be to use instance variables (e.g., `self.database` and `self.db`).

# Interface

Database Interface Documentation
Introduction
The DatabaseInterface class serves as an abstraction layer for interacting with different types of databases. It provides a consistent API for the rest of the application, making it easier to switch between different databases or add support for new ones in the future.

Initialization
Upon instantiation, the DatabaseInterface class takes a string argument that specifies the type of database to be used. Depending on this argument, an appropriate database object is created.

Table Creation
The class provides a method for creating a table in the database. The specific operation performed (creating a table or an index) depends on the type of database being used.

Exemplar Addition
An exemplar, a representative example of a data set, can be added to the database using a dedicated method. This method accepts several arguments that define the exemplar. The way the exemplar is added to the database depends on the type of database.

Run Addition
A run, representing a single execution instance of a process, can be added to the database using a specific method. This method accepts several arguments that define the run. The way the run is added to the database depends on the type of database.

Retrieving Exemplars by Name
The class also provides a method to retrieve an exemplar from the database by its name.

# TimeScaleDB Class Documentation

The `TimeScaleDB` class provides an interface for interacting with a TimescaleDB database. It includes methods for creating tables, adding exemplars and runs, and retrieving exemplars by name.

## Class Initialization

```python
def __init__(self, host='localhost', port=5432, user

="

admin", password="admin", dbname="dbname"):
```

The constructor establishes a connection to the TimescaleDB database using the provided parameters. If no parameters are provided, it defaults to a local database with the name "dbname" and user credentials "admin".

## Creating Tables

```python
def create_table(self, table_name):
```

This method creates a table in the database. The `table_name` parameter should be either "exemplar" or "run". The structure of these tables is predefined in the method.

## Adding Exemplars

```python
def add_exemplar(self, content):
```

This method adds an exemplar to the "exemplar" table. The `content` parameter should be an object with `name`, `monitor_schema`, `execute_schema`, and `adaptation_options_schema` attributes. If an exemplar with the same name already exists, the method does nothing.

## Adding Runs

```python
def add_run(self, content: RunDB):
```

This method adds a run to the "run" table. The `content` parameter should be an instance of `RunDB` with `run_time`, `exemplar_id`, `monitor_data`, `analysed_data`, `adaptation_options`, `plan_data`, and `execute_data` attributes.

## Getting Exemplars by Name

```python
def get_exemplar_by_name(self, exemplar_name):
```

This method retrieves an exemplar from the "exemplar" table by its name. The `exemplar_name` parameter should be an object with a `name` attribute. If no exemplar with the given name exists, the method returns `None`.


#Elastic Search

# ElasticsearchDB

The `ElasticsearchDB` class provides an interface for interacting with an Elasticsearch database. It includes methods for creating indices, adding exemplars, storing and retrieving documents, and more.

## Class Initialization

```python
def __init__(self, host='localhost', port=9200, scheme='http'):
```

The constructor establishes a connection to the Elasticsearch database using the provided parameters. If no parameters are provided, it defaults to a local database with the port 9200 and HTTP scheme.

## Creating Indices

```python
def create_index(self, index_name):
```

This method creates an index in the database if it does not already exist. The `index_name` parameter specifies the name of the index.

## Adding Exemplars

```python
def add_exemplar(self, exemplar_name, monitor_schema, execute_schema, adaptation_options_schema):
```

This method adds an exemplar to the "exemplar" index. The `exemplar_name`, `monitor_schema`, `execute_schema`, and `adaptation_options_schema` parameters specify the attributes of the exemplar. If an exemplar with the same name already exists, the method does nothing.

## Storing Documents

```python
def store_document(self, index_name, document):
```

This method stores a document in the specified index. The `index_name` parameter specifies the index, and the `document` parameter specifies the document to store.

## Deleting Indices

```python
def delete_indices(self, indices):
```

This method deletes the specified indices from the database. The `indices` parameter specifies the indices to delete.

## Getting Exemplar ID

```python
def get_exemplar_id(self, exemplar_name):
```

This method retrieves the ID of an exemplar with the specified name. The `exemplar_name` parameter specifies the name of the exemplar.

## Getting Documents

```python
def get_document(self, index_name, doc_id):
```

This method retrieves a document from the specified index. The `index_name` parameter specifies the index, and the `doc_id` parameter specifies the ID of the document.

## Updating Documents

```python
def update_document(self, index_name, doc_id, update_script):
```

This method updates a document in the specified index. The `index_name` parameter specifies the index, the `doc_id` parameter specifies the ID of the document, and the `update_script` parameter specifies the update script.

## Getting Runs by Exemplar

```python
def get_runs_by_exemplar(self, exemplar_id, start_time=None, end_time=None):
```

This method retrieves runs associated with the specified exemplar. The `exemplar_id` parameter specifies the ID of the exemplar, and the `start_time` and `end_time` parameters specify the time range of the runs.

## Checking Existence

```python
def exists(self, exemplar_name, doc_id):
```

This method checks whether a document with the specified ID exists in the specified index. The `exemplar_name` parameter specifies the index, and the `doc_id` parameter specifies the ID of the document.

# How to run Docker Compose

The provided `docker-compose.yml` file defines four services: `timescaledb`, `grafana`, `elasticsearch`, and `kibana`. These services are set up to run in separate Docker containers and communicate with each other.

Here's a brief explanation of each service:

1. **timescaledb**: This service uses the `timescale/timescaledb:latest-pg15` image to run a TimescaleDB instance, which is a time-series database built on PostgreSQL. The database is exposed on port 5432 and is configured with an admin user and a database named `dbname`.

2. **grafana**: This service uses the `grafana/grafana:10.0.2` image to run a Grafana instance, which is a multi-platform open-source analytics and interactive visualization web application. It's exposed on port 3001 and is configured to allow anonymous admin access.

3. **elasticsearch**: This service uses the `docker.elastic.co/elasticsearch/elasticsearch:8.12.0` image to run an Elasticsearch instance, which is a search and analytics engine. It's exposed on port 9200 and is configured to run as a single-node cluster with security features disabled.

4. **kibana**: This service uses the `docker.elastic.co/kibana/kibana:8.12.0` image to run a Kibana instance, which is a data visualization dashboard for Elasticsearch. It's exposed on port 5601 and is configured to connect to the Elasticsearch service.

To run these services, follow these steps:

1. Open your terminal.

2. Navigate to the directory containing your `docker-compose.yml` file. You can do this by running the command `cd <directory-path>`, where `<directory-path>` is the path to the directory containing your `docker-compose.yml` file.

3. Once you're in the correct directory, run the command `docker-compose up -d`. This command will start the services defined in your `docker-compose.yml` file in detached mode, meaning they'll run in the background.

Remember to replace `<directory-path>` with the actual path to your directory.
