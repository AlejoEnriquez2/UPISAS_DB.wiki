# Data Visualisation using Kibana

### Getting Started with Kibana Lens
Kibana Lens is a drag-and-drop interface that allows you to easily create visualizations of your data in Kibana. This documentation will guide you through the steps of creating your first visualization with Kibana Lens.

### Prerequisites
An Elasticsearch cluster
Kibana 7.6 or later
Creating a Visualization
Open the Kibana Lens editor.

* Open the Kibana main menu by clicking the menu button on the top left.
* Select Dashboard.
* Click Create dashboard to create a new dashboard.
* Click Create visualization to create a new visualization.
This opens the Lens drag-and-drop editor.
Select your data.

On the left side of the editor, you can select the indices you want to use for your visualization.
Below that, you'll see a list of fields that are available in the documents in the selected indices.
Drag and drop a field into the visualization area.

Kibana Lens will try to guess how you want to visualize the field.
You can also click on the suggestions that appear below the visualization area for different visualization options.
Configure the visualization.

You can change the interval of the chart, the metric you want to visualize, and the color of the chart.
You can find these options on the right side of the editor.
Save and share your visualization.

When you're happy with your visualization, you can save it and add it to the dashboard by clicking Save and return on the top right.
You can also share your visualization with others by clicking the Share button in the toolbar.


[This is a Youtube video from the official site of ElasticSearch explaining how to create your first visualization with Kibana](https://www.youtube.com/watch?v=DzGwmr8nKPg)


### Visual Step by Step example of UPISAS with KIBANA

1. We start with the home page of KIBANA at localhost:5601 address
[![Screenshot-2024-02-21-at-22-23-35.png](https://i.postimg.cc/mkThKCns/Screenshot-2024-02-21-at-22-23-35.png)](https://postimg.cc/mz6bHzRX)

2. From there we click on the menu bar on the top left and select **Dashboard**
[![Screenshot-2024-02-21-at-22-24-00.png](https://i.postimg.cc/yNwLhYb9/Screenshot-2024-02-21-at-22-24-00.png)](https://postimg.cc/3yFjY77J)

3. Next step would be to create a **Data View**
[![Screenshot-2024-02-21-at-22-24-34.png](https://i.postimg.cc/NfS2j991/Screenshot-2024-02-21-at-22-24-34.png)](https://postimg.cc/tYd4rgzT)

4. To create a data view, we have to give a name, specify the index pattern( we specify the indices that we are using, in our case it would be the exemplar and run indices. Specify the Timestamp field either include the timestamp or not and click on save data view to Kibana.
[![Screenshot-2024-02-21-at-22-25-01.png](https://i.postimg.cc/G2ghgVvk/Screenshot-2024-02-21-at-22-25-01.png)](https://postimg.cc/5YvV6P70)

5. In the bottom right view we get a Saved message, indicating that the data view has been configured.
[![Screenshot-2024-02-21-at-22-25-08.png](https://i.postimg.cc/261VYCkH/Screenshot-2024-02-21-at-22-25-08.png)](https://postimg.cc/1nZ9chN6)

6. From there we click on create visualisation
[![Screenshot-2024-02-21-at-22-25-26.png](https://i.postimg.cc/NF4hPr3Z/Screenshot-2024-02-21-at-22-25-26.png)](https://postimg.cc/BPXwjtQC)

7. On the left panel we can search for properties saved or persisted in the database and drag and drop them to the right panel where we have the horizontal and vertical axis for instance in the below diagram, we see that the executed data i.e. dimmer_factor and server_number are visualised in the vertical axis with the adaptive time as the horizontal axis
[![Screenshot-2024-02-21-at-22-48-47.png](https://i.postimg.cc/gJFfzDdf/Screenshot-2024-02-21-at-22-48-47.png)](https://postimg.cc/7C9BXS5V)

8. We can also look for other properties to add from the left panel
[![Screenshot-2024-02-21-at-22-48-57.png](https://i.postimg.cc/FsBCFZVD/Screenshot-2024-02-21-at-22-48-57.png)](https://postimg.cc/0b70c73w)

9. We can change the view type like below where we can choose to view it in a table form. We have different options to view as shown in the video.

[![Screenshot-2024-02-21-at-22-51-33.png](https://i.postimg.cc/G3MqzQVd/Screenshot-2024-02-21-at-22-51-33.png)](https://postimg.cc/DmXrwq7M)


# Grafana Visualization


For the connection with the database, you can follow the next guide. 
1. Open grafana on a browser. 
`http://localhost:3001/`

2. Login with the credentials
- User: admin
- Password: admin
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i1.png?raw=true" width="700">


3. Click on DASHBOARDS
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i2.png?raw=true" width="700">

4. Click on + Add Visualization
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i3.png?raw=true" width="700">


5. Click in Configure a New Data Source
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i4.png?raw=true" width="700">


6. Find PostgreSQL on the list of data sources and click on it
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i5.png?raw=true" width="700">


7. Add the information as it follows:
- Host: db_dockers-timescaledb-1:5432
- Database: dbname
- User: admin
- Password: admin

And disable the TLS/SSL Mode

<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i6.png?raw=true" width="700">


8. Test the connection and click on Build a Dashboard button on the upper right corner
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i7.png?raw=true" width="700">

9. Select the data source you just created and on the Query tab, put **run** on the Table field, and ***** on the Column. Then click on Run Query, and on the index bellow the graph select ony **run_time** to have relevant information about the time it took to process each run. 
<img src="https://github.com/AlejoEnriquez2/UPISAS_DB/blob/master/manual/i11.png?raw=true" width="700">




