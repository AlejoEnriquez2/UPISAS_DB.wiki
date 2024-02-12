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

