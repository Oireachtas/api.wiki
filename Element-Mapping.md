### Element Mapping

** Page: **
``http://oireachtas.ie/debates/{house}``


Element | Data
------------ | -------------
![](../blob/master/date.PNG "date") | ``response['results']['bindings'][0]['date']['value']`` 
![](heading.PNG "date")| ``response['results']['bindings'][0]['heading']['value']``
_heading href_ | ``response['results']['bindings'][0]['dbsect']['value']``
![](view-debate.PNG "date") | ``response['results']['bindings'][0]['debateRecord']['value']``

Element | Data 
 -- | -- 


![](../date.PNG "date") | ``response['results']['bindings'][0]['date']['value']`` 
![](heading.PNG "date")|response['results']['bindings'][0]['heading']['value']
heading href|response['results']['bindings'][0]['dbsect']['value']
![](view-debate.PNG "date")|response['results']['bindings'][0]['debateRecord']['value']

** Page: **
``http://oireachtas.ie/debates/{house}/{date}``

|Element|Data|
|-|-|
|![](debate-heading.PNG "debate heading")|response['results']['bindings'][0]['date']['value']|