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

foo:
```
Here the syntax assumes that a `by` is given in `()` before the `:` followed by the value of the remark.