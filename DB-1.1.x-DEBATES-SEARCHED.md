## DB 1.1.x DEBATES SEARCHED

| No.  | Element                      | Data                                                                                                                 | 
|------|------------------------------|----------------------------------------------------------------------------------------------------------------------| 
| 1    | Name of chamber              | ['debateList']['head'][chamber']['showAs']                                                                           | 
| 2    | Result count                 | ['debateList']['head']['counts']['debateSectionCount']                                                               | 
| 3    | Debate date                  | ['debateList']['results'][n]['debateRecord']['date']                                                                 | 
| 4    | Debate heading               | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['showAs']                        | 
| 5    | Debate search result context | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['context']                       | 
| 6    | Link to debate               | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['uri']                           | 
| 7    | Parent debate heading        | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['parentDebateSection']['showAs'] | 
| 8    | Results sort order           | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['speechCount']