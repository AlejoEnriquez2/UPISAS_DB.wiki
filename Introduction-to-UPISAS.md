UPISAS is a Python library designed to execute SAS exemplars and facilitate interaction with them. The library operates under the assumption that SAS exemplars are encapsulated within Docker containers, each featuring an HTTP server that UPISAS can invoke for interaction. The primary objective of UPISAS is to serve as a tool for comparing strategies applied to these exemplars, thereby enhancing the analysis and evaluation of their functionalities.


### UPISAS Architecture

[![Screenshot-2024-02-10-at-13-15-36.png](https://i.postimg.cc/NGXvB652/Screenshot-2024-02-10-at-13-15-36.png)](https://postimg.cc/6TBmhGVB)

The interaction between UPISAS  and a given SAS exemplar happens between the six endpoints seen in the diagram above. 

* **/monitor (GET)**: Returns a JSON object with a list of values of everything monitorable about the exemplar. For example, this could include the response time of requests for an exemplar of a web server.
* **/adaptation_options (GET)**: Returns a JSON object with the adaptation options/adaptation space, these are the configurable aspects of the exemplar/system
* **/execute (PUT)**: Executes an adaptation of the exemplar. A JSON object (likely originating from /adaptation_options) is included in the body of this HTTP request, specifying the adaptation you’d like to enact.
* **/monitor_schema (GET)**: Returns the JSON schema of the JSON object returned by the “monitor” endpoint. 
* **/execute_schema (GET)**: Returns the JSON schema of the JSON object returned by the “execute” endpoint.
* **/adaptation_options_schema (GET)**: Returns the JSON schema of the JSON object returned by the “adaptation_options” endpoint.

The following is an example description of how a SWIM exemplar interacts with the UPISAS interface using the given methods implemented in UPISAS(endpoints).

**Monitor (‘monitor’):** This method retrieves fresh data from the exemplar by sending a GET request to the "monitor" endpoint. The data is validated against a schema and then stored in the Knowledge object.

[![Screenshot-2024-02-20-at-21-30-04.png](https://i.postimg.cc/PJNDmJ9x/Screenshot-2024-02-20-at-21-30-04.png)](https://postimg.cc/H8DjmYpD)

**Execute (`execute`):** This method sends a PUT request to the "execute" endpoint of the exemplar to apply a given adaptation. The adaptation data is validated against a schema before being sent.

[![Screenshot-2024-02-20-at-21-31-37.png](https://i.postimg.cc/Qxy2gz9x/Screenshot-2024-02-20-at-21-31-37.png)](https://postimg.cc/F70CNDV2)

**Get Adaptation Options (`get_adaptation_options`): **This method retrieves the available adaptation options from the exemplar and stores them in the Knowledge object.

[![Screenshot-2024-02-20-at-21-32-56.png](https://i.postimg.cc/ZKWbhp6n/Screenshot-2024-02-20-at-21-32-56.png)](https://postimg.cc/VdcQqSGP)

**Get Schemas (`get_monitor_schema`, `get_execute_schema`, `get_adaptation_options_schema`):** These methods retrieve various schemas from the exemplar and store them in the Knowledge object.


**SWIM Monitor schema EXAMPLE**

[![Screenshot-2024-02-20-at-21-33-50.png](https://i.postimg.cc/432GM3nV/Screenshot-2024-02-20-at-21-33-50.png)](https://postimg.cc/JyXSHMNz)

**SWIM Adaptation schema EXAMPLE**

[![Screenshot-2024-02-20-at-21-34-51.png](https://i.postimg.cc/xjyxT4yF/Screenshot-2024-02-20-at-21-34-51.png)](https://postimg.cc/rzsCfgHS)


**SWIM Execute schema EXAMPLE**
[![Screenshot-2024-02-20-at-21-36-05.png](https://i.postimg.cc/CLbqV3Gz/Screenshot-2024-02-20-at-21-36-05.png)](https://postimg.cc/KRvzPss2)


