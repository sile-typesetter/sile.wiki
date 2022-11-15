If you want to get started writing SILE packages, here are some we need, in increasing order of difficulty:

## Date

Format today's date in a variety of user-friendly (language-aware) ways.

## Messing with margins

Packages for quotes, poetry, etc.

_UPDATE: 3rd-party collection [resilient.sile](https://github.com/Omikhleia/resilient.sile) includes blockquotes, and poetry (and prosody, etc.) --- Still, some improvements and ideas from other minds could be useful._

_UPDATE: Of course, actual _real_ typography for poetry and quotes is NOT an [easy task](https://github.com/sile-typesetter/sile/discussions/1602)._

## Cross-references

Understand how infonodes work; read chapter 10 of the documentation and `packages/tableofcontents.lua`. Save an infonode when you see a `\label` command and refer back to it (in the same way that table of contents does) when you see a `\ref` command. Bonus points for using the PDF library to add hyperlinks.

_UPDATE: 3rd-party package [labelrefs.sile](https://github.com/Omikhleia/labelrefs.sile) just does that, and more. There's a basic mechanism for other packages to subscribe to references, which can certainly be improved._

## BibSILE

Parse BibTeX files using an EPNF grammar. Create bibliography style files which manipulate the tables you parsed. Respond to `\cite` and `\bibliography` commands using the style files.

## TikZ

[TikZ](http://sourceforge.net/projects/pgf/) is written in Lua. Add an interface to it.
