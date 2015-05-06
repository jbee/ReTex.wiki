There are two existing sorts of elements:
- `text`: describes textual content that might be a whole (document) or a part within some
- `meta`: describes non-contentual _meta data_ in form of key value pairs that are attached to `text` blocks.

There are two existing `meta`s:
- `type` gives a identity to newly derived elements
- `kind` attaches one or more predefined semantics/behaviours to a newly derived `meta`

There are (so far) several existing `kind`s:
- `within` types of potential text elements at a higher level
- `encloses` types of potential text elements at a lower level (nested elements)
- `default` type of the text element used when nested plain text is given without type
- `implicit` type of element for first parameter when no type is specified
- `numbering` indicates the property that has an implicitly defined value incrementing on each occurrence of same element if not defined otherwise.

The following three `kind`s are alternatives for labelling `meta`s:
- `unique` a globally unique value used to refer to the element of text it belongs to
- `name` a not necessarily unique value used to refer to the element of text named
- `descriptor` marks text elements that are descriptive; meaning they are more relevant when searching for text (like a heading) 

Conceptually this can be simplified by just having one root `element` and derive the two basic elements using semantics.

```
\element[\type text \task text \implicit type]
\element[\type meta \task meta \implicit type]
```
To keep the distinction as fundamental basis appears to be clearer. However, `text` and `meta` should be assumed they would be declared as given above. As such they both `implicit` expect `type` so a new text element type can be given as:

```
\text[bookmark \has tag]
\meta[tag]
``` 

The syntax uses backslash `\` to indicate the usage of an element, as for example `\text`.