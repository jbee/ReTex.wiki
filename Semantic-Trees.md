The idea is to derive trees from a root appropriate for their usage. 
For example to build a root element for classic paper documents.

```latex
\text[paper]

\paper[book]
\paper[article]
\paper[part]
\paper[chapter]
\paper[section]
\paper[par]
```

By deriving all paper documents from `paper` instead of `text` those types of text elements all share a common parent that works like a group. This can be continued even further down a level.

```latex
\paper[script]

\script[book]
\script[article]
\script[report]
```

All papers that represent a whole are derived from `script` that is derived from `paper` while the parts of a script like `part`, `section` and `par` are not derived from `script`.

A basis could be do distinguish three sorts of texts
- `unit` for wholes like a book, article, report, wiki page, blog entry
- `block` for parts like a chapter, section, paragraph and so forth
- `inline` for formatting and markup of words and phrases
There might be a fourth sort in case `block` is differentiated finer into blocks that enclose other elements (like a section) and those that actually contain text (like a heading or a paragraph).
`lines` (of text) would be the closes name that comes to mind. A benefit of this would be that based on the sort alone the nesting could be inferred quite correct with no help from `above` or `below`. Blocks would always nest other blocks. Same blocks do not nest. Lines do nest within blocks bot not with other lines of any kind.
 
The next level then could be 
```latex
\text[unit]
\unit[script]
\script[book]
\script[article]
\script[report]

\text[block]
\block[chapter]
\block[section]
\block[paragraph]

\inline[bold \abbr b]
\inline[italic \abbr i]
\inline[underline \abbr u]
\inline[strike-through \abbr s]
```

In contrast to the wholes the parts cannot be associated with script only as they do appear in all sorts of documents. Same with inline. So deeper roots make most sense for sorts of wholes.