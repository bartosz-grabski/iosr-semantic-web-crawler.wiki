We're using snake_case in methods naming.
We're not supporting partial context return, always returning full json object representation. 

Pagination: Supported by default.  
Parameters: since_id, count.  
Returning fields: 
* status: 200/206(partial content), 
* content-range: ${since_id}-${achieved_id}/${all_objects_available}.

We samehow have to manage crossdomain request passing, using some third party authentication service to provide user authentication between entities. @JSONP?

Common headers included in every request:
	X-RateLimit-Limit: integer
	X-RateLimit-Remaining: integer
	X-RateLimit-Reset: integer

We'll need to:
* Create new query
* Start/stop query execution
* Delete query, disable it
* Show query progress
* Show query results
* Search for queries using it's keywords/name/tags/whatever
* Show all users queries

Resources(also mongo collections):
* Queries: {query_id, owner_id, query_content, processed_content, crawling_interval, accuracy_cap, status}
* Results: {result_id, query_id, ...}

Crawler API:

* GET /queries  

Returns all existing queries from database in as a JSON array of objects. Returned objects contain:

    query_id: id of the query
    query_content : content posted by user
    processed_content : if already processed by openNLP, then this field contained processed contents  
    crawling_interval: sets minimal interval between scanning through all urls once more(equal to running whole scrapy job once more?), seconds  
    accuracy_cap: sets minimal accuracy to be met to qualify website to be stored in database.  
    status : running|finished|interrupted


* GET /queries/owner_id={owner_id}[/status={running|finished|interrupted|ready}  

Returns queries for given user id with optional filtering for its' state

* GET /queries/{query_id}

Returns status and result of a query in form of json containing all query fields:  

* POST /queries
  
Accepts json with Query object fields.  

Returns json:

    query_id : newly submitted query's id - also id in mongo collection.

* PUT /queries/{query_id}  
Allow to modify existing query with: changing its' status, modifying url range to parse, cleaning results. All in json. Should not be cared about for now.

* GET /results/{query_id}  
Returns scrapy results from database, or if job is unfinished, returns a message with 202 code and query status
