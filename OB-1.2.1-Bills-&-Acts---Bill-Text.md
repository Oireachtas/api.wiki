# DB 1.4 Parliamentary Questions


| No. | Element                    | Data                                                  | 
|-----|----------------------------|-------------------------------------------------------| 
| 2   | Bill Short Title        |     .//shortTitle[@xml:lang="en"]         | 
| 3   | Bill preamble   | .//preamble/formula[@name="enacted"]/p                      | 
| 4   | Section number              | .//section/num                | 
| 5   | Section heading           | .//section/heading |
| 5   | Section intro| .//section/intro|
| 6   | Definitions              | .//section (usually @wId="sec_1")              | 
| 7   | Below section level | .//section/subsection|paragraph|subparagraph  | 
| 8   | Acts referred to   | .//tblock[@class="acts-referred-to"]            | 
| 9   | Bill version   | .//coverPage//p[@class="statusirish"]/p           | 
| 10   | Table of contents   | .//toc          | 