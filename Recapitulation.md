There are 3 existing sorts of elements:
- `text`: describes textual content that might be a whole (document) or a part within some
- `con-text`: describes non-contentual _meta data_ in form of key value pairs that are attached to `text` blocks.

There are 2 existing `con-text`s:
- `type` gives a identity to newly derived elements
- `semantic` attaches one or more predefined semantics/behaviours to a newly derived element

There are (so far) a dozen existing `semantic`s
- `parents` the values refer to potential element types the declared text element might occur within
- `children` the values refer to potential element types knows to occur as children of the declared text element
- `implicit` refers to the element type used when a value is given without type
- `begin` refers to the element type used for first parameter when no type is specified
- `id` a globally unique value used to refer to the element of text it belongs to
- `name` a not necessarily unique value used to refer to the element of text named
- `descriptor` marks text elements that are descriptive; meaning they are more relevant when searching for text (like a heading) 
- `counter` indicates the property that has an implicitly defined value incrementing on each occurrence of same element if not defined otherwise.


Conceptually this can be simplified by just having one root `element` and derive the two basic elements using semantics.

```
\element[\type text \semantic text \begin type]
\element[\type con-text \semantic con-text \begin type]
```
To keep the distinction as fundamental basis appears to be clearer. However, `text` and `con-text` should be assumed they would be declared as given above. As such they both `begin` with `type` so a new text element type can be given as:

```
\text[bookmark \has tag]
\con-text[tag]
``` 

The syntax uses backslash `\` to indicate the usage of an element, as for example `\text`.