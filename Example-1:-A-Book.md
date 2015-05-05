This example describes how a book could be split up in several documents.

This version uses 
- `~` is the self reference (or more correct the innermost parent - that is context - value for the same key).
- a value ends at the next recognized _key_ of form `[a-z ]+:`
- `"` quotes for values that should have leading or tailing white-space or include text that would otherwise be misinterpreted as pairs. To quote in quotes multi-quotes as `""` or `"""` are used.

```
book: [
  title: Nineteen Eighty-Four
  author: George Orwell
  language: English
  genre: { negative utopian, dystopian, fiction }
  tone: { dark, frustrated, pessimistic }
  source: http://www.sparknotes.com/lit/1984/facts.html

  part: [book: ~ no: > ]
]
```

- The `book` is attributed with a `author` and `original language` reference.
- The content of the book is similar to its title `Nineteen Eighty-Four`
- A order list of content is included where _it_ is the `part` pair and that has a `book` pair with same value as this `+book` and a `no` pair used to sort the included documents by ascending value.

```
part: [
  book: Nineteen Eighty-Four
  heading: Part One
  no: #1

  chapter: [book: ~ part: ~ ]
]
```
- A order list of content is included where _it_ is the `chapter` pair and that has a `book` pair with same value as this `+book` and a `no` pair used to sort the included documents by ascending value.

Alternatively the parts might be described _embedded_ within the book.

```
book: [
  title: Nineteen Eighty-Four
  author: George Orwell
  language: English

  part: [
    heading: Part One
    chapter: [book: ~ part: ~]
  ]
  part: [
    heading: Part Two
    chapter: [book: ~ part: ~]
  ]
  ...
]
```
- `part`s are declared as embedded declarations. They do not define a `no` pair. This is auto-incremented by `part`s occurring in the parent declaration. That `no` is a special auto-incrementing pair is done by deriving it from a `inc` _master_ pair.
- the `chapter`s of a part are those with same `book` and `part`. How `book` and `part` are identified is also derived from the pairs. A pair can extend `unique` to indicate that it is known to be a unique (globally unambiguous) value. If such pair does not exits a `name` extending pair is use such as `title` is. These must not be unique but are expected to in context. What context here just means that e.g. a `chapter` refers to the title by the attribute `book` and `title` is the name of a `book` (not a `car` or such). So if two books have that title we get a clash.

```
chapter: [
  no: #1
  heading: Chapter 1
  book: Nineteen Eighty-Four
  part: #1 
  paragraph: 

It was a bright cold day in April, and the clocks were striking thirteen. Winston Smith, his chin nuzzled into his breast in an effort to escape the vile wind, slipped quickly through the glass doors of Victory Mansions, though not quickly enough to prevent a swirl of gritty dust from entering along with him.
  
  paragraph:

The hallway smelt of boiled cabbage and old rag mats. At one end of it a coloured poster, too large for indoor display, had been tacked to the wall. It depicted simply an enormous face, more than a metre wide: the face of a man of about forty-five, with a heavy black moustache and ruggedly handsome features. Winston made for the stairs. It was no use trying the lift. Even at the best of times it was seldom working, and at present the electric current was cut off during daylight hours. It was part of the economy drive in preparation for Hate Week. The flat was seven flights up, and Winston, who was thirty-nine and had a varicose ulcer above his right ankle, went slowly, resting several times on the way. On each landing, opposite the lift-shaft, the poster with the enormous face gazed from the wall. It was one of those pictures which are so contrived that the eyes follow you about when you move. BIG BROTHER IS WATCHING YOU, the caption beneath it ran.
  ...
]
```

How are the pairs for books defined itself? Here we do encode what we belief is common about the type of document.

```
text: [
  type: book
  enfolds: { part, chapter }
  has: title
  has: author
  has: ISBN
]

text: [
  type: chapter
  within: { book, part }
  enfolds: { section, paragraph }
  default: paragraph
  has: heading
]

structure : [ type: within semantic: parents ]
structure : [ type: enfolds semantic: children ]
con-text: [ type: has ]
con-text: [ type: default semantic: implicit ]

con-text: [ type: author semantic: name ]
con-text: [ type: title semantic: name ]
con-text: [ type: heading semantic: descriptor ]
con-text: [ type: no semantic: counter ]
```

It has to be remembered that the notation is about text documents and their content (`text`) and meta data (`con-text`). If one would want to have a document about an author as wikipedia would have the document type is not `author` but `wiki`; for example

```
text : [ type: wiki default: paragraph ]
type : [ type: page ]

wiki: [ 
  page: Author 

  An author is...
]
```
- `wiki` is derived from `text`
- `page` is derived from `type`, what is a `con-text` element. 
- a `wiki` `page` on the term `Author` is described...

Questions that should be answered by the con-text are:
- is a unit of text a whole or a part of a whole?
- what wholes do we belief a particular part belongs to?
- what parts do we belief a part of a whole?

To some degree we do not have to state if we mean that something is a part when describing a type of text as all other types we refer to that are also text (not con-text) must be either parts or wholes. It is just not clear from which angle we look. It would though be clear if it is clear if a whole or a part is defined. Although a part might itself have parts and references to wholes.