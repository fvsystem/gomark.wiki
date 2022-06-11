These are some ideias I think the cli should have
 
- This cli should be able to read configurations of tests through properties sent to command
- This cli should be able to read configurations of tests through yml files (json too?)
- This cli should be able to generate reports to html, pdf and json files
- This cli should be able to mount graphs with latency (average, max, min, standard deviation), size of data sent, and number of requests
- This cli should be able to read json files (yml too?) to mount body and header fields on http
- This cli should be open to the possibility to use other protocols
- This cli should be able to compare n number of hosts
 
Some of properties of test that should be possible to configure:
- method (default GET)
- host(s) to be tested (default localhost)
- port to be tested (default 8080)
- header of request
- body of request
- number of threads (default 1)
- duration of test (default 10s)
- threshold of errors to stop test (default 20%)
- file of configuration
- file of body
- file oj json
- query
- file of query
- parametes
- file of parameters
