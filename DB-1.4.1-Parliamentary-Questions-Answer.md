# DB 1.4.1 Parliamentary Questions Answer

| No. | Element                   | Data                                                                                      | 
|-----|---------------------------|-------------------------------------------------------------------------------------------| 
| 2   | Question debate heading   | ``.//akn:debateSection/akn:heading/text()``                                               | 
| 3   | Question date             | ``.//akn:preface/akn:block[@name='date_en']/akn:docDate/text()``                          | 
| 4   | Question asker name       | ``.//akn:TLCPerson[@eId=substring(//akn:question/@by, 2)]/@showAs``                       | 
| 5   | Responder Role            | ``.//akn:TLCRole[@eId=substring(//akn:speech/@as, 2)]/@showAs``                           | 
| 6   | Other questions by member |                                                                                           | 
| 7   | Question text             | ``.//akn:question/akn:p``                                                                 | 
| 8   | Responder name text       | ``.//akn:speech/akn:from/text()``                                                         | 
| 9   | Responder uri             | ``.//akn:TLCRole[@eId=substring(//akn:question/@to, 2)]/@href``                           | 
| 10  | Answer paragraph text     | ``.//akn:speech/akn:p``                                                                   | 
| 11  | Responder name            | ``.//akn:TLCPerson[@eId=substring(//akn:speech[@as=//akn:question/@to]/@by, 2)]/@showAs`` | 

