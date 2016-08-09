# Debates List, Filter and Search API

1. [Query](#query)
2. [Response Fields](#response-fields)
3. [Sample Response](#sample-response)


## Query

The user enters the URL:

``http://oireachtas.ie/debates/{house}``

where ``house`` is one of ``dail``, ``seanad``, ``committees`` or ``all`` (use ``all`` to search across all Houses and committees)

### API request

The CMS resolves the URL to the following GET request:

``http://data.oireachtas.ie/debates/{house}.json``

As this is a public facing endpoint, other users may request the same data. [_For consideration: should users be required to register to use an access token?_]

By default this query will return data for the most recent 10 days of debate sorted in date descending order (ie, most recent day will be first).

Parameters:

``start`` | The start date for date range queries.
-----|-----
Optional | ISO 8601 date format ("yyyy-mm-dd")


``end`` | The end date for date range queries.
-----|-----
Optional | ISO 8601 date format ("yyyy-mm-dd")


``query`` | Search terms for full(ish) text search queries.
-----|-----
Optional | Format TBD.

``by`` | Filter by speaker.
-----|-----
Optional | URI.

``as`` | Filter by speaker title.
-----|-----
Optional | URI.

``filter`` | Filter by keyword.
-----|-----
Optional | 1+ strings separated by commas (","). 

``skip`` | skip n records.
-----|-----
Optional | Integer (default=0).

``limit`` | Limit results to n records.
-----|-----
Optional | integer (default=10).

``resource`` | Apply limits/skip to this type of record.
-----|-----
Optional | "debateSection" or "debateRecord" (default).

``sort_on`` | Sort records on this field.
-----|-----
Optional | "date" (default).

``sort_order`` | Sort records by ascending or descending.
-----|-----
Optional | "asc" or "desc" (default).


## Response Fields

Field | Data type | Occurs | Content | Default
---|---|---|---|----
head | dict | 1 | query metadata | -
results | array (debateRecord[0+]) | 1 | query content | -
chamber | dict (showAs [1], uri [1]) | 0-1 | house or committee | -
by | dict (showAs [1], uri [1]) | 0-1 | a speaker | -
as | dict (showAs [1], uri [1])| 0-1 | a speaker title | -
showAs | string | 1 | human readable representation of resource | -
uri | URI | 1 | URI of resource | -
counts | dict (debateRecordCount [1], debateSectionCount [1])| 1 | counts of resources | -
debateRecordCount | integer | 1 | total number of days of debate | -
debateSectionCount | integer | 1 | total number of individual debates | -
dateRange | dict (start [1], end[1]) | 0-1 | date range query start and end dates | -
start | xsdDate | 1 | start date | -
end | xsdDate | 1 | end date | -
limit | integer | 1 | max no. of results returned | 10
skipped | integer | 0 | skipped no. of results | 0
resource | string | 1 | resource subjected to sort, limit or skip query | "debateRecord"
sort | dict (on [1], order [1]) | 1 | sort field and order | -
on | string | 1 | field sorted | "date"
order | string | 1 | order sorted | "desc"
debateRecord | dict (chamber [1], date [1], debateSections [0+], debateSectionCount [1], uri[1]) | 0+ | Record of debates for a date | -
date | xsdDate | 1 | the date of a debateRecord | -
debateSections | array (debateSection [0+]) | 1 | List of debates for a day | -
debateSection | dict (containsDebate [1], context [0-1], parentDebateSection [0-1], showAs[1], speechCount[1], uri [1]) | 0+ | an individual debate (with a heading) | -
containsDebate | boolean | 1 | Whether debateSection has content (ie, ``<speech>``, ``<p>`` or ``<summary>`` elements) | -
context | string (TBD) | 0-1 | The context of a successful text search query | -
parentDebateSection | dict (uri [1], showAs [1]) | 0-1 | For nested debates (sub-headings), the parent debateSection | -
filters | dict (filter [1+]) | 0+ | list of keywords applied to filter query | -
filter | string | 1+ | an individual keyword filter | -


## Sample Response

Sample response below, full response can be downloaded from:

https://github.com/Oireachtas/api/blob/master/data/debate-list.json



```json
{
  "debateList": {
    "head": {
      "as": {
        "showAs": null,
        "uri": null
      },
      "by": {
        "showAs": null,
        "uri": null
      },
      "chamber": {
        "showAs": "D\u00c1IL \u00c9IREANN",
        "uri": "/ie/oireachtas/house/dail"
      },
      "counts": {
        "debateRecordCount": 1,
        "debateSectionCount": 27
      },
      "dateRange": {
        "end": "2015-11-12",
        "start": "2015-11-12"
      },
      "limit": 1,
      "query": null,
      "resource": "debateRecord",
      "skipped": 0,
      "sort": {
        "on": "date",
        "order": "desc"
      }
    },
    "results": [
      {
        "debateRecord": {
          "chamber": {
            "showAs": "D\u00c1IL \u00c9IREANN",
            "uri": "/ie/oireachtas/house/dail"
          },
          "date": "2015-11-12",
          "debateSectionCount": 27,
          "debateSections": [
            {
              "debateSection": {
                "containsDebate": true,
                "context": null,
                "parentDebateSection": null,
                "showAs": "Prelude",
                "speechCount": 0,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_1"
              }
            },
            {
              "debateSection": {
                "containsDebate": false,
                "context": null,
                "parentDebateSection": null,
                "showAs": "Ceisteanna - Questions",
                "speechCount": 0,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_2"
              }
            },
            {
              "debateSection": {
                "containsDebate": false,
                "context": null,
                "parentDebateSection": null,
                "showAs": "Priority Questions",
                "speechCount": 0,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_3"
              }
            },
            {
              "debateSection": {
                "containsDebate": true,
                "context": null,
                "parentDebateSection": {
                  "showAs": "Priority Questions",
                  "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_3"
                },
                "showAs": "Heritage Council Funding",
                "speechCount": 6,
                "uri": "/akn/ie/debateRecord/dail/2015-11-12/debate/dbsect_4"
              }
            },
```
