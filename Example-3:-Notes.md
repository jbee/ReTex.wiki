```latex
\text[
  \type note
  \above [section paragraph]
  \default paragraph
]

\note[\type remark   \bare by]
\note[\type footnote \bare no]

\meta[by]
\meta[no \kind ref]

\inline[ref \bare no]

\block[par \inline ref]
```

Usage:
```latex
\par Here we have a paragraph containing \[1]{a footnote} marked inline.

\footnote[1] The footnote is: this text...
```
As `ref` was declared the default `inline` type the in-line within the `par` is recognised as a `ref`.
And as `no` is of kind `ref` it is checked to be unique within the document (on a block type; that is where it is pointing to, all inlines are pointing at)

```latex
\par allow to use in-line \[2]{to mark a text section to comment on} within text.

\remark[Me \ref 2] here is the note to the marked section...
```
