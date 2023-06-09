# Options
The following setting options are available in the [config.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/config.tex).
|                 | **Description**                                  | **Options/Example**        | **Line** |
|-----------------|--------------------------------------------------|----------------------------|----------|
| Template        | Whether the template should be German            | `true`, `false`            | 3        |
| Cover           | Title                                            | -                          | 7        |
| Cover           | Author                                           | -                          | 8        |
| Cover           | Work type                                        | `T2000`, `Bachelor thesis` | 9        |
| Cover           | Course of study                                  | `Computer Science`         | 10       |
| Cover           | Submission date                                  | `01.01.2023`               | 11       |
| Cover           | Studentnumber                                    | -                          | 12       |
| Cover           | Designation of the course                        | `TINF20B`                  | 13       |
| Cover           | Dual partner                                     | -                          | 14       |
| Cover           | Supervisor                                       | -                          | 15       |
| Cover           | Reviewer                                         | -                          | 16       |
| Declaration     | Location                                         | `Stuttgart`                | 26       |
| Declaration     | Date                                             | `01.01.2023`               | 27       |
| Confidentiality | Whether to display the confidentiality statement | `true`, `false`            | 31       |

# Cover
To change the image on the title page, the image must first be stored in the folder `resources/images/logo/`. Accordingly, the path to the image must be adjusted in the [cover.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/pages/util/cover.tex#L5).
## Glossary and Acronyms
* Acronyms can be inserted in the [acronyms.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/pages/util/acronyms.tex).    
* Glossary entries can be inserted in the [glossary.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/pages/util/glossary.tex).   

These files already contain examples.
> **Note**   
> The entries do not have to be referenced for them to be included in the lists. All stored acronyms and glossary entries are always stored.
# Literature
The sources can be deposited in the [ref.bib](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/resources/references/ref.bib). Unlike acronyms and glossaries, sources must be cited in order to be included in the bibliography. The default citation style is IEEE.