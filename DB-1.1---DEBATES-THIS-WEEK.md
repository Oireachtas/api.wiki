## DB 1.1 - DEBATES THIS WEEK

``http://oireachtas.ie/debates/{dail|seanad}``


| No.  | Element               | Data                                                                                                                 | 
|------|-----------------------|----------------------------------------------------------------------------------------------------------------------| 
| 2    | Name of chamber       | ['debateList']['head'][chamber']['showAs']                                                                           | 
| 3    | Result count          | ['debateList']['head']['counts']['debateSectionCount']                                                               | 
| 4    | Results sort order    | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['speechCount']                   | 
| 5    | Debate date           | ['debateList']['results'][n]['debateRecord']['date']                                                                 | 
| 6    | Debate heading        | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['showAs']                        | 
| 7    | Link to debate        | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['uri']                           | 
| 8    | Parent debate heading | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['parentDebateSection']['showAs'] | 
| 9    | Link to parent debate | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['parentDebateSection']['uri']    | 
| 10   | speech count          | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['speechCount']                   | 
| 11   | Link to day's debate  | ['debateList']['results'][n]['debateRecord']['uri']                                                                  | 

 