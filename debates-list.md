## Debates List Page (D.B. 1.0)


### Basic Query

The user enters the URL:

``http://oireachtas.ie/debates/{house}``

where ``house`` is one of ``dail``, ``seanad`` or ``committees``

### API request

The CMS resolves the URL to the following GET request:

``http://data.oireachtas.ie/debates/{house}.json``

As this is a public facing endpoint, other users may request the same data. [_For consideration: should users be required to register to use an access token?_]

By default this query will return data for the most recent 10 days of debate.

Parameters:

  1. ``start``

  The start date for date range queries.

  Optional

  ISO 8601 date format ("2016-08-03")

  2. ``end``

  The end date for date range queries.

  Optional

  ISO 8601 date format ("2016-08-03")

  3. ``query``

  Search terms for full(ish) text search queries.

  Optional

  Format TBD.



### Response

Sample response below, full response can be downloaded from:

https://github.com/Oireachtas/api/blob/master/data/debate-list.json

```json
{
  "debateList": {
    "head": {
      "chamber": {
        "name": "D\u00c1IL \u00c9IREANN",
        "uri": "/ie/oireachtas/house/dail"
      },
      "dateRange": {
        "end": "2015-11-12",
        "start": "2015-11-12"
      },
      "query": null
    },
    "results": [
      {
        "debateRecord": {
          "date": "2015-11-12",
          "debateSections": [
            {
              "debateSection": {
                "context": null,
                "heading": "Prelude",
                "parentDebateSection": null,
                "speechCount": 0,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_1"
              }
            },
            {
              "debateSection": {
                "context": null,
                "heading": "Ceisteanna - Questions",
                "parentDebateSection": null,
                "speechCount": 0,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_2"
              }
            },
            {
              "debateSection": {
                "context": null,
                "heading": "Priority Questions",
                "parentDebateSection": null,
                "speechCount": 0,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_3"
              }
            },
            {
              "debateSection": {
                "context": null,
                "heading": "Heritage Council Funding",
                "parentDebateSection": {
                  "heading": "Priority Questions",
                  "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_3"
                },
                "speechCount": 6,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_4"
              }
            },
```
