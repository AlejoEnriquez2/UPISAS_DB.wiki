

The database was implemented in two ways. The first one used a **document-based (NoSQL)** approach, while the other was implemented using a **relational database**. The primary criterion was having a database that supports time-series data, as the run, which is the dynamic information, needed to be stored in a time-series data format. We considered multiple options for each type: Prometheus, Elastic, Postgres, and Timescale. An in-depth analysis of these options and our final decision has been included.

A document-oriented database (NoSQL) is designed to be scalable and flexible. It can handle a variety of data types and structures, making it a good choice if the data is not strictly structured as its the case for exemplars interacting with UPISAS. 

We were also discussing the possibility of using a hybrid database but we’ve ruled that out due to several reasons. Difficulty to manage different databases and increase in complexity as well.