```latex
\text[
  \type note
  \enfolds [section paragraph]
  \default paragraph
]

\note[\type remark \implicit by]
\note[\type footnote \implicit no]

\meta[by]
\meta[no]
```

Usage:
```latex
\par Here we have a paragraph containing \[1]{a footnote} marked inline.

\footnote[1] The footnote is: this text...

\par allow to use in-line \[2]{to mark a text section to comment on} within text.

\remark[Me \ref 2] here is the note to the marked section...
```