```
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
```
\footnote[^1] Text below

\remark[X] Is this really useful?

\remark[Y] 
This now has multiple paragraphs. This is the first one.

And the second one.

\section allow to use {inline to mark a text section to comment on}^1 within a longer paragraph.

\remark[JB]^1 here is the note to the marked section...
```