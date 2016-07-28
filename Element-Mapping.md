### Element Mapping

** Page: **
``http://oireachtas.ie/debates/{house}``

Element | Data
------------ | -------------
![](https://github.com/Oireachtas/api/blob/master/resources/date.PNG "date") | ``response['results']['bindings'][0]['date']['value']``
![](https://github.com/Oireachtas/api/blob/master/resources/heading.PNG "date")| ``response['results']['bindings'][0]['heading']['value']``
_heading href_ | ``response['results']['bindings'][0]['dbsect']['value']``
![](https://github.com/Oireachtas/api/blob/master/resources/view-debate.PNG "date") | ``response['results']['bindings'][0]['debateRecord']['value']``


** Page: **
``http://oireachtas.ie/debates/{house}/{date}``

Element | Data
------------ | -------------
