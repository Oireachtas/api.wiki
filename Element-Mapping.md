### Element Mapping

** Page: **
``http://oireachtas.ie/debates/{house}``

Element | Data
------------ | -------------
![debate date](https://github.com/Oireachtas/api/blob/master/resources/list-debate-date.PNG "date") | ``response['results']['bindings'][0]['date']['value']``
![heading](https://github.com/Oireachtas/api/blob/master/resources/list-debate-heading.PNG "heading")| ``response['results']['bindings'][0]['heading']['value']``
_heading href_ | ``response['results']['bindings'][0]['dbsect']['value']``
![view debate](https://github.com/Oireachtas/api/blob/master/resources/view-debate.PNG "view debate") | ``response['results']['bindings'][0]['debateRecord']['value']``


** Page: **
``http://oireachtas.ie/debates/{house}/{date}``

``root`` below refers to the root node for the XML file returned in the response.
``dbsect`` refers to a node address relative to its parent debateSection element
``speech`` refers to a node address relative to its parent speech element

``akn`` is the Akoma Ntoso namespace:

``http://docs.oasis-open.org/legaldocml/ns/akn/3.0/CSD13``

See https://github.com/Oireachtas/ontology/blob/master/debates/AK-dail-2015-11-12-v2.xml for an example Debates XML file.

Element | Data
------------ | -------------
![debate chamber](https://github.com/Oireachtas/api/blob/master/resources/debate-chamber.PNG "debate-chamber") | root//akn:preface/akn:block[@name='proponent_ga']/akn:docProponent/text()
![debate date](https://github.com/Oireachtas/api/blob/master/resources/debate-date.PNG "debate-date") | root//akn:preface/akn:block[@name='date_en']/akn:docDate/text() **OR** root//akn:preface/akn:block[@name='date_en']/akn:docDate/@date
![debate date](https://github.com/Oireachtas/api/blob/master/resources/debate-date.PNG "debate-date") | root//akn:preface/akn:block[@name='date_en']/akn:docDate/text() **OR** root//akn:preface/akn:block[@name='date_en']/akn:docDate/@date
![debate heading](https://github.com/Oireachtas/api/blob/master/resources/debate-heading.PNG "debate-heading") | root//akn:debateSection/akn:heading/text()
_debate heading anchor value_ | root//akn:debateSection[./akn:heading]/@eId
![speaker quill text](https://github.com/Oireachtas/api/blob/master/resources/speaker-quill.PNG "speaker-quill") | dbsect/akn:speech/akn:from/text()
_speaker anchor value_ | dbsect/akn:speech/@eId
_URI of speaker_ | root//akn:TLCPerson[@eId=substring(//akn:speech/@by, 2)]/@href
![Minister uri](https://github.com/Oireachtas/api/blob/master/resources/minister-quill.PNG "minister-quill") | root//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@href
![speaker info name](https://github.com/Oireachtas/api/blob/master/resources/speaker-info-name.PNG "speaker-info-name") | root//akn:TLCPerson[@eId=substring(//akn:speech/@by, 2)]/@showAs
![speaker info role](https://github.com/Oireachtas/api/blob/master/resources/speaker-info-role.PNG "speaker-info-role") | root//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@showAs
![debate paragraph](https://github.com/Oireachtas/api/blob/master/resources/debate-paragraph.PNG "debate-paragraph") | speech/akn:p
_debate paragraph anchor value_ | speech/akn:p/@eId
_debate procedural text_ | debate/akn:summary
_debate procedural text anchor value_ | debate/akn:summary/@eId
