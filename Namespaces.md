To not confuse the names of text and meta elements there has to be a way to associate them with namespaces. A related idea is to derive trees from a root appropriate for their usage. For example to build a root element for classic paper documents.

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

But groups are no solution to namespaces. These must use a GUID somewhere to refer to the namespace to which all names belong. this could be modelled as a _class_ of a document. The root node of a document points it out (if it should not fall-back to default). Classes then are sets of references to the sources that describe the used element types. This way one can change the interpretation of a document at a single place and allow to customize classes by taking an existing one and changing those references or declarations that one want's to have differently. It is way less confusing to have those things in one place instead of pulling in namespaces into the content documents themselves like XML does.