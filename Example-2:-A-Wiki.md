```
text : [ 
  type: wiki 
  enfolds: { section, subsection, paragraph, table }
  default: paragraph 
]
heading : [ type: page ]
```
- `wiki` is derived from `text`
- `page` is derived from `heading`

Usage:
```
wiki: [ 
  page: Author 

  An author is...

  section: [
    heading: List of Authors by Name
    subsection: [
      heading: A
      table: [occupation: author page: /A*/]
    ]
  ]
]
```
- a `wiki` `page` on the term `Author` is described...

This shows that the current syntax nests. This is not very usable for larger text documents. It should more behave like a markup! A better attempt...

```
\wiki 
\page[Author]
An author is...

\section[List of Authors by Name]
The first paragraph within the section.

Here is the second one.

\subsection[A]
The first paragraph within the subsection.

\table[\occupation author \page /A*/]

The above table is also within the subsection.
```
- the syntax does not have independent structural information. Instead it does relay on the definitions of the used building blocks that tell what occurs `within` something else. Optionally it could be allowed to let `:` at the end of the line (of a new block) indicate a level down. All blocks are by default assumed to stay on the same level unless there is better knowledge.
- the second speciality of the syntax is that parameters to a block are specified within square brackets, there could be a default. So `[A]` is expanded to `[\heading A]` as `\heading` would be the default here.

Again how would the wiki itself be defined?
```
\text[
  \type wiki
  \enfolds [section subsection paragraph table]
  \default paragraph
]
\heading[\type page]
```
- this appears quite similar but without usage of `:`. The `[]` are used for parameters and as the declarations is a pure parametric description the appearance is quite similar. The set for `\enfolds` does not have to use `{}` as the set semantic is attached to the key not the value. The words are simply passed as parameters.