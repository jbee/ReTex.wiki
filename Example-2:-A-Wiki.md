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
\page Author

An author is...

\section (List of Authors by Name):

\subsection (A)
\table [ occupation: author page: /A*/ ]

```