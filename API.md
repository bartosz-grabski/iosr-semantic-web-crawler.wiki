We're using snake_case in methods naming.
We're not supporting partial context return, always returning full json object representation. 

Pagination: Supported by default. Parameters: since_id, count. Returning fields: 
status: 200/206(partial content), 
content-range: ${since_id}-${achieved_id}/${all_objects_available}.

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

Resources:
* Users
* Queries
* 