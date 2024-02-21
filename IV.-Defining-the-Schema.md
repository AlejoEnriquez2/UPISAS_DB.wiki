# Data
Each Exemplar can have multiple Run instances associated with it. When a new run is executed, you would create a new Run instance with the relevant data and add its ID to the runs list in the associated Exemplar.

This structure allows to easily retrieve all runs for a given exemplar, and also to retrieve the specific details of a given run. It also allows you to compare the MAPE-K strategy data across different runs and exemplars.

Based on the data required, we have drafted what the schema would look like below:

Exemplar

     id: Unique identifier for each exemplar
     name: Name of the exemplar
     monitor_schema: Schema for the monitor phase
     adaptation_options_schema: Schema for the adaptation options phase
     plan_schema: Schema for the plan phase
     execute_schema: Schema for the execute phase
     runs: A list of associated runs (this will be a list of Run IDs)

Run

     id: Unique identifier for each run
     timestamp: The time when the run was executed
     time: How many seconds the run took to be completed
     exemplar_id: The ID of the associated exemplar
     monitor_data: Data from the monitor phase
     analysed_data: Data from the analysis phase
     adaptation_options: Available options for adapting
     plan_data: Data from the plan phase
     execute_data: Data from the execute phase



***


The following is a class diagram for this system.


[![Screenshot-2024-02-21-at-15-17-37-1-1.png](https://i.postimg.cc/hjwvCNwB/Screenshot-2024-02-21-at-15-17-37-1-1.png)](https://postimg.cc/476Xy2sL)

In this logic, we have put that a particular exemplar can have multiple runs. Each run will only belong to a particular exemplar.
***

# Future versions

UPISAS database can also be extended by adding a USER entity. The following is the schema extended with the USER entity. In this schema, each User can have multiple Run instances associated with them, and each Run is linked to the User that executed it. This allows you to track which user executed each run, and also to retrieve all runs executed by a given user.

User

     id: Unique identifier for each user
     name: Name of the user
     email: Email of the user (optional)
     runs: A list of associated runs (this will be a list of Run IDs)

