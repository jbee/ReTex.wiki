The idea is to derive trees from a root appropriate for their usage. 

A basis could be do distinguish three sorts of texts
- `unit` for wholes like a book, article, report, wiki page, blog entry
- `block` for partial containers like a chapter, part, section
- `lines` for actual sections of text like paragraph or heading
- `inline` for formatting and markup of words and phrases
The differentiation between `block` and `lines` allows to inferred nesting of elements quite okay with no help from `above` or `below`. Blocks would always nest other blocks. Same type of blocks do not nest. Lines do nest within blocks bot not with other lines of any kind.
 
The model for typical paper documents formats could look like
```latex
\\ core
\text[unit]
\text[block]
\text[lines]
\text[inline]

\\ script
\unit[script]
\script[book]
\script[article]
\script[report]

\block[chapter]
\block[section]

\lines[heading]
\lines[paragraph]

\inline[bold \abbr b]
\inline[italic \abbr i]
\inline[underline \abbr u]
\inline[strike-through \abbr s]
```

In contrast to the wholes the parts cannot be associated with script only as they do appear in all sorts of documents. Same with inline. So deeper roots make most sense for sorts of wholes.