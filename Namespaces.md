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