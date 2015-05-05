There are 3 existing sorts of elements:
- `text`: describes textual content that might be a whole (document) or a part within some
- `con-text`: describes non-contentual _meta data_ in form of key value pairs that are attached to `text` blocks.
- `structure` describes informal assumptions about the structural property that are also attached to `text` blocks.

There are 2 existing `con-text`s:
- `type` that gives a identity to newly derives elements
- `semantic` that attaches one of the predefined semantics or behaviours to a newly derives element

The syntax uses backslash `\` to indicate the usage of an element, as for example `\text`.