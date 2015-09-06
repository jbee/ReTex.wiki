**ReTex** is a declarative system to describe structured related text together with non-contentual meta information.

A document consists of two (build-in) sorts of elements:
- `text`: describes textual content of a document (whole or part)
- `meta`: describes non-contentual _meta data_ in form of key value pairs

There are two build-in `meta`s:
- `type` gives a identity to newly derived elements
- `kind` attaches predefined semantics/behaviours to a newly derived `meta`

There are 12 build-in `kind` semantics.

Three `kind`s to describe structure:
- `below` types of potential text elements at a higher level
- `above` types of potential text elements at a lower level (nested elements)
- `expect` (declaring - expected)
 - for `meta` - `meta`: usually is declared in combination with (an)other meta(s)
 - for `meta` - `text`: this meta usually occurs as meta to the expected text type(s)
 - for `text` - `meta`: usually has a meta of the expected type
 - for `text` - `text` (expected also in `below`): expected usually occurs below this text element
 - for `text` - `text` (expected also in `above`): there is at least one nested element of that type. 

Another three `kind`s to describe implicitly given (inferred) types:
- `bare` type of a initial parameter without a specified key/type
- `default` type of the text element used when nested plain text is given without type
- `inline` type of the meta element inferred for in-line text `\[` first parameter

And the following `kind`s to describe other properties of `meta` values:
- `guid` a globally unique value used to refer to the element of text it belongs to
- `name` a not necessarily unique value used to refer to the element of text named
- `inc` indicates the meta element that has an implicitly defined value incrementing on each occurrence of same element if not explicitly defined differently.
- `rel` a relation to an _external_ target (like a hyper-link)
- `ref` a reference to an _internal_ target (a kind of unique key within the document used to _connect_ text blocks logically)
- `class` to refer to the definitions used
- `abbr` declares a name alias (like `\text[paragraph \abbr par]`)

New types of `text` and `meta` are derived as follows
```latex
\text[book]
\meta[author]
```

what is short version (utilising `bare`s) for
```latex
\text[\type book]
\meta[\type author]
```

This can be continued to build trees of types
```latex
\text[part \default heading]
\part[\type index]
\part[\type preface]
\part[\type appendix]
```
The `default` is _inherited_ from `part` (for `index`, `preface` and `appendix`) as it is not specified otherwise.

This would be used like so
```latex
\book[\author Dr. No]
\index[Table of Contents]
\preface[Preface]
\appendix[Appendix A]
\appendix[Appendix B]
```
`meta` attributes are _logically nested_ within the square brackets of the `text` element they belong to. `text` elements are not written as nested structures. Whether or not two subsequent `text`s are nested is  derived from their declarations structural meta attributes. If no such exists they are assumed to be on the same level (and therefore they would not nest).

There might arise cases of ambiguity where it is unclear what text elements are nested within another one. In such cases the _body_ of an text element can be enclosed in curly brackets `{...}` (like it is done with in-line blocks as shown shortly).

```latex
\section[Something]
A paragraph in the section...

\letter{
A paragraph within the letter

An a second one
}

Another paragraph within the section. 
The number of minuses can be varied to distinguish marks on multiple levels.
```

A link in a wiki would be embedded as follows
```latex
\text[wiki \inline link]
\meta[link \kind rel]

\wiki
Cats are \[animal]{animals} that...
```
When multiple different types of in-line text is used all but the `inline` default has to specify the type explicitly.
```latex
The \[\type a \href https://translate.google.com/#en/de/cat]{translation} is...
```
To shorten the `\type` can be made the `bare` of inline elements.
```latex
An \[x]{link} of type x, \[y]{another} of type y
```

Conceptually this can be simplified by just having one root `element` and derive the two basic elements using semantics.

```latex
\element[\type text \kind text \bare type]
\element[\type meta \kind meta \bare type]
```
To keep the distinction as fundamental basis appears to be clearer. However, `text` and `meta` should be assumed they would be declared as given above. As such they both `bare` expect `type` so a new text element type can be given as:

```latex
\text[bookmark \expect tag]
\meta[tag]
``` 

- The syntax uses backslash `\` to indicate the usage of an element, as for example `\text`.
- `\[`..`]` [`{`..`}`] is used for inline text blocks (simply a text without a type)
- Values can be quoted to avoid misinterpretation with single `"`, double `""` or triple quotes `"""`.
- `~` refers to the value of the closest enclosing element of same type
- `?` after the text element indicates that the `[...]` describe a query (is not setting metas)
- `#` starts values meant as numeric number instead of text
- `>` sorts ascending (in query)
- `<` sorts descending (in query)
- `{` `}` encloses the _body_ of a text element. In case of an in-line text element this is the text section it covers. Block text element may use this to resolve ambiguities or supply the structure fore sure.
- `\\` is followed by a comment to the end of the line