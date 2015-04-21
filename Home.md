# Abstract #
Presented system should fill in gap pointed out by a client and meet his requirements. It has been told that there's no distributed web crawler working in p2p architecture allowing to both process semantically user requests given in his natural language and giving user a possibility of live updates in user-friendly way. 
System should use existing tools and links them together to achieve most from the required goals. It is being built on technical stack: MongoDB, Scrapy, OpenNLP, Node.js + Angular.js with aid of Jenkins to provide CI. 

## Functional requirements ##
* User and his requests should be identifiable by system.
* User should have possibility to preview all of his previous and actual queries; their statuses and results.
* User communicates with system using natural language(english) and optionally starting set of urls to begin crawling with.
* System should provide feedback in web client about query status and its' result.
* System should provide semantic processing mechanism transforming natural language query into vectors of keywords and stripped forms of nouns and verbs (with aid of OpenNLP)
* System should allow crawling WWW resources and scrape them basing on their content and meta-content to distributed database.
* Optionally system should have implemented learning mechanism, allowing to preload database with semantic data, and to categorize words into proper categories, thus providing better user experience from using the product.

## Use cases ##

[[images/IOSR_use_cases.png]]
# Architecture #

[[images/IOSR_architecture.png]]

# Flow diagram #

[[images/IOSR_flow.png]]

