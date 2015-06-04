All URIs are relative to server address.
## Creating new query search
NLP system should be consistent in state on beginning of each test, meaning that learning feature should be disabled to have always same results returned. It should use test database being snapshot of production one in the moment of test creation.

1. There is sent GET request to /queries and amount of existing requests is stored
2. There is created POST request with search query data and sent to queries. It should be feeded with relatively small amounts of url, best if they would be mocked by local server, feeding always the same set of webpages, also being independent from network connection then.
3. There is returned object with query details, which are checked whether are correct
4. There is created GET request to /queries to check if amount of existings requests incremented.
5. There is created GET request to /queries/owner_id=${owner_id} to check if subject is correctly assigned
6. There is created GET request to /queries/query_id={$query_id} from p. 3 to check if query is correctly identified in system.  
6a. Query status is being checked to be either ready or transitioned to running or finished. If status returned is ready, they should be queued intervaled call checks to check if query is running. Basing on that tests can be running in local environment, there should be no delays in running the query and any ones are indicating scrapyd errors.  
6b. If query status is finished, there should be made an API call to results/{query_id} and result set or URIs should be compared with predefined set satisfying search. 
7. Keywords returned from backend in p.3 should be compared with raw API call to NLP service and results should be compared with each other.


