# Build
The generated PDF-file is named `main.pdf`.
* Build: `latexmk`
* Clean up: `latexmk -c`

> **Note**   
> The Perl interpreter is needed to run latexmk and makeglossaries. If texlive has been installed, it is already installed.

# Other
Alternatively, it can also be built it directly via LuaTex. However, it is recommended to use latexmk!
Use the following commands to generate a PDF.
```bash
# Compile
lualatex main
# Bibliography
biber main
# Acronyms and glossary entries
makeglossaries
# Compile again
lualatex main
```