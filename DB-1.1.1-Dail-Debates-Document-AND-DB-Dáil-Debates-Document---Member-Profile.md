# DB 1.1.1 Dail Debates Document AND DB Dáil Debates Document - Member Profile


1. [DB 1.1.1 DAIL DEBATES DOCUMENT](#db-111-dail-debates-document)

2.  [DB Dáil Debates Document Member Profile](#db-dáil-debates-document-member-profile)

## DB 1.1.1 DAIL DEBATES DOCUMENT

``http://oireachtas.ie/debates/{dail|seanad|committee-name-slug}/{date}``

``root`` below refers to the root node for the XML file returned in the response.
``dbsect`` refers to a node address relative to its parent debateSection element
``speech`` refers to a node address relative to its parent speech element

``akn`` is the Akoma Ntoso namespace:

``http://docs.oasis-open.org/legaldocml/ns/akn/3.0/CSD13``

See https://github.com/Oireachtas/ontology/blob/master/debates/AK-dail-2015-11-12-v2.xml for an example Debates XML file.

| No. | Element                              | Data                                                                                                                               | Example XML Data                                                                                | 
|-----|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------| 
| 2   | debate chamber                       | root//akn:preface/akn:block[@name='proponent_ga']/akn:docProponent/text()                                                          | DÁIL ÉIREANN                                                                                    | 
| 3   | debate date                          | root//akn:preface/akn:block[@name='date_en']/akn:docDate/text() OR root//akn:preface/akn:block[@name='date_en']/akn:docDate/@date  | Thursday, 12 November 2015                                                                      | 
| 4   | debates page last update             | root//akn:FRBRManifestation/akn:FRBRdate/@date                                                                                     | 2016-06-06T04:16:10.668776                                                                      | 
| 5   | debate heading                       | root//akn:debateSection/akn:heading/text()                                                                                         | Priority Questions                                                                              | 
| 6   | debate heading anchor value          | root//akn:debateSection[./akn:heading]/@eId                                                                                        | dbsect_3                                                                                        | 
| 7   | speaker name text                    | dbsect/akn:speech/akn:from/text()                                                                                                  | Deputy Seán Ó Fearghaíl                                                                         | 
| 8   | speech anchor value                  | dbsect/akn:speech/@eId                                                                                                             | spk_1                                                                                           | 
| 9   | URI of speaker                       | root//akn:TLCPerson[@eId=substring(//akn:speech/@by, 2)]/@href                                                                     | /ie/oireachtas/member/Robert-Troy.D.2011-03-09/dail/31                                          | 
| 10  | Minister uri                         | root//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@href                                                                       | /ie/oireachtas/member/Heather-Humphreys.D.2011-03-09/dail/31/minister/arts__heritage__gaeltach` | 
| 11  | debate paragraph                     | speech/akn:p                                                                                                                       | <p eId="para_3">My Department is considering...</p>                                             | 
| 12  | debate paragraph anchor value        | speech/akn:p/@eId                                                                                                                  | para_3                                                                                          | 
| 13  | debate indent paragraph              | speech/akn:p[starts-with(., "indent")]                                                                                             | <p class="indent_1" eId="para_944">That, notwithstanding...</p>                                 | 
| 14  | debate procedural text               | debate/akn:summary                                                                                                                 | <summary eId="sum_4">Debate resumed...</summary>                                                | 
| 15  | debate procedural text anchor value  | debate/akn:summary/@eId                                                                                                            | sum_4                                                                                           | 


## DB Dáil Debates Document Member Profile

A call to the API in the format:

``http://data.oireachtas.ie/member/{member ID}/{dail|seanad}/{nn}?start={date}&end={date}``

will retrieve general information on the member and the houses (Dáil or Seanad), offices (eg. Ministers), political parties and constituencies he or she was a member of between those dates.


| 1 | speaker info name              | root//akn:TLCPerson[@eId=substring(//akn:speech/@by, 2)]/@showAs                    | Mr. Tom Fleming                               | 
|---|--------------------------------|-------------------------------------------------------------------------------------|-----------------------------------------------| 
| 2 | speaker info role              | root//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@showAs                      | Minister for Arts, Heritage and the Gaeltacht | 
| 3 | speaker info image             | ['member']['image']                                                                 |                                               | 
| 4 | speaker info party name        | ['member']['memberships']['membership']['parties']['party']['showAs']               |                                               | 
| 6 | speaker info party uri         | ['member']['memberships']['membership']['parties']['party']['uri']                  |                                               | 
| 5 | speaker info constituency name | ['member']['memberships']['membership']['constituencies']['constituency']['showAs'] |                                               | 
| 7 | speaker info constituency uri  | ['member']['memberships']['membership']['constituencies']['constituency']['uri']    |                                               | 
