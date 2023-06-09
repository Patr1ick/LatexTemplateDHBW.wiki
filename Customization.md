# Configuration
## Configuration
You can set different variables and settings in [config.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/config.tex)
* In line 3 you can switch the language between German and English
* In the lines 6-15 you can set all variables for the cover page
* In line 25 & 26 you can set the two variables for the declaration page
* In line 30 you can set if your work should have a confidentiality hint
## Cover
To change the placeholder image you can copy the logo of your company in the `resources/images/logo/` folder. You also have to change the name in line 5 in the [cover.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/pages/util/cover.tex) file.
## Glossary and Acronyms
You set acronyms in the [acronyms.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/pages/util/acronyms.tex) and your glossary entries in the [glossary.tex](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/pages/util/glossary.tex). In those files you also find examples for each entries.

Note that you do not have to reference your entries for them to appear in the lists. All acronyms and glossary entries are displayed in the respective lists.
## Literature
You can put your sources in the [ref.bib](https://github.com/Patr1ick/LatexTemplateDHBW/blob/main/resources/references/ref.bib). Unlike the acronyms and glossary, you need to link to the sources in order for them to appear in the bibliography.

For managing the sources for your work, I recommend [JabRef](https://github.com/JabRef/jabref).