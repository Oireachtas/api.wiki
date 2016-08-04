### Element Mapping

** Page: **
``http://oireachtas.ie/debates/{house}``

Element | Data
------------ | -------------
![debate chamber](https://github.com/Oireachtas/api/blob/master/resources/debates-list-chamber.PNG "debate chamber") | ``response['debateList']['head'][chamber']['showAs']``
![debate date](https://github.com/Oireachtas/api/blob/master/resources/list-debate-date.PNG "date") | ``response['debateList']['results'][n]['debateRecord']['date']``
![heading](https://github.com/Oireachtas/api/blob/master/resources/list-debate-heading.PNG "heading")| ``response['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['showAs']``
_heading href_ | ``response['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['uri']``
![view debate](https://github.com/Oireachtas/api/blob/master/resources/view-debate.PNG "view debate") | ``response['debateList']['results'][n]['debateRecord']['uri']``
![speech count](https://github.com/Oireachtas/api/blob/master/resources/speech-count.PNG "speech count") | ``response['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['speechCount']``
![speech count](https://github.com/Oireachtas/api/blob/master/resources/speech-count.PNG "speech count") | ``response['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['speechCount']``
![parent heading](https://github.com/Oireachtas/api/blob/master/resources/list-debate-parent-heading.PNG "parent heading")| ``response['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['parentDebateSection']['showAs']``
_parent heading href_ | ``response['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['parentDebateSection']['uri']``


** Page: **
``http://oireachtas.ie/debates/{house}/{date}``

``root`` below refers to the root node for the XML file returned in the response.
``dbsect`` refers to a node address relative to its parent debateSection element
``speech`` refers to a node address relative to its parent speech element

``akn`` is the Akoma Ntoso namespace:

``http://docs.oasis-open.org/legaldocml/ns/akn/3.0/CSD13``

See https://github.com/Oireachtas/ontology/blob/master/debates/AK-dail-2015-11-12-v2.xml for an example Debates XML file.

Element | Data | Example XML Data
------------ | -------------|-----
![debate chamber](https://github.com/Oireachtas/api/blob/master/resources/debate-chamber.PNG "debate-chamber") | root//akn:preface/akn:block[@name='proponent_ga']/akn:docProponent/text() | DÁIL ÉIREANN
![debate date](https://github.com/Oireachtas/api/blob/master/resources/debate-date.PNG "debate-date") | root//akn:preface/akn:block[@name='date_en']/akn:docDate/text() **OR** root//akn:preface/akn:block[@name='date_en']/akn:docDate/@date | Thursday, 12 November 2015
![debates page last update](https://github.com/Oireachtas/api/blob/master/resources/debates-page-last-update.PNG "debates-page-last-update") | root//akn:FRBRManifestation/akn:FRBRdate/@date | 2016-06-06T04:16:10.668776
![debate heading](https://github.com/Oireachtas/api/blob/master/resources/debate-heading.PNG "debate-heading") | root//akn:debateSection/akn:heading/text() | Priority Questions
_debate heading anchor value_ | root//akn:debateSection[./akn:heading]/@eId | dbsect_3
![speaker quill text](https://github.com/Oireachtas/api/blob/master/resources/speaker-quill.PNG "speaker-quill") | dbsect/akn:speech/akn:from/text() | Deputy Seán Ó Fearghaíl
_speaker anchor value_ | dbsect/akn:speech/@eId | spk_1
_URI of speaker_ | root//akn:TLCPerson[@eId=substring(//akn:speech/@by, 2)]/@href | /ie/oireachtas/member/Robert-Troy.D.2011-03-09/dail/31
![Minister uri](https://github.com/Oireachtas/api/blob/master/resources/minister-quill.PNG "minister-quill") | root//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@href | /ie/oireachtas/member/Heather-Humphreys.D.2011-03-09/dail/31/minister/arts__heritage__gaeltach`
![speaker info name](https://github.com/Oireachtas/api/blob/master/resources/speaker-info-name.PNG "speaker-info-name") | root//akn:TLCPerson[@eId=substring(//akn:speech/@by, 2)]/@showAs | Mr. Tom Fleming
![speaker info role](https://github.com/Oireachtas/api/blob/master/resources/speaker-info-role.PNG "speaker-info-role") | root//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@showAs | Minister for Arts, Heritage and the Gaeltacht
![debate paragraph](https://github.com/Oireachtas/api/blob/master/resources/debate-paragraph.PNG "debate-paragraph") | speech/akn:p | `` <p eId="para_3">My Department is considering...</p>``
_debate paragraph anchor value_ | speech/akn:p/@eId | para_3
_debate procedural text_ | debate/akn:summary | ``<summary eId="sum_4">Debate resumed...</summary>``
_debate procedural text anchor value_ | debate/akn:summary/@eId | sum_4
![debate indent paragraph](https://github.com/Oireachtas/api/blob/master/resources/debates-page-indent-para.PNG "debate indent paragraph") | speech/akn:p[starts-with(., "indent")] | ``<p class="indent_1" eId="para_944">That, notwithstanding...</p>``
