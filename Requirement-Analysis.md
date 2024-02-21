# Why database for UPISAS? 

A database for UPISAS would serve as a central repository for all data related to the management of the exemplars, supporting UPISAS in its goal of providing effective autonomic management. A well-designed database would allow UPISAS to:

**1. Monitor Exemplars:** Store and track the status and performance of each exemplar over time. This is crucial for understanding the behavior of the exemplars and making informed decisions about how to manage them.

**2. Compare a run:** Compare different runs of a particular exemplar through time to help visualize how the exemplar is performing and help compare strategies.

   * Analyze Performance: Analyze the performance data of the exemplars to identify trends, and detect anomalies. This can help UPISAS to proactively manage the exemplars and prevent potential issues.

   * Plan and Execute Actions: Store the goals and strategies for each exemplar, which guide the actions that UPISAS takes to manage the exemplars. The database can also store logs of the actions that UPISAS has taken, providing a record of its management activities.

**3. Support Scalability:** As UPISAS manages more exemplars, the amount of data it needs to handle will increase. A scalable database can grow with UPISAS, ensuring that it can continue to manage the exemplars effectively.

**4. Facilitate Reporting and Visualization:** The data stored in the database can be used to generate reports and visualizations about the exemplars and their management. This can provide valuable insights for users or administrators.

# What kind of data will you be storing? 

 1. **Exemplar Information(static information):** This includes details about each exemplar, its ID, Schema and configuration settings, and performance metrics.

 2. **Exemplar Dynamic Information(Run):** A concept of a run, i.e., a run starts an exemplar, then attaches a strategy to it and runs it. The strategy could have several iterations, input, output, and context for the strategy are important.

