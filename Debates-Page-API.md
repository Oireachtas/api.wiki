# Debates Page API (D.B. 1.1.1)


##  Query
The user enters the clicks the "view debate" button on ``http://oireachtas.ie/debates/{house}`` or enters the URL

``http://oireachtas.ie/debates/{house}/{date}``

where ``house`` is Dáil, Seanad or committee name and ``date`` is the date of the debate.


## Response

The CMS resolves this URL to ``http://data.oireachtas.ie/debates/{house}/{date}/main.xml`` and sends this as a GET request to the API.

The API server retrieves the Akoma Ntoso XML file for the requested date and House or committee.

See https://github.com/Oireachtas/ontology/blob/master/debates/AK-dail-2015-11-12-v2.xml for an example Debates XML file.




