```
text : [
  type: note
  enfolds: { section, paragraph }
  default: paragraph
]

note : [ type: remark ]
note : [ type: footnote ]
```

Usage:
```
remark (X): Is this really useful?

remark (Y): 

This now has multiple paragraphs. This is the first one.

And the second one.

section: allow to use {inline to mark a text section to comment on}[JB] within a longer paragraph.

remark[JB]: here is the note to the marked section...
```
Here the syntax assumes that a `by` is given in `()` before the `:` followed by the value of the remark.