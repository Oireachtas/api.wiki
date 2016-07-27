## Debates List Page (D.B. 1.0)


### Basic Query
The user enters the URL:

``http://oireachtas.ie/debates/{house}``

where ``house`` is one of ``dail``, ``seanad`` or ``committees``

The CMS resolves the URL to the following GET request:

``http://data.oireachtas.ie/debates/{house}.json``

As this is a public facing endpoint, other users may request the same data. [_For consideration: should users be required to register to use an access token?_]

### SPARQL query

The REST server resolves the request as the following SPARQL query:

```sparql
PREFIX OIR: <http://oireachtas.ie/ontology#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

select ?debateRecord ?date ?chamberURI ?dbsect ?heading where
        {
    BIND("dail" as ?chamber)
    BIND(
        URI(CONCAT("http://oireachtas.ie/house/", ?chamber))
            as ?chamberURI).

    { select ?debateRecord ?date where {?debateRecord a OIR:DebateRecord;
        dcterms:date ?date;
                OIR:inChamber ?chamberURI.}
    order by DESC(?date)
        limit 10}
    ?debateRecord OIR:part ?dbsect.
    ?dbsect dcterms:title ?heading.
}
```

### Response

This retrieves the following data, in json format, which the server sends on to the client:

```
json
{
  "head": {
    "vars": [
      "debateRecord",
      "date",
      "chamberURI",
      "dbsect",
      "heading"
    ]
  },
  "results": {
    "bindings": [
      {
        "date": {
          "datatype": "http://www.w3.org/2001/XMLSchema#date",
          "type": "literal",
          "value": "2015-12-02"
        },
        "debateRecord": {
          "type": "uri",
          "value": "http://oireachtas.ie/ie/oireachtas/debateRecord/dail/2015-12-02"
        },
        "chamberURI": {
          "type": "uri",
          "value": "http://oireachtas.ie/house/dail"
        },
        "heading": {
          "type": "literal",
          "value": "Child and Family Agency Funding"
        },
        "dbsect": {
          "type": "uri",
          "value": "http://oireachtas.ie/ie/oireachtas/debateRecord/dail/2015-12-02/dbsect_10"
        }
      },
...]
}
```

