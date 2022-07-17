# Compile it with `latexmk`
You can use the package _latexmk_ to build the files.
* Generate: `latexmk`
* Clean up: `latexmk -c`

Note that you need a Perl interpreter to run latexmk (and makeglossaries). If you have installed TexLive, the interpreter has already been installed.
# Compile it manually
Alternatively, you can also generate a pdf directly via LuaTex:
`lualatex main`
To generate the glossary (and acronyms) and the bibliography you have to run
```
biber main
makeglossaries
```
and then rerun LuaTex.