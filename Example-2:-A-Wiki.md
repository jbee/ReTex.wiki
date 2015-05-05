```
text : [ 
  type: wiki 
  enfolds: { section, subsection, paragraph, table }
  default: paragraph 
]
type : [ type: page ]
```
- `wiki` is derived from `text`
- `page` is derived from `type`, what is a `con-text` element. 

Usage:
```
wiki: [ 
  page: Author 

  An author is...

  section: [
    heading: List of Authors by Name
    subsection: [
      heading: A
      table: [text: wiki occupation: author name: A*]
    ]
  ]
]
```
This shows that the current syntax nests. This is not very usable for larger text documents. It should more behave like a markup!
- a `wiki` `page` on the term `Author` is described...