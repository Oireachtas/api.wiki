## Debates Page (D.B. 1.1.1)


###  Query
The user enters the clicks the "view debate" button on ``http://oireachtas.ie/debates/{house}`` or enters the URL

``http://oireachtas.ie/debates/{house}/{date}``

where ``house`` is Dáil, Seanad or committee name and ``date`` is the date of the debate.

### Debates XML

The CMS resolves this URL to ``http://data.oireachtas.ie/debates/{house}/{date}/main.xml`` and sends this as a GET request to the API.

#### response

The API server retrieves the Akoma Ntoso XML file for the requested date and House or committee.

The API server makes the following SPARQL query:

### Contributors

The CMS sends the following GET request to retrieve data on Members who contributed to the debate, whether as speakers, committee meeting attendees or voters:

``http://data.oireachtas.ie/{house}/{date}?contrib=all``
