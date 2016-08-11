# TD 1.1 Senator Member Profile Page


| No. | Element                                                   | Data                                                                                          | 
|-----|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------| 
| 1   | Member full name                                          | [member][fullName]                                                                            | 
| 2   | Member image                                              | [member][image]                                                                               | 
| 3   | Member date of birth                                      | [member][dateOfBirth]                                                                         | 
| 4   | Member date of death                                      | [member][dateOfDeath]                                                                         | 
| 5   | last updated                                              | TBD                                                                                           | 
| 6   | Current membership house                                  | [member][memberships][-1][membership][house][showAs]                                          | 
| 7   | Current membership party                                  | [member][memberships][-1][membership][parties][n][party][showAs]                              | 
| 8   | Current constituency or panel                             | [member][memberships][-1][membership][represents][n][represent][showAs]                       | 
| 9   | Seanad nominations                                        | Not available                                                                                 | 
| 10  | Member speech heading                                     | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['showAs'] | 
| 11  | Member speech link to debate                              | ['debateList']['results'][n]['debateRecord']['debateSections'][nn]['debateSection']['uri']    | 
| 12  | Member speech date                                        | ['debateList']['results'][n]['debateRecord']['date']                                          | 
| 13  | All member speeches                                       | debate api filter by [member][memberships][-1][membership][uri]                               | 
| 14  | Commencement matters                                      | Special form of speech w/ filters TBD                                                         | 
| 15  | Member vote heading                                       |                                                                                               | 
| 16  | Member vote question                                      |                                                                                               | 
| 17  | Member vote Tá count                                      |                                                                                               | 
| 18  | Member vote Níl count                                     |                                                                                               | 
| 19  | Member vote Staon count                                   |                                                                                               | 
| 20  | Way member voted                                          |                                                                                               | 
| 21  | Member vote outcome                                       |                                                                                               | 
| 22  | Link to vote                                              |                                                                                               | 
| 23  | Name of past house                                        | [member][memberships][n][membership][house][showAs]                                           | 
| 24  | Start of period of membership of previous house           | [member][memberships][n][membership][parties][n][party][showAs]                               | 
| 25  | Start of period of membership of current house            | [member][memberships][n][membership][dateRange][start]                                        | 
| 26  | End of period of membership of previous house             | [member][memberships][n][membership][dateRange][end]                                          | 
| 27  | Party membership in previous house                        | [member][memberships][n][membership][parties][n][party][showAs]                               | 
| 28  | Constituency or panel in previous house                   | [member][memberships][n][membership][represents][n][represent][showAs]                        | 
| 29  | Committee memberships in previous house                   | Not available                                                                                 | 
| 30  | Offices or roles in previous house                        | [member][memberships][n][membership][offices][n][office][showAs]                              | 
| 31  | Member contact name                                       | TBD                                                                                           | 
| 32  | Member contact phone                                      | TBD                                                                                           | 
| 33  | Member contact email                                      | TBD                                                                                           | 
| 34  | Member contact website                                    | TBD                                                                                           | 
| 35  | Member contact social media                               | TBD                                                                                           | 
| 36  | Committee memberships in current house                    | Not available                                                                                 | 
| 37  | Offices or roles in current house                         | [member][memberships][-1][membership][offices][n][office][showAs]                             | 
| 38  | Link to all members of current house                      | [member][memberships][-1][membership][house][uri]                                             | 
| 39  | Link to all members of this party in current house        | [member][memberships][-1][membership][parties][n][party][uri]                                 | 
| 40  | Link to all members of this constituency in current house | [member][memberships][-1][membership][represents][n][represent][uri]                          | 
| 41  | Link to members of this committee in current house        | Not available                                                                                 | 
| 42  | Link to members of government in current house            | [member][memberships][n][membership][offices][-1][office][cabinet][uri]                       | 
